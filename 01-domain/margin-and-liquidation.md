---
status: draft
owner: TBD
updated: 2026-12-31
---

# 保证金、标记价与强平（Margin, Liquidation, ADL）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Liquidation Engine 只计算并发送指令，最终仓位与
> 资金变化必须由 Ledger Apply；Matching 只产生成交事实；强平订单也必须先经 Ledger 校验。
> Position 采用多独立仓位（positionId，ADR-0012）；逐仓 Case 绑定单个 positionId，全仓 Case
> 覆盖用户全部 Cross 仓位。保险基金是独立平台级账本，通过幂等跨域转账协调。
> 风控服务与风险快照见 [risk.md](risk.md)；资金费率见 [funding.md](funding.md)。
> 源文档明确：文中示例风险档位「未确认，禁止直接生产使用」。

## 1. 目标

在极端行情下保证账户权益、风险限额与强平过程可解释、可审计、可重放，
不产生不可控穿仓；强平/ADL/保险基金的资金流都有对应凭证。

## 2. 模式与对冲

架构基线已确认：

- Cross 全仓 + Isolated 逐仓；
- Hedge Mode 双向持仓；
- V1 Hedge Mode **不应默认**将 LONG/SHORT 名义价值完全抵消；逐方向评估风险，
  只有在明确设计、验证并批准对冲抵扣规则后才允许净额抵扣（§10.7）。

评审意见 V1 §二.6 指出：需要明确何时允许净额、组合保证金规则，避免互相矛盾。
该点未决。

## 3. 保证金基础公式

架构基线 §10.6、§22.3（USDT 线性永续）：

```text
Notional_i = abs(PositionQty_i) * MarkPrice_i * ContractMultiplier_i
InitialMargin = Notional / Leverage

UPnL_LONG = (MarkPrice - EntryPrice) * Quantity * ContractMultiplier
UPnL_SHORT = (EntryPrice - MarkPrice) * Quantity * ContractMultiplier

RealizedPnL_LONG = (ExitPrice - EntryPrice) * ClosedQty
RealizedPnL_SHORT = (EntryPrice - ExitPrice) * ClosedQty
```

源文档说明：假设合约乘数为 1；正式实现必须使用 symbol 配置中的 `contract_multiplier`。
强平和风险计算使用 Mark Price，不应直接使用 Last Price。

## 4. 维持保证金与风险档位

```text
MaintenanceMargin = Notional * MMR - MaintenanceAmount
MM_i = max(0, Notional_i * MMR_i - MaintenanceAmount_i)
```

Risk Tier 按币对配置（§10.7）：

- 名义价值区间；
- 最大杠杆；
- 初始保证金率（IMR）；
- 维持保证金率（MMR）；
- Maintenance Amount（维持保证金扣减额）。

Maintenance Amount 用于使档位边界的维持保证金连续；必须由风险策略正确配置，不能只复制
示例数值。风险档位检查不能只看已成交仓位，还要考虑未成交开仓订单可能形成的潜在敞口。

系统上限 100x、实际受 Risk Tier 限制（§19.1 已确认）；正式档位参数仍待确认。

### 4.1 示例风险档位（未确认，禁止直接生产使用）

架构基线 §19.3 用于说明多档 MMR 和 Maintenance Amount 的演示参数：

| Tier | 名义价值区间 | 最大杠杆 | IMR | MMR | Maintenance Amount |
|---|---|---|---|---|---|
| 1 | 0～50,000 | 100x | 1.00% | 0.50% | 0 |
| 2 | 50,000～250,000 | 50x | 2.00% | 1.00% | 250 |
| 3 | 250,000～1,000,000 | 20x | 5.00% | 2.50% | 4,000 |
| 4 | 1,000,000～5,000,000 | 10x | 10.00% | 5.00% | 29,000 |

源文档明确：这些数值只用于讲解公式和档位边界连续性，不是用户正式给定的风控参数。

## 5. 权益与风险率

架构基线 §22.3 的简化表达：

```text
IsolatedEquity_i = IsolatedMargin_i + UPnL_i - AccruedFees_i - AccruedFundingLiability_i
IsolatedRiskRatio_i = MM_i / IsolatedEquity_i

CrossEquity = CrossWalletBalance + Sum(CrossPositionUPnL)
              - AccruedFees - AccruedFundingLiability
CrossMM = Sum(CrossPositionMaintenanceMargin)
CrossRiskRatio = CrossMM / CrossEquity
```

- `CrossWalletBalance` 是合约账户中归属于 Cross 的余额口径，不是 Wallet Service 的
  链上/钱包余额；必须排除逐仓专属保证金和不属于 Cross Pool 的冻结用途；
- 若 Equity <= 0，风险状态直接进入最高风险级别，避免除零；
- 风险率统一定义为 `MM / Equity`，越高越危险；
- 预警阈值、禁止新增风险阈值、强平阈值和目标恢复阈值必须分别配置，不要复用。

架构基线 §29.3 要求至少配置并版本化：

`pre_liquidation_ratio`、`risk_restrict_ratio`、`liquidation_trigger_ratio`、
`target_recovery_ratio`、`max_partial_reduce_pct`、`max_liquidation_slippage`、
`max_partial_attempts`、`min_liquidation_qty`、`liquidation_order_ttl_ms`、
`insurance_fund_threshold`、`adl_trigger_policy`、`adl_ranking_algorithm_version`、
`adl_execution_price_rule_version`。

源文档明确：阈值当前尚未全部由用户确认，不得把文中示例数值当正式配置。

## 6. 订单潜在敞口与平仓锁定

架构基线 §22.4：

- 风险计算不能只看已成交仓位；未成交开仓订单可能增加名义价值和初始保证金占用；
- OMS 下单校验需要将当前 Position + 活动开仓订单潜在敞口纳入 Risk Tier 和保证金校验；
- Risk Monitor 需要消费 Reservation / Order 状态变化，维护风险状态；
- 平仓订单要区分可平数量锁定与开仓保证金预留；平仓订单不能增加仓位，但可能需要
  手续费预留并锁定可平数量，避免多个平仓单超额平仓。

## 7. 强平（Liquidation）

### 7.1 逐仓与全仓

架构基线 §23.1：

- 逐仓爆仓只针对一个 Position，使用该 Position 自己的 Isolated Margin，不得动用其他
  仓位保证金；
- **V2 §17.2**：逐仓 Case 必须绑定一个明确的 `positionId`
  `(userId, symbol, positionSide, positionId)`，只处理该独立 Position；
- 全仓爆仓是用户级事件，涉及该用户所有 Cross 仓位和共享 Cross Margin Pool；
- 同一用户全仓 Liquidation Case 必须串行执行，不能让 BTC、ETH 两个 Worker 同时消费
  同一个 Cross Pool 并分别发起减仓；
- **V2 §17.1**：所有最终仓位和资金变化由 Ledger Apply；Liquidation Engine 只计算计划、发指令；
- 强平指令必须经过 Ledger 的 positionVersion、markPriceVersion、riskConfigVersion 和 Case
  fencing 校验，再进入 Matching。

### 7.2 Liquidation Case 状态

源文档建议状态：

```text
DETECTED
 -> LOCKING
 -> CANCELING_ORDERS
 -> REFRESHING_STATE
 -> PARTIAL_LIQUIDATING
 -> FULL_LIQUIDATING
 -> BANKRUPTCY_PROCESSING
 -> INSURANCE_FUND_PROCESSING
 -> ADL_CHECK
 -> COMPLETED
```

可重试/异常状态：`RETRY_WAIT`、`PAUSED_MARKET_UNHEALTHY`、`FAILED_REQUIRES_REVIEW`。
每次迁移使用 `version` 乐观锁，并记录操作人/worker、fencing epoch、输入快照版本和迁移原因。

### 7.3 主要表

源文档给出以下表（均按 userId 维度分片；同一用户的 Case/Position/Order/Execution 记录
应落在同一逻辑 shard）：

- `liquidation_case`：case_id、user_id、liquidation_type、触发风险率、mark price 版本、
  risk snapshot 版本、risk config 版本、status、worker_id、fencing_epoch、version、
  retry_count；
- `liquidation_position`：case_id、user_id、symbol、position_side、margin_mode、
  initial_qty、remaining_qty、position_version、mark_price_version、risk_contribution、
  liquidity_score、priority_score、status；
- `liquidation_order`：instruction_id、case_id、user_id、symbol、position_side、
  client_order_id、order_id、requested_qty、executed_qty、remaining_qty、protected_price、
  status、sequence_no；
- `liquidation_execution`：execution_id、instruction_id、case_id、trade_id、user_id、symbol、
  executed_qty、execution_price、fee、settlement_status、settled_at。

唯一性约束包括 `uk_case_id`、`uk_case_position(case_id, symbol, position_side)`、
`uk_instruction`、`uk_case_sequence(case_id, sequence_no)`、`uk_client_order` 等。
完整 DDL 见架构基线 §23.3。

### 7.4 梯度减仓策略 A（已确认选择）

架构基线 §22.1 确认梯度减仓 A：优先降低风险贡献并考虑流动性。§23.4 的启发式：

```text
R_before = CurrentMaintenanceMargin / CurrentEquity
R_after_i(q) = SimulatedMaintenanceMarginAfterReduce(i,q)
               / SimulatedEquityAfterReduce(i,q)
DeltaRisk_i(q) = R_before - R_after_i(q)

PriorityScore_i(q) = DeltaRisk_i(q) * LiquidityScore_i
                      / (EstimatedExecutionCost_i(q) + epsilon)
```

- 目标是优先选择「风险改善效果好、流动性足、预计执行成本低」的仓位，不是简单选择
  亏损最大或名义价值最大的仓位；
- 模拟权益必须计入实际减仓对应的已实现盈亏、预计手续费、滑点、资金费用/其他应计负债变化；
- `DeltaRisk` 可能为负，减仓不保证风险率下降；
- 流动性输入：买卖价差、指定滑点区间深度、可成交量、盘口更新时间、最近成交量、
  Mark/Last 偏离和行情健康状态，归一化为 `LiquidityScore ∈ [0,1]`；
- 该公式是 V1 启发式，不是数学最优证明；若 `DeltaRisk <= 0` 或行情不健康，应重新评估
  候选仓位/执行方式，不能盲目执行。

### 7.5 减仓数量与执行

架构基线 §23.5：

- 按 symbol 的 qtyStep 向下取整，禁止超出实际可平数量；
- 受每轮最大减仓比例、最小下单数量、最大滑点、盘口深度、价格保护和最大尝试次数约束；
- 用离散候选数量模拟目标风险率；风险档位边界、费用和滑点可能造成非单调函数，不能
  无条件用二分搜索假设单调；
- 每轮生成 Reduce-Only IOC 强平指令；剩余未成交数量按实际成交结果处理；
- 订单受理不等于成交；成交不等于结算完成。只有结算成功事件到达后，才能把本轮执行量
  视为已反映到权威仓位；
- 每轮结算完成后重新获取 Position/Account 版本和最新 Mark Price，再计算风险。

### 7.6 强平订单语义

架构基线 §23.6：

```text
orderSource = LIQUIDATION
positionAction = CLOSE
reduceOnly = true
timeInForce = IOC
priority = LIQUIDATION（如撮合策略支持且规则已公开）
clientOrderId = liquidationCaseId + sequenceNo
```

保护价格由强平策略计算，不允许无限制扫盘。强平专用优先级、价格保护、是否允许穿越普通
订单等必须写入交易规则并经过市场公平性审查。

### 7.7 全仓锁与 fencing

架构基线 §23.7：

- 全仓 Case 创建后，对用户 Cross 风险敞口加业务锁：禁止新增 Cross 开仓风险，取消可能
  增加风险的活动订单；等待撤单确认；刷新所有 Cross 仓位；
- Worker 使用租约 + 单调递增 fencing epoch；
- 每个下游强平指令携带 `caseId`、`sequenceNo`、`epoch` 和 `positionVersion`；
  **V2 中由 Ledger 拒绝旧 epoch 或过期版本的指令**，并由 Ledger 记录 Case 锁/fencing；
- 全仓 Case 覆盖该用户全部 Cross 仓位，所有仓位级命令携带 positionId。

## 8. 保险基金

### 8.1 穿仓与覆盖

架构基线 §24.1 的概念表达：

```text
UncoveredLoss = max(0, BankruptcyObligation - LiquidationRecovery)
InsuranceCovered = min(AvailableInsuranceFund, UncoveredLoss)
ResidualLoss = UncoveredLoss - InsuranceCovered
```

源文档说明：破产价格是理论上权益耗尽的价格，不等于触发强平的 Mark Price；强平执行后按
实际成交价、实际数量、手续费和结算规则计算最终清算损益。具体符号和资金流向必须由账务
规则统一定义，以上为概念表达。保险基金扣减必须写入独立账本；若仍有 ResidualLoss，按平台
公开规则触发 ADL 或其他风险处置流程。

V2 §17.6、§18.1：保险基金是平台级权威账本，独立于用户合约账户；建议独立 Insurance Fund
Ledger/单独分片，不要让普通用户 Ledger 分片直接竞争写同一个全局保险基金余额；扣减命令携带
`liquidationCaseId`、`lossId`、`amount`、`currency`、`insuranceVersion`；余额不足返回不足量，
不得静默透支；与用户 Ledger 的资金补偿通过带 `transferId` 的幂等跨 Ledger 事件完成。

### 8.2 主要表

- `insurance_fund_account`：fund_id、asset、balance、version；
- `insurance_fund_ledger`：ledger_id、fund_id、asset、business_type、business_id、
  delta_amount、balance_after；
- `liquidation_loss_record`：loss_id、case_id、user_id、symbol、asset、
  bankruptcy_obligation、liquidation_recovery、uncovered_loss、insurance_covered、
  residual_loss、status。

保险基金是平台级账本，单独管理；用户级 Case/Position/Order/Execution 按 userId 分片。

## 9. ADL 引擎

架构基线 §22.1 确认 ADL 模式 A：独立 ADL Engine，排名后生成专用 ADL 执行指令。

### 9.1 候选与排名

§24.3、V2 §18.2：

- 候选仓位通常应满足：方向与待处置破产仓位相反、盈利、满足平台资格规则、
  未被其他清算/ADL 锁定、仍有可减仓数量；
- V2 中候选以独立仓位（positionId）为单位；执行前再次校验 positionVersion、方向、数量、
  锁状态和 Mark Price 版本；
- ADL 只发专用指令，实际减仓和资金变更仍走 Ledger + Matching + Trade Settlement；
- 候选人不足时，Case 进入 `RESIDUAL_LOSS_UNCOVERED` 或人工处置状态，不能伪装成功；
- 排名公式由平台规则确定。示例：

```text
PnLRatio = EligibleUnrealizedPnL / InitialMarginBasis
ADLScore = PnLRatio * LeverageFactor
```

源文档明确：这只是示例，不是行业统一公式。必须定义 InitialMarginBasis、盈利口径、
杠杆口径、仓位方向、资金费和费用如何计入，并把算法版本写入每次排名快照。

### 9.2 主要表

- `adl_case`：adl_case_id、source_liquidation_case_id、symbol、bankrupt_position_side、
  required_reduce_qty、remaining_reduce_qty、residual_loss、ranking_algorithm_version、
  mark_price_version、status、version；
- `adl_ranking_snapshot`：adl_case_id、rank_no、user_id、symbol、position_side、
  position_version、position_qty、mark_price_version、unrealized_pnl、initial_margin_basis、
  pnl_ratio、effective_leverage、adl_score、algorithm_version；
- `adl_execution`：instruction_id、adl_case_id、user_id、symbol、position_side、ranking_no、
  requested_qty、executed_qty、execution_price、price_rule_version、position_version、status。

源文档说明：ADL 执行前再次校验候选人仓位版本、方向、可减仓数量、锁状态和价格规则；
ADL Engine 只发专用指令和跟踪结果，不直接更新账户或仓位；候选人不足时必须进入明确的
未覆盖损失处理状态，不能伪装成成功。

## 10. 评审指出的 P0 缺口（V2 进展）

V2 §16–§18 对 P0-9 的回应：

- Ledger 作为唯一权威，Liquidation/ADL 指令必须经 Ledger 校验和 Apply；
- 逐仓 Case 绑定 positionId；全仓 Case 是用户级、覆盖全部 Cross 仓位，并由 Ledger 加锁/
  fencing；
- 保险基金独立平台账本，通过幂等跨域 transferId 与用户 Ledger 协调；
- ADL 以独立仓位为候选，最终减仓仍走 Ledger/Matching/Trade；
- 提供了更完整的风险状态、强平流程、破产价格/保险/ADL 概念。

仍缺/未决（V2 §29.5 与 §29.1）：

- 破产价格、保险基金、ADL 的精确账务口径、排名公式和社会化损失政策；
- 强平 IOC 的专用撮合优先级、价格保护、最大滑点、订单 TTL；
- Mark Price 不健康时暂停自动强平还是使用备用源/保护价格；
- 全仓 Case 是否锁定全部 Cross 仓位（建议是，未最终拍板）；
- 保险基金/Ledger 跨分片转账的最终一致性与对账协议；
- 强平/ADL 参数与正式 Risk Tier。

评审意见 V1 P0-9 仍指出，状态机虽细，但还缺：

- 全仓 Case 跨多个 symbol 的撮合 Group，如何统一锁、撤单、减仓、结算和 fencing；
- ADL 候选人在不同用户 shard，如何生成全局排名、并发执行、避免同一仓位被重复 ADL；
- 保险基金是平台级账本，用户侧是分片账本，资金划转如何保证不重复、不丢失；
- 保险基金不足时的剩余穿仓损失、社会化分摊、平台兜底的政策；
- 强平/ADL 执行价格规则、破产价格、清算费率的最终定义；
- 风险监控基于 Kafka 异步事件，Mark Price 更新到风险快照的延迟是否有 SLA，
  是否会因延迟导致错误强平。

评审 §二 还指出保证金/权益口径需明确：EntryPrice 加权平均还是 FIFO；平仓、反手、部分成交的
已实现盈亏；手续费、资金费计入权益还是计入 PnL；Cross Equity 是否扣除未成交订单预占；
逐仓 isolated margin 与订单预占、持仓保证金的关系；Maintenance Amount 档位边界连续性；
风险率在高杠杆、负权益、空仓、多空对冲下的定义；强平价格/破产价格/ADL 执行价与保险基金
的完整公式；风险档位与最大持仓；USDT 稳定币风险；合约生命周期；财务/审计。

以上均未在本页做裁决，详见 [`../09-open-questions/README.md`](../09-open-questions/README.md)。

## 11. 不变量

- Ledger 是唯一交易状态权威；Liquidation Engine 只发指令；
- 逐仓 Case 绑定单个 positionId，不得动用其他仓位保证金；
- 同一用户全仓 Case 串行执行，覆盖全部 Cross 仓位；
- 强平订单走 Ledger 校验 → Matching → Ledger Apply 的可靠链路，不绕过撮合；
- 强平指令携带 fencing epoch / positionVersion，旧指令被 Ledger 拒绝；
- 保险基金/ADL 的每一笔资金流都有独立账本凭证，跨域转账带 transferId；
- 风险率、强平价格、保险基金扣减、ADL 排名可复现、可审计；
- 权益按账本口径计算，不重复扣减；
- 强平不能使账户出现未经会计处理的负余额。

## 12. 验收（源文档测试清单摘录）

- 同一用户多个币对同时触发 Cross 风险，不重复并发清算；
- 逐仓不得动用其他仓位保证金；
- 梯度减仓部分成交、零成交、滑点超限、成交后风险率反升；
- 强平 Case 重复事件、Worker 租约过期、旧 Worker fencing；
- 保险基金扣减幂等、穿仓金额复算；
- ADL 候选仓位版本变化、排名可复现、候选人不足；
- Mark Price 历史回放、极端行情；
- 强平/ADL/保险基金全链路测试（评审阶段 1）。

## 13. 待决策

- V2 §29.5：全仓 Case 是否锁定全部 Cross 仓位、强平 IOC 优先级/价格保护/最大滑点/TTL、
  破产价格/保险基金/ADL 精确账务口径与排名公式、社会化损失政策、Mark 不健康时是否暂停自动
  强平；
- 正式 Risk Tier、最大持仓量、合同乘数；
- 强平触发/恢复阈值、最大减仓比例、最大滑点、强平订单 TTL；
- 强平价格/破产价格/ADL 执行价格、清算费率；
- 保险基金规则与穿仓剩余损失政策；
- ADL 公式、候选资格与执行规则；
- 多空对冲/组合保证金规则；
- 资金来源/归属、复式记账科目与舍入规则；
- Mark Price 到风险快照的 SLA；
- 权益完整口径（费用、资金费、冻结用途、未成交订单预占）。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §14.3、§16、§17、§18、§29.1、§29.5。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §10.5–§10.7、§19.1、§19.3、§19.4、§22、§23、§24、§29.3、§30.3、§30.5。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P1、§二、§四、§五。
- 用户确认：V2 Position B（ADR-0012）、V2 保留 Hedge/Cross/Isolated（ADR-0013）。
