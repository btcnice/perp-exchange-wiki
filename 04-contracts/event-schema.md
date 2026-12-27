---
status: draft
owner: TBD
updated: 2026-12-27
---

# 事件 Schema（草案）

> 本页整理架构基线 V1.1 给出的事件字段。**最终 envelope、字段全集、版本兼容策略和错误事件
> 尚未定稿**；评审意见 V1 还指出事件 ID 必须确定性生成（见第 5 节）。

## 1. 当前 Wiki 草案 envelope

现有 Wiki 草案（待评审）：

```json
{
  "eventId": "uuid",
  "seq": 101,
  "schemaVersion": 1,
  "type": "OrderAccepted",
  "symbol": "BTC-USDT-PERP",
  "timestamp": 1766800000000,
  "payload": {
    "orderId": "O1001",
    "userId": "U1001"
  }
}
```

待定：

- 事件类型全集与 payload 字段；
- `seq` 的作用域（global / per symbol / per account）；
- 幂等键与 offset 的关系；
- 错误事件与拒绝原因码；
- 是否保留 `schemaVersion` / `sourceTopic` / `sourcePartition` / `sourceOffset` 等字段。

## 2. 订单事件字段（架构基线 §8.2）

```json
{
  "eventId": "uuid",
  "eventType": "ORDER_NEW",
  "orderId": "order-id",
  "clientOrderId": "client-id",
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
  "configVersion": 12,
  "riskConfigVersion": 5,
  "feeConfigVersion": 3,
  "sourceTopic": "contract-order",
  "sourcePartition": 0,
  "sourceOffset": 500
}
```

源文档说明：数值建议使用字符串形式序列化十进制数，避免 JSON Number 的浮点精度问题。

> 这里 `eventId` 示例为 `"uuid"`；评审意见 V1 P1 指出 eventId 若在 `onApply` 里用 UUID/当前
> 时间生成，主备可能不一致。确定性生成规则见第 5 节，尚未定稿。

## 3. 成交事件字段（架构基线 §8.3）

```json
{
  "eventId": "trade-event-id",
  "tradeId": "trade-id",
  "symbol": "BTCUSDT",
  "price": "90000.00",
  "quantity": "0.040",
  "makerOrderId": "maker-order",
  "takerOrderId": "taker-order",
  "makerUserId": 10001,
  "takerUserId": 10002,
  "makerSide": "SELL",
  "takerSide": "BUY",
  "makerPositionSide": "SHORT",
  "takerPositionSide": "LONG",
  "makerPositionAction": "OPEN",
  "takerPositionAction": "OPEN",
  "makerFeeRate": "0.0002",
  "takerFeeRate": "0.0005",
  "configVersion": 12,
  "riskConfigVersion": 5,
  "feeConfigVersion": 3,
  "raftGroupId": "BTCUSDT",
  "raftTerm": 18,
  "raftIndex": 90021,
  "symbolSequence": 120003
}
```

源文档强调：成交事件必须携带双方各自的开平仓语义，不能假定买方永远开多、卖方永远开空；
订单本身决定其 `positionSide` 和 `positionAction`。

## 4. 用户结算事件与 K 线 DTO

### 4.1 UserSettlementEvent

架构基线 §9.3 只定义拆分关系与幂等键，没有给出完整 JSON Schema：

- 输入：一条 Trade；
- 输出：`makerUserId` 与 `takerUserId` 各一条；
- `settlementId` 示例：`T100:USER_A` / `T100:USER_B`；
- 幂等键：`tradeId + userId + settlementType` 或全局唯一 `settlementEventId`；
- 相关表字段见 §13.3 `trade_settlement_record`。

最终 payload 字段、事件类型名和排序字段待定。

### 4.2 Kline DTO（架构基线 §26.3）

```json
{
  "eventId": "kline-event-id",
  "symbol": "BTCUSDT",
  "type": "TRADE",
  "interval": "1m",
  "startTime": 1798280000000,
  "endTime": 1798280059999,
  "open": "90000.00",
  "high": "90200.00",
  "low": "89950.00",
  "close": "90100.00",
  "volume": "0.700",
  "quoteVolume": "63000.00",
  "tradeCount": 4,
  "takerBuyVolume": "0.400",
  "takerSellVolume": "0.300",
  "isClosed": false,
  "version": 100,
  "eventTime": 1798280059000
}
```

数值以字符串传输，避免 JSON 浮点精度损失。Index/Mark Kline 的成交量字段应为空或按协议明确为
0/不适用，不能伪造真实成交量。

## 5. 事件 ID 与幂等

- 幂等键：见 [`../01-domain/accounts-and-settlement.md`](../01-domain/accounts-and-settlement.md)
  第 6.2 节与架构基线 §14.1；
- 来源消息幂等：`eventId` + `source topic/partition/offset`；
- 业务幂等：`tradeId`、`tradeId + userId + settlementType` 等；
- 评审 P1：`tradeId` / `eventId` 应由 `symbol + raftIndex + 子序号` 确定性生成，或由上游确定性
  分配；不应依赖 UUID/当前时间；
- 确定性生成规则仍为 open，见 [`../09-open-questions/review-p1.md`](../09-open-questions/review-p1.md)。

## 6. 版本与兼容

- 现有约定：字段变更走版本化，不破坏既有消费者（deprecation 流程 TBD）；
- 架构基线要求订单/成交携带 `symbolConfigVersion`、`riskConfigVersion`、`feeConfigVersion`；
- 撮合事件携带 `raftTerm`、`raftIndex`、`symbolSequence`；行情缓存携带 `version`/`priceVersion`；
- 最终 `schemaVersion` 的作用域、兼容窗口、废弃流程待定。

## 7. 事件类型（待补）

源文档出现或暗示的事件类型包括：`ORDER_NEW`、订单结果（接受/拒绝/撤单确认）、成交事实、
用户结算事件、配置变更、风险指令、强平/ADL 指令、mark/index 行情、K 线事件等。
最终事件类型全集和命名需统一。

## 8. 错误事件

错误事件与拒绝原因码尚未定义，见 [error-codes.md](error-codes.md)。

## 9. 待决策

- envelope 字段与 `schemaVersion` 作用域；
- 事件 ID 确定性生成；
- 事件类型全集与 payload schema；
- `contract-trade` 的 key/排序字段；
- UserSettlementEvent 的 payload 与 ordering 字段；
- 错误事件与拒绝原因码；
- deprecation/兼容策略。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §8.2–§8.3、§9.3、§13.3、§14.1、§25.4、§26.3、§27.5。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§四。
- 现有 Wiki：`04-contracts/event-schema.md` 历史草案。
