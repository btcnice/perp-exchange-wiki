---
status: draft
owner: TBD
updated: 2026-12-31
---

# 事件 Schema（V2 草案）

> **V2 已由 ADR-0020 冻结；本文件因最终 Schema/Q30 仍为 draft。**
> **2026-12-31 决议**：目标 256 币对/256 Partition 一币对一分区；OMS→Ledger 统一
> `ledger.user-command`，Ledger→Matching 统一 `ledger.matching-command`；Matching Gateway；
> Q30 建议 Trade+OrderLifecycle 统一 `matching.execution-event`（ADR-0018 draft）。统一
> envelope 仍参考 V2 §19.2。数值/时间/版本字段要求见第 1 节。最终字段全集、版本兼容策略和
> 错误事件尚未定稿。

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

## 2. `ledger.user-command`（Q8/Q31，ADR-0014）

OMS 发往 Ledger 的下单/撤单合并为同一 Topic `ledger.user-command`（Key=userId），
`commandType` 为 `NEW_ORDER` / `CANCEL_ORDER`。示例：

```json
{
  "commandId": "cmd-unique-id",
  "commandType": "NEW_ORDER",
  "userId": "user-1001",
  "symbol": "BTCUSDT",
  "clientOrderId": "client-order-001",
  "orderId": "order-001",
  "commandSequence": 1024,
  "payload": {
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
    "feeConfigVersion": 3
  }
}
```

撤单使用相同 Topic/Key：`commandType=CANCEL_ORDER`、`commandId`、`userId`、`symbol`、`orderId`、
`commandSequence`。

- OMS 发送的是命令/下单意图，不是已授权撮合的订单；
- 重复命令通过 `commandId` 或业务幂等键去重；
- `commandSequence` 若由 OMS 产生，仅作入口顺序/重复检测依据；Ledger 的权威 `userSequence`
  在 Apply 时生成（ADR-0017）；
- 多 OMS 并发的入口排序协议仍待冻结（Q8 剩余）；
- 目标 256 个币对；Matching 命令/事件主链路 256 Partition、一币对一分区（ADR-0014）。

## 3. `ledger.matching-command`（Q10/Q32，ADR-0015）

Ledger → Matching 统一 `ledger.matching-command`（Key=symbol），`commandType` 包括
`PLACE_ORDER`、`CANCEL_ORDER`、`LIQUIDATION_ORDER`、`REDUCE_ONLY_ORDER`。命令至少包含：

```json
{
  "commandId": "lmc-001",
  "commandType": "PLACE_ORDER",
  "userId": 10001,
  "symbol": "BTCUSDT",
  "orderId": "order-001",
  "ledgerGroupId": "ledger-17",
  "ledgerIndex": 880012,
  "userSequence": 4002,
  "orderVersion": 1,
  "expectedOrderVersion": 0,
  "routeVersion": 3,
  "payload": {
    "positionSide": "LONG",
    "positionAction": "OPEN",
    "marginMode": "CROSS",
    "orderType": "LIMIT",
    "price": "90000.00",
    "quantity": "0.100",
    "timeInForce": "GTC"
  }
}
```

- `commandId` 用于 Matching 幂等；`orderVersion`/`expectedOrderVersion` 用于版本校验；
- Matching Gateway 校验 routeVersion/symbol 映射后路由到 symbol JRaft Group；
- 平仓/强平/ADL 订单需携带目标 `positionId`（Position B）；
- 多 Ledger Group 向同一 symbol 汇聚的发布顺序/重试/幂等仍待冻结（Q32 剩余）。

## 4. Trade、OrderLifecycle、Depth

### 4.1 Trade / Posting 与 `matching.execution-event`

Q30 建议将 Trade 与 OrderLifecycle 统一到 `matching.execution-event`（Key=symbol；
ADR-0018 draft；最终 Topic 决议待定）。Matching 事件的
`eventId = matchingGroupId + raftIndex + ordinal`（ADR-0016）；事件包含 symbol、symbolSequence、
eventType、commandId、orderId/tradeId、raftTerm/raftIndex、schemaVersion。

V2 §15.2 的用户侧 Posting 至少包含：

- tradeId、postingId、userId、symbol；
- orderId、side、positionSide、positionAction；
- fillPrice、fillQty、quoteQty；
- maker/taker、feeRate、feeAmount、feeAsset；
- matching group、raftTerm、raftIndex、symbolSequence；
- orderVersion、reservationId、configVersion。

V1.1 §8.3 的 Trade 事件字段仍可参考，但 V2 中 Matching 输出 Trade Fact，再由 Trade Fanout
拆 user Posting；执行事件/Posting 最终 Schema 与 Q30 一起冻结。

### 4.2 OrderLifecycle

V2 §8.3 输出包括 `ORDER_ACCEPTED`、`ORDER_REJECTED`、`ORDER_CANCELED`、`CANCEL_REJECTED`、
`ORDER_EXPIRED`、`IOC_REMAINDER_CANCELED`。Q30 建议与 Trade 一起进入
`matching.execution-event`；与 Ledger Order State 通过 eventId、orderId、orderVersion、
symbolSequence、累计成交量协调。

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

## 6. 幂等键（V2 §25.1 + 2026-12-31 决议）

| 场景 | 幂等键 |
|---|---|
| OMS 请求 | `userId + clientOrderId` |
| `ledger.user-command` | `commandId` / `userId + clientOrderId` |
| Matching 入单命令 | `commandId` / `orderId + orderVersion` |
| Matching 撤单 | `commandId` / `cancelRequestId` |
| Matching 执行事实 | `eventId`（`matchingGroupId + raftIndex + ordinal`）/ `tradeId` |
| Ledger 用户成交 Posting | `tradeId + userId + postingRole` |
| Funding | `fundingSettlementId + userId + positionKey` |
| Liquidation Case | `caseId` |
| 强平指令 | `caseId + sequenceNo` |
| ADL | `adlCaseId + userId + instructionId` |
| MySQL 投影 | `eventId` / `ledgerShardId + ledgerIndex` |
| Kline | `symbol + type + interval + openTime + revision` |

## 7. 事件 ID 与顺序

- Matching 事件：`eventId = matchingGroupId + raftIndex + ordinal`（ADR-0016）；
- `userSequence` 由 Ledger StateMachine Apply 时生成，只代表 Ledger 用户状态顺序（ADR-0017）；
- 顺序边界：`ledger.user-command` 按 userId；`ledger.matching-command` 按 symbol；
  `matching.execution-event`（Q30 建议）按 symbol；同一用户跨 symbol 由 Ledger Group Apply
  顺序决定；不能把 Kafka Offset、Raft Index、userSequence 互相推导；
- Q8/Q9/Q31/Q32 的方向已由 ADR-0014/0015 关闭；Q30 仍为建议（ADR-0018 draft），
  `matching.execution-event` 最终 Topic 决议待定。

## 8. 版本与兼容

- 字段变更走版本化，不破坏既有消费者（deprecation 流程 TBD）；
- 交易规则、订单/成交事件携带 config version；
- V2 的 `schemaVersion`、`barVersion`、`revision`、`sourceSequence`、`aggregateVersion` 等版本
  字段需要统一语义；
- 最终兼容窗口/废弃流程待定。

## 9. 待决策

- Q30 `matching.execution-event` 最终 Topic 决议；
- 多 OMS 入口排序协议、Gateway ACK/Offset/fencing、多 Ledger Group 汇聚顺序；
- envelope 最终字段/版本；
- Ledger/其他事件 ID 的最终规则；
- Trade/Posting/OrderLifecycle/Depth/Kline 最终 Schema；
- 错误事件与拒绝原因码；
- schemaVersion/barVersion/revision/routeVersion 的兼容策略。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §2–§9、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3.4、§7.2–§7.3、§8.2–§8.4、§9.1、§12.6、§15.2、§19、§25、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §8、§14、§26.3（历史字段参考）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§四。
