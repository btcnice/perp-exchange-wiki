---
status: approved
owner: TBD
updated: 2026-12-31
adr: ADR-0005
---

# ADR-0005: 风控模式 A、梯度减仓 A 与 ADL A

> **V2 状态：继续有效。** V2 §16.2、§17 明确延续 V1.1 的实时增量 + 全量校验、梯度减仓 A、
> 独立 ADL Engine 方向；但执行必须经 Ledger Apply，具体强平/ADL 参数仍待 V2 §29.5 确认。

## Context

架构基线 V1.1 在 §22.1 与「最终架构基线」中标记了风控/清算策略的已确认选择：
风控模式、梯度减仓策略、ADL 模式。评审意见 V1 认为状态机和版本字段考虑较细，但
强平/ADL/保险基金的跨分片编排、会计和正式参数仍有 P0 缺口。

## Options

- **方案 A（已确认）**：
  - 风控模式 A：实时增量计算 + 定时全量扫描校验；
  - 梯度减仓 A：优先降低风险贡献并考虑流动性；
  - ADL A：独立 ADL Engine，排名后生成专用 ADL 执行指令。
- 源文档只记录了采用 A；没有为 B/C 方案提供完整对比，本 ADR 不补造备选方案细节。

## Decision

采用方案 A：

1. Risk Monitor 实时增量计算 + 定时全量校验，风险服务只产生风险判断和指令，不得直接更新
   `contract_account` / `contract_position`；
2. 逐仓爆仓只针对单个 Position；全仓爆仓是用户级事件，同一用户全仓 Case 串行执行；
3. 梯度减仓按「风险改善 + 流动性 + 执行成本」排序，每轮 Reduce-Only IOC，结算后重新评估；
4. ADL 独立 Engine，候选筛选、排名快照、专用指令和执行跟踪；执行前再次校验仓位版本、
   方向、可减仓数量、锁状态和价格规则；
5. 强平/ADL 指令携带 caseId、sequenceNo、epoch、positionVersion，旧 epoch/过期版本被拒绝；
6. 风险率统一定义为 `MM / Equity`；预警、限制新增风险、强平触发、目标恢复阈值分别配置。

**本 ADR 不确认**正式 Risk Tier、强平/ADL 价格、保险基金穿仓损失政策、ADL 排名公式、
跨分片编排细节、Mark Price 到风险快照的 SLA。以上仍是评审 P0-9 与源文档 §19.4 的未决项。

## Consequences

- 需要定义 Risk Tier、强平触发/恢复阈值、最大滑点、清算费率、保险基金阈值等正式参数；
- 需要设计全仓 Case 跨多个 symbol 撮合 Group 的统一锁、撤单、减仓、结算和 fencing；
- 需要设计 ADL 跨用户 shard 的全局排名与防重复执行；
- 需要设计保险基金平台账本与用户分片账本之间的资金流、穿仓损失政策；
- 需要明确 Mark Price 更新到风险快照的延迟 SLA，以及 Mark 不健康时的熔断/暂停策略；
- 复式记账、舍入规则、资金费率仍未补齐。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §21.3、§22、§23、§24、§29.3、§30.2、「最终架构基线」已确认第 8–10 条。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P1、§二、§四。
