---
status: draft
owner: TBD
updated: 2026-12-27
---

# 订单与撮合（Orders & Matching）

> 本页整理架构基线 V1.1 的订单模型、撮合状态机与事件语义。
> 涉及命令流顺序、Kafka Consumer 与 Raft Leader 关系、STP、改单等未决内容，见
> [`../09-open-questions/README.md`](../09-open-questions/README.md)。

## 1. 目标

在单个币对内实现**确定性、可重放、价格优先/时间优先**的订单撮合状态机；
跨币对不提供撮合顺序保证，撮合不对用户资金做直接写入。

## 2. 订单模型（源文档给出的字段）

架构基线 §4.1 的订单请求模型：

| 字段 | 说明 |
|---|---|
| `userId` | 用户 |
| `symbol` | 币对 |
| `side` | BUY / SELL |
| `orderType` | LIMIT / MARKET |
| `positionSide` | LONG / SHORT |
| `positionAction` | OPEN / CLOSE |
| `marginMode` | CROSS / ISOLATED |
| `price` | 价格 |
| `quantity` | 数量 |
| `leverage` | 杠杆 |
| `timeInForce` | GTC / IOC / FOK / POST_ONLY |
| `clientOrderId` | 客户端订单幂等键 |

Hedge Mode 四种业务动作（§4.1）：

| 业务动作 | side | positionSide | positionAction |
|---|---|---|---|
| 开多 | BUY | LONG | OPEN |
| 平多 | SELL | LONG | CLOSE |
| 开空 | SELL | SHORT | OPEN |
| 平空 | BUY | SHORT | CLOSE |

源文档强调：`side`、`positionSide`、`positionAction` 三者不能混成一个字段；
买方不永远是开多，卖方不永远是开空。接口字段另见
[`../04-contracts/order-command.md`](../04-contracts/order-command.md)。

## 3. 订单状态与关键语义

架构基线 §2.3 给出的示例状态机：

```text
NEW -> ACCEPTED -> PARTIALLY_FILLED -> FILLED
                         |
                         +-> CANCELED
NEW/ACCEPTED -> REJECTED
```

源文档同时要求明确以下语义：

- OMS 接单成功不代表撮合接受；
- Kafka 已发送不代表撮合接受；
- 撮合状态机 Apply 订单后才产生撮合侧接受结果；
- 部分成交后撤单，已成交部分必须结算，剩余部分撤销并释放预占；
- 撤单请求成功响应不等于释放资金；必须收到撮合侧撤单确认，再按未成交剩余量释放
  Reservation。

> 源文档只给出示例状态机，并明确「实际状态机需明确」。上述示例没有完整覆盖所有路径
> （例如未成交撤单等），最终状态集合、终态和迁移条件仍是 draft 待补。

## 4. 命令流与撤单

### 4.1 已确认的订单命令

- 架构基线 §1.1 确认支持 LIMIT、MARKET 订单类型与 GTC、IOC、FOK、PostOnly 策略。
- 撤单必须经过撮合（§4.4）：

```text
Cancel Request
   -> OMS/Cancel API
   -> Kafka cancel command
   -> 对应 JRaft Group
   -> 状态机 Apply 撤单
   -> Cancel Confirm Event
   -> OMS/资金流程释放未成交部分 Reservation
```

不能在客户端刚提交撤单请求时就释放资金，因为撤单与成交可能竞争，订单可能在撤单生效前已经成交。

### 4.2 命令流决议（2026-12-27）

- 用户已决定 Q8：下单与撤单合并为**同一命令流**，同一 symbol 命令进入同一 Partition，
  用 `commandType` 区分（见
  [ADR-0008](../03-decisions/ADR-0008-command-stream-and-order-partitions.md)）；
- 架构基线 §5.2 把下单/撤单拆为 `contract-order` 与 `contract-order-cancel` 的做法不再采用；
- 订单入口采用 256 个 Partition（Q9，见 ADR-0008）；256 < 500 币对，多个 symbol 会共用
  Partition；
- 改单、批量撤单、批量下单、STP 在评审中被列为缺失/需补设计，见
  [`../09-open-questions/product-gaps.md`](../09-open-questions/product-gaps.md)；
- 命令流的 Consumer/Leader 绑定仍待 Q10 拍板，见
  [`../09-open-questions/conflicts.md`](../09-open-questions/conflicts.md)。

## 5. 活动挂单数限制

架构基线 §12.4 确认：**每用户所有币对合计 200 笔活动挂单**，是 user-level global limit，
不是每个 symbol 200 笔。规则：

- 用户在下单事务中通过 `contract_user_order_counter` 原子加一；
- 检查影响行数为 1；
- 完全成交或撤单确认后减少；
- 部分成交但仍有剩余挂单不减少；
- 条件单是否计入普通 200 笔限制待确认（源文档 §19.4 第 10 条）；
- 评审意见 V1 P1 指出：撤单确认、成交、强平、ADL、重复事件都可能改变计数，必须由
  唯一事件源/幂等键更新并定期对账，不能让多个 Consumer 各自加减。

## 6. 撮合状态机与订单簿

### 6.1 状态

架构基线 §8.1：每个 symbol 的 OrderBook 由对应 Raft Group 的状态机维护，关键结构包括：

- 买盘/卖盘价格档位；
- 每个价格档位 FIFO 队列；
- orderId 到订单节点索引；
- 订单剩余数量；
- 订单状态和版本；
- 事件幂等集合/持久化索引。

撮合算法（价格优先、时间优先）必须确定性执行。单 symbol 内单写者串行处理；
Kafka 的 symbol 分区只是入口顺序，撮合权威是 Raft 状态机。

### 6.2 确定性约束

架构基线 §6.4 要求 `StateMachine.onApply(Iterator)` 执行确定性业务逻辑：

- 订单新增、撤单、撮合；
- 更新内存 OrderBook；
- 更新订单/事件幂等状态；
- 更新来源 Kafka `(topic, partition)` 的 Business Apply Offset；
- 产生确定性成交结果/事件记录；
- 维护可 Snapshot 的状态。

Follower 也会 Apply 已提交日志，因此不能：

- 依赖本机当前时间产生不同结果；
- 在状态机内调用外部行情服务并用实时结果做分支；
- 在 `onApply` 里直接发送 Kafka、WebSocket 或调用外部 API；
- 引入随机数、非确定性迭代顺序或本地机器状态；
- 使用外部副作用作为撮合结果的一部分。

外部副作用由可靠事件发布器执行，并使用幂等键。评审意见 V1 P1 补充：
`tradeId` / `eventId` 不应在 `onApply` 中用 UUID/当前时间生成，至少应可由
`symbol + raftIndex + 子序号` 确定性生成或由上游确定性分配；该点仍待拍板。

## 7. 事件

架构基线给出订单事件与成交事件的字段建议，完整字段见
[`../04-contracts/event-schema.md`](../04-contracts/event-schema.md)。关键要求：

- 订单事件携带 `eventId`、`eventType`、`orderId`、`clientOrderId`、`userId`、`symbol`、
  `side`、`positionSide`、`positionAction`、`marginMode`、`orderType`、`price`、`quantity`、
  `timeInForce`、配置版本、来源 `sourceTopic`/`sourcePartition`/`sourceOffset`；
- 成交事件携带 `tradeId`、买卖双方订单/用户、双方 `positionSide`/`positionAction`、
  Maker/Taker 费率、配置版本、`raftGroupId`、`raftTerm`、`raftIndex`、`symbolSequence`；
- 成交事件必须携带双方各自的开平仓语义，不能假定买方永远开多、卖方永远开空；
- 数值以字符串序列化十进制数，避免 JSON Number 浮点精度问题。

## 8. 不变量

- 同一订单的累计成交量 ≤ 下单量；
- 成交价格符合价格优先/时间优先；
- 同一订单/同一撮合事件不会重复成交、重复结算；
- 同一日志序列与同一初始状态下，所有副本 Apply 得到相同状态；
- 事件重放后得到相同订单簿；
- `symbolSequence` 在单个 symbol 内递增，用于稳定次序；
- OMS 事务提交、Kafka 发送、Raft Apply、成交事件发布、结算提交是不同语义阶段，
  不得互相冒充。

## 9. 验收（源文档测试清单摘录）

- 同币对消息顺序；
- Consumer 重启重放；
- Raft Leader 崩溃、Follower 落后追赶；
- Commit Index 与 Applied Index 差异；
- Business Apply Offset 不连续；
- Snapshot 恢复；
- 旧 Leader fencing；
- 动态新增 Group 部分节点失败；
- 成交事件发布后重启不丢、不重复结算；
- 重复 `clientOrderId`、撤单与成交竞争；
- 全用户 200 笔边界并发下单。

完整清单见 [`../05-standards/testing-and-acceptance.md`](../05-standards/testing-and-acceptance.md)。

## 10. 待决策

- 最终订单状态机与终态；
- 命令流 Consumer/Leader 绑定与 `commandType` 命令全集；
- 订单类型全集、STP 策略、是否支持改单/批量操作；
- 撤单优先级与撤单确认时序；
- PostOnly / IOC / FOK 的精确撮合语义；
- 事件 ID 的确定性生成规则；
- 订单事件与成交事件的最终 Schema；
- 条件单是否计入 200 笔限制。

详见 [`../09-open-questions/README.md`](../09-open-questions/README.md)。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§2.3、§4、§5.2、§6.4、§8、§12.4、§13.1、§14.1、§20.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P1、§三。
- 用户决议：2026-12-27（Q8/Q9，ADR-0008）。
