---
status: draft
owner: TBD
updated: 2026-12-27
---

# 风控（Risk Monitor 与风险数据）

> 本页整理架构基线 V1.1 的风险服务边界、风险输入、风险快照与全量校验。
> 保证金公式、强平、ADL、保险基金见 [margin-and-liquidation.md](margin-and-liquidation.md)。

## 1. 目标

- 实时增量计算用户风险，定时全量扫描校验；
- 只产生风险判断和指令，不直接更新 `contract_account` / `contract_position`；
- 风险快照记录完整版本，可重建、可审计；
- 风控/持久化/多数派不可用时 fail-closed，不允许先放行。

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

风险服务只能产生风险判断和指令，不得直接更新 `contract_account` 或 `contract_position`；
实际仓位、余额变化必须经 OMS/撮合/结算链路完成。

## 3. 风险状态输入

Risk Monitor 订阅（§22.2）：

- `mark-price`：Mark Price、priceVersion、eventTime、sourceHealth；
- `position-event`：结算成功后产生的 Position 变化；
- `account-event`：账户余额/冻结用途/保证金池变化；
- `reservation-event`：开仓订单冻结、撤单释放、订单状态变化；
- `risk-config-change`：Risk Tier、MMR、扣减额和风险参数版本变化。

风险状态不能混合不同版本的数据。每个 Risk Snapshot 应记录 `accountVersion`、
`positionVersion`、`reservationVersion`、`markPriceVersion`、`riskConfigVersion` 和计算时间。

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

Position/Account Event 路径：

```text
Settlement Commit
  -> position/account event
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

风险快照是计算结果/可重建数据，**不是**账户、仓位或资金流水的权威来源。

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
- P1：`contract_position` 唯一键与 `margin_mode`、`cross_margin_account` 冗余字段；
- §二.7：USDT 稳定币风险（脱锚、链上转账风险、资金池风险）需定义极端情况下的估值和风控。

## 11. 待决策

- 风险阈值、风险等级划分与动作矩阵；
- Mark Price 更新到风险快照的 SLA；
- 全量校验频率、范围、差异处置；
- 风险事件顺序/版本与幂等；
- 风险快照保留与归档；
- 多空对冲/组合保证金规则；
- USDT 稳定币风险处置。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §18.5、§22、§29.3、§30.3、§30.4、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P1、§二、§四、§五。
- 现有 Wiki：`01-domain/risk.md` 历史草案（工程约束）。
