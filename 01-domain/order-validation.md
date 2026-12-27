---
status: draft
owner: TBD
updated: 2026-12-27
---

# 下单校验与保证金/手续费预留

> 来源：架构基线 §§11.2–11.3、§12、§19.1、§19.4。
> 本页是 OMS 下单校验的领域规则整理；具体错误码/API 字段仍待定义。

## 1. 目标

在下单进入 Kafka / 撮合之前，完成参数、规则、仓位、风险和保证金校验，
并在用户账户所属 MySQL 分片的本地事务中完成冻结、Reservation、Order、Counter、Outbox。

架构基线 §1.2 的关键语义：

- OMS 数据库事务提交成功，才允许订单事件进入 Kafka；
- Kafka ACK 只表示 Broker 已确认消息，不代表撮合成功；
- 撮合成功以 JRaft 状态机成功 Apply 为准；
- 结算成功以用户所在 DB 分片的本地事务提交为准。

## 2. 建议校验顺序（源文档）

架构基线 §12 给出的顺序：

1. 参数合法：symbol、side、orderType、positionSide、positionAction、marginMode；
2. 币对状态：ACTIVE；
3. 价格精度与 Tick Size；
4. 数量精度与 Qty Step；
5. 最小数量、单笔最大数量；
6. 最小名义价值；
7. 限价/市价价格保护、价差保护；
8. 用户全币对活动挂单数是否达到 200；
9. 平仓数量是否超过对应 LONG/SHORT 可平数量；
10. 当前仓位 + 未成交开仓订单潜在敞口是否超过 Risk Tier；
11. 用户杠杆是否小于等于 min(symbol max leverage, tier max leverage)；
12. 保证金和手续费预留是否充足；
13. MySQL 本地事务冻结资金、创建 Reservation、Order、Counter、Outbox；
14. 事务提交后异步发布 Kafka。

> 源文档使用「建议顺序」措辞；最终校验顺序、优先级和错误返回需在接口契约中定稿。

## 3. 精度与最小名义价值

### 3.1 Tick / Step

架构基线 §12.1：

```java
price.remainder(tickSize).compareTo(BigDecimal.ZERO) == 0
quantity.remainder(qtyStep).compareTo(BigDecimal.ZERO) == 0
```

使用 BigDecimal，不用 double 做资金/价格校验。

### 3.2 最小名义价值

```text
Notional = Price * Quantity * ContractMultiplier
Notional >= minNotional
```

市价单需要基于受保护参考价和撮合执行结果处理，不能只靠一个可能过时的 Last Price
保证成交名义价值（§12.2）。

## 4. 市价保护

架构基线 §12.3 的**建议**（不是已确认最终规则）：

- 将市价单转换为受保护的 IOC 限价执行；
- 参考价格需明确（例如 Mark、Index、Best Bid/Ask 或其他定义）；
- 价格保护上下限独立配置；
- 超出保护区间的档位不成交；
- 未成交剩余取消；
- 价差保护与市价价格保护分开校验。

Mark Price 用于风险和未实现盈亏，不代表所有订单保护场景都必须使用 Mark Price；
订单保护参考价需要独立定义并统一。参考价最终选哪种仍为未决项（源文档 §19.4 第 7 条）。

## 5. 用户级 200 笔活动挂单

源文档 §12.4：

```sql
UPDATE contract_user_order_counter
SET open_order_count = open_order_count + 1,
    version = version + 1
WHERE user_id = ?
  AND open_order_count < 200;
```

- 检查影响行数为 1；
- 完全成交或撤单确认后减少；
- 部分成交但仍有剩余挂单不减少；
- 条件单是否计入普通 200 笔限制待另行确定；
- 评审意见 V1 P1 指出计数必须由唯一事件源/幂等键更新并定期对账。

详细规则见 [orders-and-matching.md](orders-and-matching.md) 第 5 节。

## 6. 保证金与手续费预留（示例）

架构基线 §12.5 的示例（**示例参数，不是正式费率**）：

```text
BTC 90,000 USDT，数量 0.1，10 倍杠杆：
Notional = 90,000 * 0.1 = 9,000 USDT
Initial Margin = 9,000 / 10 = 900 USDT
Taker Fee Reserve = 9,000 * 0.0005 = 4.5 USDT
Total Reserve = 904.5 USDT
```

- 成交 Maker 时示例实际费率为 0.0002，实际手续费 1.8 USDT，多预留的 2.7 USDT 释放；
- 成交 Taker 时实际手续费 4.5 USDT；
- 部分成交时：已成交部分对应订单保证金预占转为持仓保证金占用；已成交部分手续费按实际
  身份结算；未成交部分继续保持订单保证金和手续费预留；撤单确认后释放剩余订单预占。

架构基线 §11.2 说明：开仓下单按 Taker 费率预留手续费；成交时按实际 Maker/Taker 身份
结算，多余预留释放。Maker/Taker 费率按 feeGroup/VIP/用户费率组配置，不写死在代码中。

## 7. 规则版本

架构基线 §11.3：

- OMS 订单保存 `symbolConfigVersion`、`riskConfigVersion`、`feeConfigVersion`；
- 订单事件携带配置版本；
- 成交事件保留对应版本；
- 结算使用成交时对应费率/规则版本；
- tick size、qty step 等影响订单簿解释的规则变更，必须协调撮合端和未成交订单，
  不能仅更新 Redis 后立即生效；
- 配置中心发布变更事件，各服务加载并确认版本后再切换 ACTIVE。

## 8. 不变量

- 同一用户冻结资金不被重复使用；
- Reservation 守恒：
  `original_amount = remaining_amount + consumed_amount + released_amount`；
- 订单冻结、Order、Reservation、Counter、Outbox 必须在同一用户 DB 本地事务中完成；
- OMS 事务提交前，订单事件不得进入 Kafka；
- 撤单请求成功响应不释放资金，必须等撮合侧撤单确认；
- 风控/持久化/多数派不可用时 fail-closed，不允许先放行（现有 Charter 不变量）。

## 9. 验收（源文档测试清单摘录）

- 重复 `clientOrderId`；
- 余额不足；
- 数量步长错误、价格 Tick 错误；
- 最小名义价值不足、单笔最大数量超限；
- 用户全币对 200 笔边界并发下单；
- 下单事务提交后 Publisher 宕机；
- Kafka ACK 后 Outbox 更新失败；
- 撤单与成交竞争；
- 同一用户并发下单争用同一余额，Reservation 不超额；
- 手续费预留与 Maker/Taker 实际费用差额释放；
- 钱包转入/转出重复事件和失败补偿。

详见 [`../05-standards/testing-and-acceptance.md`](../05-standards/testing-and-acceptance.md)。

## 10. 待决策

- 最终错误码与拒绝原因；
- 市价保护参考价格；
- 条件单是否计入 200 笔；
- qty_step 是否等于 min_order_qty（源文档 §19.4 第 1 条）；
- 正式费率、风险档位、最小名义价值；
- 交易对配置保护比例的最终值。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.2、§11.2–§11.3、§12、§19.1、§19.4、§20.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P1。
