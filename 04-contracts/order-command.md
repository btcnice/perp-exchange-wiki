---
status: draft
owner: TBD
updated: 2026-12-31
---

# 订单命令与请求模型（Order Command）

> **V2 已由 ADR-0020 冻结；本文件仍为 draft（等待字段/排序/ACK/fencing 定稿）。**
> **2026-12-31 决议**：目标 256 币对、256 Partition、一币对一分区；OMS 发往 Ledger 的下单/
> 撤单统一 `ledger.user-command`（Key=userId）；Ledger 发往 Matching 统一
> `ledger.matching-command`（Key=symbol）；Matching Gateway 路由。Q8/Q9/Q31/Q32 的方向已
> 确定，多 OMS 入口排序/Gateway ACK/fencing 等待冻结。
> 订单领域规则见 [../01-domain/orders-and-matching.md](../01-domain/orders-and-matching.md)。

## 1. API（V2 §24.1）

- `POST /api/v1/orders`：创建订单意图，返回 requestId/orderId 和 `PENDING_LEDGER`；
- `DELETE /api/v1/orders/{orderId}`：提交撤单意图，返回 `CANCEL_PENDING`；
- `GET /api/v1/orders/{orderId}`：订单查询；强一致走 Ledger，普通历史查询可走 MySQL 投影。

源文档没有给出请求/响应 envelope、错误码、限流、鉴权字段的完整定义。

## 2. 订单请求字段（V1.1 §4.1，`ledger.user-command` payload 沿用）

| 字段 | 类型/取值 | 说明 |
|---|---|---|
| `userId` | Long | 用户 |
| `symbol` | String | 币对 |
| `side` | BUY / SELL | 买卖方向 |
| `orderType` | LIMIT / MARKET | 订单类型 |
| `positionSide` | LONG / SHORT | 仓位方向 |
| `positionAction` | OPEN / CLOSE | 开仓或平仓 |
| `marginMode` | CROSS / ISOLATED | 保证金模式 |
| `price` | BigDecimal | 价格 |
| `quantity` | BigDecimal | 数量 |
| `leverage` | Integer | 杠杆 |
| `timeInForce` | GTC / IOC / FOK / POST_ONLY | 有效期/撮合策略 |
| `clientOrderId` | String | 客户端幂等键 |
| `symbolConfigVersion` / `riskConfigVersion` / `feeConfigVersion` | 版本 | 配置版本 |

Hedge Mode 四种业务动作：

| 业务动作 | side | positionSide | positionAction |
|---|---|---|---|
| 开多 | BUY | LONG | OPEN |
| 平多 | SELL | LONG | CLOSE |
| 开空 | SELL | SHORT | OPEN |
| 平空 | BUY | SHORT | CLOSE |

**Position B（ADR-0012）**：平仓订单需绑定目标 `positionId`；新开仓需明确创建新 positionId
或显式追加到已有 positionId。V2 命令示例尚未给出 positionId 字段，属于待补契约。

## 3. 命令流与 Topic（2026-12-31 决议）

- 架构基线 §1.1 支持 LIMIT/MARKET、GTC/IOC/FOK/PostOnly；
- OMS → Ledger：统一 `ledger.user-command`（Key=userId），`commandType` 为 `NEW_ORDER`/
  `CANCEL_ORDER`；下单/撤单不再分 Topic（ADR-0014）；
- Ledger → Matching：统一 `ledger.matching-command`（Key=symbol），`commandType` 为
  `PLACE_ORDER`/`CANCEL_ORDER`/`LIQUIDATION_ORDER`/`REDUCE_ONLY_ORDER`（ADR-0015）；
- Mapping Gateway 校验 routeVersion/symbol 映射并路由到 symbol JRaft Group；ACK/Offset/fencing
  仍待冻结；多 OMS 入口排序协议仍待冻结；
- 建议携带 `commandId`、`commandType`、`userId`、`symbol`、`orderId`、`commandSequence`、
  `payload`；Ledger 的权威 `userSequence` 在 Apply 时生成（ADR-0017）；
- `commandType` 枚举（CANCEL_ALL/AMEND/批量等）仍待接口评议。

## 4. 撤单语义（V2 §5.3）

1. OMS 发 `ledger.user-command`（`CANCEL_ORDER`）到 Ledger；
2. Ledger 校验订单属于用户、可撤、无旧版本冲突；标记 `CANCEL_PENDING`，保留资金预占；
3. Ledger 发 `ledger.matching-command`（`CANCEL_ORDER`）给 Matching Gateway；
4. Matching Apply 撤单；先成交则返回已成交/部分成交，撤单先成功则从订单簿删除；
5. Matching 发执行事实（Q30 建议的 `matching.execution-event`）中的撤单结果/最终累计成交量；
6. Ledger 根据剩余数量释放未成交部分 reservation；已成交部分按 Trade 结算；
7. 只有 Ledger Apply 完成后，用户可用余额才增加。

不能在客户端刚提交撤单请求时就释放资金。

## 5. 请求幂等与超时（V2 §7.4）

- 幂等键：`userId + clientOrderId`（OMS 入口）与 `eventId` / `userId + clientOrderId`
  （Ledger）；
- OMS 等待 Ledger 结果超时，不等于 Ledger 失败；
- OMS 应按 requestId/clientOrderId 查询 Ledger，不能直接生成新 orderId 再重发；
- Kafka 重复投递同一个 `ledger.user-command`，Ledger 返回已有结果，不重复冻结；
- Matching 入单幂等为 `commandId`/`orderId + orderVersion`，撤单为 `commandId`/
  `cancelRequestId`。

## 6. 待决策

- 多 OMS 入口排序协议（Q8 剩余）；
- Gateway ACK/Offset/fencing（Q10 剩余）；
- Q30 `matching.execution-event` 最终 Topic 决议；
- `commandType` 枚举（CANCEL_ALL/AMEND/批量等）；
- `positionId` 在 `ledger.user-command`/`ledger.matching-command` 中的字段；
- 新开仓默认创建/追加策略；
- `clientOrderId` 长度/格式/作用域；
- 请求/响应协议与错误码；
- reduce-only、STP、条件单字段；
- 订单状态与接受/拒绝结果的事件定义。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §1–§9、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§7、§19、§24、§25、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§4.1、§4.4、§14.1。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P1、§三。
- 用户决议：2026-12-27（Q8/Q9，ADR-0008，已由 ADR-0014 取代）；2026-12-31（ADR-0014/0015/0017）。
