---
status: draft
owner: TBD
updated: 2026-12-31
---

# 下单校验与保证金/手续费预留

> **2026-12-31 决议**：OMS 只做接入与基础校验，不再做最终资金冻结；最终校验和冻结由 Ledger
> 在 `OrderIntentAccepted` Apply 中完成。OMS 发 `ledger.user-command`，Ledger 发
> `ledger.matching-command`。V1.1 的「OMS 本地 MySQL 事务冻结」模型已被 V2 取代。
> 字段见 `04-contracts`。

## 1. 目标

- OMS 做入口幂等、协议/字段格式保护；
- Ledger 做资金、仓位、保证金、手续费预留和最终风险校验；
- 冻结成功前，订单不得进入 Matching；
- 校验、冻结、订单创建、Ledger Entry、Outbox 在同一 Ledger Apply 中原子完成。

## 2. V2 校验分层

### 2.1 OMS（V2 §5.1、§7.1）

- API 接入、鉴权上下文、限流；
- 基础字段/格式校验；
- 生成全局唯一 requestId、clientOrderId、orderId；
- 写请求 Outbox 或可靠消息后发送 `ledger.user-command`；
- 维护请求受理状态和查询聚合，不覆盖 Ledger 订单状态；
- 处理幂等重试、超时查询和用户响应；
- 校验 symbol 是否存在、基础精度格式、clientOrderId 是否重复（入口层幂等保护）。

### 2.2 Ledger（V2 §5.1 阶段 B）

1. eventId/clientOrderId 幂等；
2. 用户交易状态、symbol 状态、配置版本；
3. 订单类型、方向、PositionSide、Open/Close、数量、价格、tick/step；
4. 当前 Position、活动订单、可平数量、用户风险限制；
5. 计算初始保证金和手续费预留；Cross/Isolated 使用不同资金归属；
6. 同一 Ledger Apply 原子执行：available → hold/reservation；订单；订单版本；Ledger Entry；
   `ledger.matching-command` Outbox；
7. 成功后订单状态 `READY_TO_ROUTE`；
8. Ledger Event Publisher 发布 `ledger.matching-command`（Key=symbol；下单/撤单统一）。

原子不变量：Ledger 没有成功建立 reservation，就不能存在可被 Matching 消费的
`ledger.matching-command`；命令已发布，Ledger 必须能通过 Snapshot/Log 恢复出对应冻结和订单。

## 3. 精度与最小名义价值

架构基线 §12.1/§12.2（V2 继续使用）：

```java
price.remainder(tickSize).compareTo(BigDecimal.ZERO) == 0
quantity.remainder(qtyStep).compareTo(BigDecimal.ZERO) == 0
```

```text
Notional = Price * Quantity * ContractMultiplier
Notional >= minNotional
```

使用 decimal/fixed-point，不用 double 做资金/价格计算（V2 §14.5/§10.3）。市价单需要基于
受保护参考价和撮合执行结果处理，不能只靠可能过时的 Last Price。

## 4. 市价保护

V2 §5.4 建议市价单在 OMS/策略层转换为受保护的 IOC 限价单，携带保护参考价和价格上下限；
Ledger 预留基于保护价格估算的资金/手续费；撮合按保护价格执行；最终只按真实成交量结算；
剩余 reservation 由最终订单生命周期事件释放。

V1.1 §12.3 的参考价（Mark/Index/Best Bid/Ask 等）最终选型仍未在 V2 中确认。

## 5. 保证金与手续费预留

V2 §6.6 的 Reservation 类型：

- `ORDER_INITIAL_MARGIN`：开仓订单初始保证金；
- `ORDER_FEE`：手续费预留；
- `CLOSE_QTY_LOCK`：平仓数量锁，不是资金冻结；
- `POSITION_ISOLATED_MARGIN`：逐仓持仓保证金；
- `CROSS_POOL_ORDER_IM`：全仓订单保证金占用；
- `LIQUIDATION_HOLD`：强平相关预留/锁定。

资金类 Reservation 满足：
`originalAmount = remainingAmount + consumedAmount + releasedAmount`。
平仓数量锁使用 quantity 维度 invariant。

部分成交：已成交部分按实际 fillQty 结算，对应保证金预留转持仓保证金/占用；实际手续费按
成交身份计算；未成交 leavesQty 的 reservation 继续存在；收到撮合撤单/IOC 终态后释放剩余
reservation（V2 §15.3）。

## 6. 活动挂单限制

V1.1 的「每用户所有币对合计 200 笔活动挂单」未在 V2 中重新确认。V2 中订单状态由 Ledger
管理；是否保留、如何计数、条件单是否计入需确认（V2 §29.2）。

## 7. 规则版本

V1.1 §11.3 的规则版本化原则仍适用于 V2 `ledger.user-command` / `ledger.matching-command`：
订单携带 symbol/risk/fee
config version；配置变更必须协调 Ledger、Matching、未成交订单与 Market/Index 算法。配置
版本化本身未列入 V1.1 已确认清单，V2 也未重新确认其冻结状态。

## 8. 不变量

- Ledger 最终校验/冻结成功前，订单不进入 Matching；
- 同一用户资金不被重复使用；
- Reservation 金额/数量守恒；
- 订单、冻结、Reservation、Ledger Entry、Outbox 在同一个 Ledger Apply 中原子完成；
- OMS 订单受理/超时不等于 Ledger 失败；
- 重复 `ledger.user-command` 不重复冻结；
- 风控/持久化/多数派不可用时 fail-closed（现有 Charter 不变量）。

## 9. 验收

- 重复 `clientOrderId` / 重复 `ledger.user-command` 不重复冻结；
- 并发下单抢同一余额不能超额冻结；
- 数量步长/价格 Tick/最小名义价值/最大数量；
- 市价保护与 IOC 剩余释放；
- 部分成交、撤单竞争、手续费差额释放；
- Ledger Apply 中途故障/Leader 切换恢复一致；
- 订单冻结按 Reservation 类型区分；
- Cross/Isolated 保证金归属正确；
- 多独立仓位平仓绑定 positionId。

## 10. 待决策

- V2 §29.2 订单/资金业务项：订单冻结模型（每订单独立 vs Cross Pool 统一预占）、平仓数量锁、
  多个 reduce-only 并存、手续费预留口径、钱包划转、订单查询一致性；
- 200 笔活动挂单限制是否保留；
- 市价保护参考价；
- 条件单/STP/改单；
- 正式 Symbol/Risk/Fee 参数；
- 舍入规则与残差账户。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§6.6、§7、§14、§15.3、§29.2。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §11、§12（历史背景）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P1。
