---
status: draft
owner: TBD
updated: 2026-12-31
---

# 订单与撮合（Orders & Matching）

> **2026-12-31 决议**：目标 256 币对/256 Partition 一币对一分区；OMS→Ledger 统一
> `ledger.user-command`，Ledger→Matching 统一 `ledger.matching-command`；Matching Gateway；
> Matching 事件 `eventId=matchingGroupId+raftIndex+ordinal`；Q30 建议 Trade+OrderLifecycle
> 统一 `matching.execution-event`（ADR-0018 draft）。Matching 只决定成交事实，不直接改资金/
> 仓位；成交后由 Ledger Apply 结算。

## 1. 目标

- 同一 symbol 内的订单行为由 Matching 的 JRaft Group 确定性执行；
- Ledger 决定订单业务状态、资金冻结、仓位和结算；
- 订单在两个状态机中的状态必须通过 eventId、orderId、orderVersion、symbolSequence 和累计
  成交量协调，不能用单一 `status` 字符串让两个服务各自更新（V2 §8.4）。

## 2. 订单模型

架构基线 §4.1 的请求字段（V2 OrderIntent 仍沿用）：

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
| `clientOrderId` | 客户端幂等键 |
| `symbolConfigVersion` / `riskConfigVersion` / `feeConfigVersion` | 配置版本 |

Hedge Mode 四种业务动作：

| 业务动作 | side | positionSide | positionAction |
|---|---|---|---|
| 开多 | BUY | LONG | OPEN |
| 平多 | SELL | LONG | CLOSE |
| 开空 | SELL | SHORT | OPEN |
| 平空 | BUY | SHORT | CLOSE |

V2 §14.3/ADR-0012：平仓订单必须绑定目标 `positionId`；同一用户同一 symbol/side 可以有多条
独立仓位，不能只凭 symbol/side 猜测扣减。新开仓必须明确创建新 positionId 或显式追加到已有
positionId。

## 3. V2 下单流程（§5.1）

### 阶段 A：OMS 接收意图

1. 客户端提交 `NewOrderRequest`；
2. Gateway 鉴权、限流、协议字段校验；
3. OMS 校验 symbol、基础精度格式、clientOrderId 是否重复（入口层幂等保护）；
4. OMS 生成 OrderIntent/命令，写入可靠 Outbox 或 Kafka Producer 事务边界，发送
   `ledger.user-command`（Key=userId；下单/撤单同一 Topic）；
5. 此时订单处于 `PENDING_LEDGER`，不能返回「已进入撮合」，可返回已受理/处理中。

### 阶段 B：Ledger 校验并冻结

Ledger 按 userId 路由：

1. 检查 eventId/clientOrderId 幂等；
2. 检查用户交易状态、symbol 状态、配置版本；
3. 检查订单类型、方向、PositionSide、Open/Close、数量、价格、tick/step；
4. 检查当前 Position、活动订单、可平数量、用户风险限制；
5. 计算初始保证金和手续费预留；Cross/Isolated 使用不同资金归属；
6. 同一次 Ledger Apply 原子执行：available → hold/reservation；建立订单；增加订单版本；
   写 Ledger Entry；生成 `ORDER_READY` Outbox；
7. Apply 成功后订单状态变为 `READY_TO_ROUTE`；
8. Ledger Event Publisher 发布 `ledger.matching-command`（Key=symbol；下单/撤单/强平统一）。

原子不变量：如果 Ledger 没有成功建立 reservation，不能存在可被 Matching 消费的 ORDER_READY；
如果 ORDER_READY 已发布，Ledger 必须能通过 Snapshot/Log 恢复出对应冻结和订单。

### 阶段 C：撮合

1. Matching Gateway 消费 `ledger.matching-command`（`PLACE_ORDER`/`CANCEL_ORDER`/
   `LIQUIDATION_ORDER`/`REDUCE_ONLY_ORDER`）；
2. 按 symbol 路由到 JRaft Group；
3. Matching 提交 Raft 命令，状态机 Apply：入簿/立即成交/拒绝/IOC 剩余取消等；
4. Matching 生成有序的 Trade、OrderLifecycle、Depth 事件；Q30 建议 Trade+OrderLifecycle
   统一为 `matching.execution-event`（ADR-0018 draft）；
5. 事件必须写入与 Raft 可恢复关联的持久化 Outbox/事件日志，不能只留在 Leader 内存；
6. Event Publisher 发布执行事实（建议 `matching.execution-event`）与 `matching.depth`。

### 阶段 D：Ledger 结算

1. Ledger Trade Ingestor 消费 Trade Event；
2. 拆成 Maker/Taker 两个 user-side settlement posting；
3. 按用户分片路由；同一用户内严格顺序；
4. Ledger Apply 检查 tradeId、orderId、累计成交量、订单 reservation、positionVersion 和规则版本；
5. 双方分别结算：实际手续费、消耗订单预留、增加/减少仓位、已实现盈亏、保证金和订单累计成交；
6. 产生 TradeSettled、PositionChanged、AccountChanged、OrderChanged；
7. Projector 写 MySQL 历史；Risk Monitor 消费权威事件；Push Service 推送私有更新。

## 4. 订单状态

V2 §8.4 明确订单存在两个关联状态：

- **Ledger Order State**：资金预留/结算/业务订单状态；
- **Matching Order State**：是否已进入订单簿、撮合剩余量、撮合侧终态。

状态示例（V2/旧草案）：

```text
PENDING_LEDGER -> READY_TO_ROUTE -> ACCEPTED -> PARTIALLY_FILLED -> FILLED
                                      |
                                      +-> CANCELED
PENDING_LEDGER/READY_TO_ROUTE/ACCEPTED -> REJECTED
```

> 源文档明确指出订单在两个状态机中分别维护；上述状态集合是示例，最终 Ledger/Matching 状态
> 与迁移条件仍需在接口契约中定稿。部分成交后撤单的已成交部分仍结算，剩余部分释放 Reservation。

## 5. 撤单流程（V2 §5.3）

1. OMS 发 `CancelIntent` 到 Ledger；
2. Ledger 校验订单属于用户、状态可撤、无旧版本冲突；标记 `CANCEL_PENDING`，保留资金预占；
3. Ledger 发 `CancelReady` 给 Matching；
4. Matching 在该 symbol Raft Group Apply 撤单；如果先成交则返回已成交/部分成交结果，如果
   撤单先成功则从订单簿删除；
5. Matching 发 `CANCEL_CONFIRMED` / `CANCEL_REJECTED` / 最终累计成交量；
6. Ledger 根据确认的剩余数量释放未成交部分 reservation；已成交部分仍按 Trade Event 结算；
7. 只有 Ledger Apply 完成后，用户可用余额才增加。

禁止在用户刚发起撤单时提前释放冻结金额，因为成交与撤单在撮合侧可能竞争。

## 6. 市价单与 IOC

V2 §5.4 建议市价单在 OMS/策略层转换为受保护的 IOC 限价单，携带明确保护参考价和价格上下限；
Ledger 预留基于保护价格估算的资金/手续费；撮合按保护价格执行；最终只按真实成交量结算，
剩余 reservation 由最终订单生命周期事件释放。

## 7. 撮合状态机与输出

架构基线 §8.1/§6.4 的确定性要求继续适用：

- OrderBook 价格档位、FIFO 队列、orderId 索引、剩余数量、订单状态/版本、幂等集合；
- 价格优先、时间优先；
- `onApply` 确定性：不能依赖本机时间、外部行情、随机数、非确定性迭代顺序；
- 不能在 `onApply` 中直接调用 Kafka、NATS、WebSocket 或 Ledger RPC；
- 外部副作用由可恢复事件发布器完成。

Matching 输入（V2 §8.2）：

- `ORDER_READY`：Ledger 已冻结并批准；
- `CANCEL_READY`：Ledger 已记录撤单请求；
- `LIQUIDATION_ORDER_READY` / `ADL_ORDER_READY`：Ledger 已确认仓位、数量和 fencing；
- Config activation / trading halt 等受控命令。

Matching 输出（V2 §8.3）：

- `TRADE`：成交事实，必须可靠持久化；
- `ORDER_ACCEPTED` / `ORDER_REJECTED`；
- `ORDER_CANCELED` / `CANCEL_REJECTED`；
- `ORDER_EXPIRED` / `IOC_REMAINDER_CANCELED`；
- `DEPTH_SNAPSHOT` / `DEPTH_DELTA`。

**Depth Event 是市场深度，不交给 Ledger 做资金结算**（V2 §2.3）。深度与成交/生命周期必须
分开定义 Schema。Matching 的 depth snapshot API 与 delta sequence 在 Leader 切换后的连续性
仍需实现阶段确认（V2 §9.1）。

## 8. 命令流与 Topic 决议（2026-12-31）

- OMS → Ledger：统一 `ledger.user-command`（Key=userId），`NEW_ORDER`/`CANCEL_ORDER`；
  下单/撤单不再分 Topic（ADR-0014）；
- Ledger → Matching：统一 `ledger.matching-command`（Key=symbol），`PLACE_ORDER`/
  `CANCEL_ORDER`/`LIQUIDATION_ORDER`/`REDUCE_ONLY_ORDER`（ADR-0015）；
- Matching Gateway 消费命令并按 symbol 路由到 JRaft Group；ACK/Offset/fencing 仍待冻结；
- Q30 建议 Trade+OrderLifecycle 统一 `matching.execution-event`（ADR-0018 draft）；
- 多 OMS 入口排序、多 Ledger Group 汇聚顺序、Q30 最终 Topic 决议仍是开放项。

> 旧 V2 的 `order.intent`/`order.cancel-intent`、`ledger.order-ready`/`ledger.cancel-ready`
> 拆分方案已被取代（Q8/Q31/Q32 方向已定）。

## 9. 活动挂单限制

V1.1 §12.4 的「每用户所有币对合计 200 笔活动挂单」规则未在 V2 中重新确认。V2 中活动订单由
Ledger 管理；是否保留 200 笔限制、如何计数、条件单是否计入，需在 V2 中确认（V2 §29.2 的
订单/资金业务项）。

## 10. 不变量

- Ledger 未冻结成功前，订单不能进入 Matching；
- Matching 只消费 Ledger 已批准的 ORDER_READY/CANCEL_READY/LIQUIDATION_ORDER_READY；
- Matching 只产生撮合事实，不直接改资金/仓位；
- 同一订单累计成交量 ≤ 下单量；
- 同一日志序列与同一初始状态下，所有副本 Apply 得到相同状态；
- 部分成交、撤单竞争、手续费差额释放必须由 Ledger Apply 处理；
- Depth Event 不参与资金结算；
- 订单在两个状态机中的状态/版本可对账。

## 11. 验收（V1.1/V2 测试清单摘录）

- 同币对消息顺序；
- 重复 OrderIntent 不重复冻结；
- 并发下单抢同一余额不能超额冻结；
- Ledger Apply 中途故障/Leader 切换恢复一致；
- 部分成交、撤单竞争、手续费差额释放；
- Matching Trade 重发、Ledger Posting 重发；
- 同 symbol 的 ORDER_READY/CANCEL_READY 顺序；
- 深度 sequence gap 后重拉快照；
- 多独立仓位下平仓绑定 positionId；
- 撮合 Outbox 崩溃恢复不丢成交。

## 12. 待决策

- V2 是否冻结（Q33）；
- 多 OMS 入口排序协议（Q8 剩余）、Gateway ACK/Offset/fencing（Q10 剩余）；
- Q30 `matching.execution-event` 最终 Topic 决议；
- 订单状态机最终状态与两个状态机的映射；
- 订单类型全集、STP、改单/批量操作（V1.1 产品缺口）；
- 200 笔活动挂单限制是否保留；
- 新开仓默认是创建新 positionId 还是显式追加；
- 市价保护参考价、IOC/FOK/PostOnly 精确语义；
- Ledger/其他事件 ID 确定性（Matching 已确定）；
- 订单查询强一致/投影延迟。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §2.2–§2.3、§5、§7、§8、§9、§14.3、§19、§29.2–§29.3。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §4、§8、§12.4（历史背景）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§三。
- 用户决议：2026-12-27（ADR-0008/0009）；2026-12-31（ADR-0014/0015/0016/0017/0018）。
