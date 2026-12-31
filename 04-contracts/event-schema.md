---
status: draft
owner: TBD
updated: 2026-12-31
---

# 事件 Schema（V2 草案）

> **V2 架构（2026-12-31 同步，待冻结）**：统一 envelope 来自 V2 §19.2；订单从 OMS 的
> OrderIntent 进入 Ledger，冻结后产生 OrderReady；成交 Trade 进入 Ledger 形成 Posting。
> 数值/时间/版本字段要求见第 1 节。V2 Topic 划分与 Q8/Q31/Q32 仍待拍板。
> 最终字段全集、版本兼容策略和错误事件尚未定稿。

## 1. 统一 Envelope（V2 §19.2）

```json
{
  "eventId": "uuid",
  "eventType": "TRADE_POSTING",
  "schemaVersion": 1,
  "aggregateType": "USER",
  "aggregateId": "10001",
  "aggregateVersion": 4003,
  "source": "LEDGER",
  "sourceShard": "ledger-17",
  "sourceIndex": 880013,
  "eventTime": 1798500000123,
  "traceId": "trace-001",
  "payload": {}
}
```

- 价格、数量、费率、金额统一使用十进制字符串；
- 时间戳统一毫秒或微秒，字段名必须标明单位；
- Ledger 事件另需 `ledgerShardId`/`ledgerGroupId`、`ledgerIndex`/`ledgerSequence`、`userId`、
  `aggregateId`、`aggregateVersion`、`eventType`、`eventTime`、`schemaVersion`、业务 payload 和
  规则版本（V2 §3.4）；
- V2 §25.2：Kafka Offset、Raft Commit/Applied Index、Business Apply Offset、Ledger
  userSequence、MySQL Projection Checkpoint 不在同一命名空间，不能互相赋值。

## 2. OrderIntent（V2 §7.2）

```json
{
  "eventId": "evt-order-intent-001",
  "eventType": "ORDER_INTENT",
  "orderId": "ord-001",
  "clientOrderId": "client-001",
  "userId": 10001,
  "symbol": "BTCUSDT",
  "side": "BUY",
  "positionSide": "LONG",
  "positionAction": "OPEN",
  "marginMode": "CROSS",
  "orderType": "LIMIT",
  "price": "90000.00",
  "quantity": "0.100",
  "timeInForce": "GTC",
  "leverage": 10,
  "symbolConfigVersion": 12,
  "riskConfigVersion": 5,
  "feeConfigVersion": 3,
  "requestTime": 1798500000000
}
```

- OMS 发送的是下单意图，不是已授权撮合的订单；
- `clientOrderId` 入口幂等；`orderId` 全局唯一；
- V2 §19 的 `order.intent` / `order.cancel-intent` 与 Q8 合并命令流决定冲突，见 Q31。

## 3. OrderReady（V2 §7.3）

```json
{
  "eventId": "evt-order-ready-001",
  "eventType": "ORDER_READY",
  "orderId": "ord-001",
  "userId": 10001,
  "symbol": "BTCUSDT",
  "side": "BUY",
  "positionSide": "LONG",
  "positionAction": "OPEN",
  "marginMode": "CROSS",
  "price": "90000.00",
  "quantity": "0.100",
  "reservationId": "res-001",
  "reservedMargin": "900.00",
  "reservedFee": "4.50",
  "ledgerShardId": 17,
  "ledgerIndex": 880012,
  "userVersion": 4002,
  "configVersion": 12
}
```

- `OrderReady` 必须证明 Ledger 已成功 Apply；
- Matching 只消费 OrderReady，不消费未冻结 OrderIntent；
- 平仓/强平/ADL 订单需携带目标 `positionId`（Position B）。

## 4. Trade、OrderLifecycle、Depth

### 4.1 Trade / Posting

V2 §15.2 的用户侧 Posting 至少包含：

- tradeId、postingId、userId、symbol；
- orderId、side、positionSide、positionAction；
- fillPrice、fillQty、quoteQty；
- maker/taker、feeRate、feeAmount、feeAsset；
- matching group、raftTerm、raftIndex、symbolSequence；
- orderVersion、reservationId、configVersion。

V1.1 §8.3 的 Trade 事件字段（买卖双方订单/用户、maker/taker 费率、position semantics、
raftGroup/term/index、symbolSequence 等）仍可参考，但 V2 中 Matching 输出 Trade Fact，再由
Trade Fanout 拆 user Posting；最终 Trade/Posting Schema 待定。

### 4.2 OrderLifecycle

V2 §8.3 输出包括 `ORDER_ACCEPTED`、`ORDER_REJECTED`、`ORDER_CANCELED`、`CANCEL_REJECTED`、
`ORDER_EXPIRED`、`IOC_REMAINDER_CANCELED`。V2 §8.4 要求与 Ledger Order State 通过 eventId、
orderId、orderVersion、symbolSequence、累计成交量协调。

### 4.3 Depth（V2 §9.1）

```json
{
  "eventType": "DEPTH_DELTA",
  "symbol": "BTCUSDT",
  "symbolSequence": 8801001,
  "prevSequence": 8801000,
  "bids": [["90000.0", "1.20"]],
  "asks": [["90010.0", "0.80"]],
  "eventTime": 1798500000123,
  "raftTerm": 22,
  "raftIndex": 991002
}
```

Depth 是订单簿市场状态，不进入 Ledger 做资金结算；需要 snapshot API 与 sequence 连续性协议
（V2 §9.1）。

## 5. Kline（V2 §12.6）

V2 要求 Kline payload 带 `barVersion`、`startTime`、`isClosed`、`sourceSequence`；NATS Subject
为 `market.kline.update.{symbol}.{type}.{interval}` 与
`market.kline.closed.{symbol}.{type}.{interval}`。V1.1 §26.3 的 Kline DTO 可作字段参考，
最终 Schema 需按 V2 的 revision/barVersion 语义定稿。数值使用字符串；Index/Mark Kline 不伪造
成交量。

## 6. 幂等键（V2 §25.1）

| 场景 | 幂等键 |
|---|---|
| OMS 请求 | `userId + clientOrderId` |
| Ledger OrderIntent | `eventId` / `userId + clientOrderId` |
| Matching 入单 | `orderId + orderVersion` |
| Matching 撤单 | `cancelRequestId` |
| Matching Trade | `tradeId` |
| Ledger 用户成交 Posting | `tradeId + userId + postingRole` |
| Funding | `fundingSettlementId + userId + positionKey` |
| Liquidation Case | `caseId` |
| 强平指令 | `caseId + sequenceNo` |
| ADL | `adlCaseId + userId + instructionId` |
| MySQL 投影 | `eventId` / `ledgerShardId + ledgerIndex` |
| Kline | `symbol + type + interval + openTime + revision` |

## 7. 事件 ID 与顺序

- 评审 P1 指出 `tradeId`/`eventId` 不能依赖 UUID/当前时间在 `onApply` 中生成，应由
  `symbol + raftIndex + 子序号` 确定性生成或由上游确定性分配；V2 未明确最终规则；
- V2 §19.1 顺序：`order.intent` 按 userId；`ledger.order-ready` 按 symbol；`matching.trade`
  按 symbol；同一用户跨 symbol 由 Ledger Shard/userSequence 决定；
- Q31/Q32 的 Topic 划分和 OrderReady/CancelReady 顺序仍待拍板。

## 8. 版本与兼容

- 字段变更走版本化，不破坏既有消费者（deprecation 流程 TBD）；
- 交易规则、订单/成交事件携带 config version；
- V2 的 `schemaVersion`、`barVersion`、`revision`、`sourceSequence`、`aggregateVersion` 等版本
  字段需要统一语义；
- 最终兼容窗口/废弃流程待定。

## 9. 待决策

- V2 是否冻结（Q33）；
- Topic 划分与 Q8/Q31/Q32；
- envelope 最终字段/版本；
- 事件 ID 确定性生成；
- Trade/Posting/OrderLifecycle/Depth/Kline 最终 Schema；
- 错误事件与拒绝原因码；
- schemaVersion/barVersion/revision 的兼容策略。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3.4、§7.2–§7.3、§8.2–§8.4、§9.1、§12.6、§15.2、§19、§25、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §8、§14、§26.3（历史字段参考）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§四。
