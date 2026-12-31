---
status: draft
owner: TBD
updated: 2026-12-31
---

# 风控（Risk Monitor 与风险数据）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Risk Monitor 订阅 Ledger 的 Account/Position/
> Reservation 事件与 Mark Price，维护风险快照；只输出判断和命令，不直接写 Ledger。V2
> 延续风控模式 A、梯度减仓 A、ADL A。保证金公式、强平、ADL、保险基金见
> [margin-and-liquidation.md](margin-and-liquidation.md)。

## 1. 目标

- 实时增量计算用户风险，定时全量扫描校验；
- 只产生风险判断和指令，不直接更新 Ledger 的账户/订单/仓位；
- 风险快照记录完整版本，可重建、可审计；
- 风控/持久化/多数派不可用时 fail-closed，不允许先放行；
- V2 中 Ledger 执行强平/ADL 指令时会再次校验最新 positionVersion、markPriceVersion、
  riskConfigVersion 和 Case fencing（V2 §16.2）。

## 2. 服务边界（源文档建议）

架构基线 §22.1 建议逻辑服务拆分如下；可按团队和流量合并部署，但代码职责必须分离：

- Market Price Engine：计算 Index Price、Mark Price；
- Risk Monitor：维护用户风险状态，实时增量计算、定时全量校验；
- Liquidation Engine：生成逐仓/全仓 Liquidation Case、梯度减仓和强平指令；
- Insurance Fund Service：保险基金余额、穿仓损失和资金账本；
- ADL Engine：候选人筛选、排名快照、ADL 专用指令和执行跟踪。

已确认选择（§22.1）：

- **风控模式 A**：实时增量计算 + 定时全量扫描校验；
- **梯度减仓 A**：优先降低风险贡献并考虑流动性；
- **ADL A**：独立 ADL Engine，排名后生成专用 ADL 执行指令。

风险服务只能产生风险判断和指令，不得直接更新 Ledger 账户/仓位；
V2 中实际资金、仓位变化必须经 Ledger Apply，成交事实由 Matching 产生，强平/ADL 订单也必须
先通过 Ledger 校验。

## 3. 风险状态输入

V2 §16.1：Risk Monitor 订阅 Ledger 的 Account/Position/Reservation 事件，以及 Mark Price：

- `accountVersion` / `positionVersion` / `reservationVersion`；
- `markPriceVersion` / `sourceHealth` / `eventTime`；
- `riskConfigVersion` / `symbolConfigVersion`；
- V1.1 §22.2 的 `position-event`、`account-event`、`reservation-event`、`risk-config-change`
  语义仍可沿用；V2 中这些事件由 Ledger 产生；
- 每个 Risk Snapshot 不得混用不兼容版本，记录全部输入版本和计算时间。

V2 §16.2 的风险状态：NORMAL、WARNING、RESTRICT、LIQUIDATION_PENDING、LIQUIDATING、RECOVERY。
Risk Monitor 按 symbol 找受影响用户、按 userId 重算 Cross/Isolated 风险；定时按 Ledger Shard
做全量校验，发现缺口则重建。

## 4. 风险计算

- 风险率统一为 `MM / Equity`，越高越危险；
- 预警、禁止新增风险、强平触发、目标恢复阈值分别配置，不要复用；
- 若 Equity <= 0，风险状态直接进入最高风险级别，避免除零；
- 未成交开仓订单的潜在敞口、平仓订单的可平数量锁定必须纳入；
- 公式、权益口径与示例风险档位见 [margin-and-liquidation.md](margin-and-liquidation.md)。

评审意见 V1 §二.3 指出：EntryPrice 加权平均还是 FIFO；平仓、反手、部分成交的已实现盈亏；
手续费、资金费计入权益还是计入 PnL；Cross Equity 是否扣除未成交订单预占；逐仓
`isolated_margin` 与订单预占、持仓保证金的关系；Maintenance Amount 档位边界连续性；
风险率在高杠杆、负权益、空仓、多空对冲下的定义——均需明确。

## 5. 实时增量 + 全量校验

架构基线 §22.5 的实时路径：

```text
Mark Price Event (symbol)
  -> Symbol Position Index
  -> 找到受影响的 userId / positionId
  -> 更新用户风险状态
  -> Cross 用户聚合所有 Cross Positions
  -> 生成 Risk Snapshot
  -> 达到阈值则发 Risk Event
```

Position/Account Event 路径（V2 中来自 Ledger）：

```text
Ledger Apply（结算/仓位/账户变化）
  -> Ledger Position/Account/Reservation Event
  -> Risk Monitor 按 userId 分片
  -> 更新 UserRiskState
  -> 重新计算 Cross / Isolated 风险
```

全量校验：

- 按 user shard 分批扫描账户、仓位、Reservation，与内存状态/风险快照比对；
- 发现版本缺口或漂移时重建该用户风险状态；
- 全量扫描用于校验和修复，不是每次行情更新都扫全库。

## 6. 风险快照

架构基线 §22.6 给出：

- `risk_user_snapshot`：user_id、margin_asset、margin_mode、equity、maintenance_margin、
  risk_ratio、risk_level、account_version、position_version、reservation_version、
  mark_price_version、risk_config_version、snapshot_version、calculated_at；
- `risk_position_snapshot`：user_id、symbol、position_side、margin_mode、position_qty、
  entry_price、mark_price、notional、unrealized_pnl、maintenance_margin、risk_ratio、
  position_version、mark_price_version、risk_config_version、calculated_at。
  **V2 Position B 下必须增加 positionId**（每个独立仓位一行），不能只按
  `(user_id, symbol, position_side)` 聚合覆盖。

风险快照是计算结果/可重建数据，**不是**账户、仓位或资金流水的权威来源。风险输入以 Ledger
账户/仓位/Reservation 为准；MySQL 仅保留可审计快照/查询投影。

## 7. 工程约束

- 规则可配置、可灰度、可回放、带版本号与审计（现有 Wiki 规范）；
- 高风险动作（提现、改规则）双人复核（现有 Wiki 规范）；
- 风控不可用时 fail-closed（现有 Charter / AGENTS 不变量）；
- 每笔风控决策应有原因码、规则版本、输入快照（现有 Wiki 规范）；
- 风险计算机不能绕过账户/结算链路写资金状态。

## 8. 不变量

- 禁止超仓位/超保证金订单进入撮合；
- 同一用户全仓 Liquidation Case 串行执行；
- 风险快照版本一致，不混合不同 Mark Price / Risk Config 版本；
- 风控不可用时拒绝新命令；
- 风险计算可重放、可审计；
- 风险服务只产生指令，不直接写账户/仓位。

## 9. 验收（源文档测试清单摘录）

- Mark Price 过期、异常跳变、来源不足、跨源偏离；
- Risk Monitor 重启重建、全量校验发现漂移；
- 同一用户多个币对同时触发 Cross 风险，不重复并发清算；
- 风险计算延迟、全量校验耗时；
- 风控挂掉时拒绝而不是放行；
- 规则命中/拒绝/强平的单元测试与回放用例。

## 10. 评审指出的缺口

评审意见 V1：

- P0-9：风险监控基于 Kafka 异步事件，Mark Price 更新到风险快照的延迟是否有 SLA，
  是否会因延迟导致错误强平；
- P1：风险事件顺序与版本、Mark Price 更新 fan-out、风险计算 SLO、延迟、全量校验；
- `contract_position` 唯一键与 `margin_mode` 已由 V2 Position B/ADR-0012 取代；
  `cross_margin_account` 冗余字段在 V2 Ledger 账户模型中由 Ledger 权威状态取代，MySQL 只做
  投影（仍需设计投影表与版本）；
- §二.7：USDT 稳定币风险（脱锚、链上转账风险、资金池风险）需定义极端情况下的估值和风控。

V2 进展：Risk Monitor 的输入明确为 Ledger 事件 + Mark Price；风险状态增加 NORMAL/WARNING/
RESTRICT/LIQUIDATION_PENDING/LIQUIDATING/RECOVERY；强平/ADL 指令执行前由 Ledger 再次校验
positionVersion/markPriceVersion/riskConfigVersion 和 Case fencing。

## 11. 待决策

- V2 风险状态/动作矩阵、风险计算 SLO、Mark 到风险快照的 SLA；
- 全量校验频率、范围、差异处置；
- 风险事件顺序/版本与幂等；
- 风险快照保留与归档（MySQL/TDengine 边界）；
- 多空对冲/组合保证金规则；
- USDT 稳定币风险处置；
- V2 Position B 下风险聚合与 positionId 的关系；
- 强平/ADL 参数（V2 §29.5）。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §14.3、§16、§17、§22.4、§27。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §18.5、§22、§29.3、§30.3、§30.4、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P1、§二、§四、§五。
- 现有 Wiki：`01-domain/risk.md` 历史草案（工程约束）。
