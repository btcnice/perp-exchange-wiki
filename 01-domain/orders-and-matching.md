---
status: draft
owner: TBD
updated: 2026-12-27
---

# 订单与撮合（Orders & Matching）

## 1. 目标
确定性、可重放、价格优先/时间优先的撮合状态机。

## 2. 状态机

```
NEW → ACCEPTED → PARTIALLY_FILLED → FILLED
                 ↘ CANCELED / REJECTED / EXPIRED
```

## 3. 命令与事件（待定字段）

- 命令：`PlaceOrder`、`CancelOrder`、`ModifyOrder`（或 cancel+new）
- 事件：`OrderAccepted`、`OrderRejected`、`TradeExecuted`、`OrderCanceled`、`OrderFilled`

## 4. 规则（草案）

- 订单按 `symbol` 分区，单 symbol 内单写者串行处理。
- 限价/市价、IOC/FOK/Post-only、reduce-only 等支持范围：TBD。
- 自成交（STP）：拒绝 / 撤单 / 成交后处理，待定。
- 撮合事件必须携带：symbol、sequence、orderId、price、qty、timestamp。
- 同一事件不可重复成交；幂等键见 `ledger.md`。

## 5. 不变量
- 同一订单的累计成交量 ≤ 下单量。
- 成交价格符合价格优先/时间优先。
- 事件重放后得到相同订单簿。

## 6. 验收（待补）
- 给定订单序列 → 预期成交事件、order book 快照。
- 重复投递 / 进程重启后结果一致。

## 7. 待决策
- 订单类型全集；STP 策略；是否支持改单；最小价格/数量步进；撤单优先级。
