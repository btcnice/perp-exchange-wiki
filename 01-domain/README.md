---
status: draft
owner: TBD
updated: 2027-01-01
---

# 01 · 领域文档

> **V2 + 2026-12-31 决议（V2 已冻结，ADR-0020）**：目标 256 币对/256 Partition 一币对一分区；Ledger 是唯一
> 交易状态权威；MySQL 是历史/查询投影；Position 采用多独立仓位（positionId）；OMS 只发
> `ledger.user-command`，Ledger 冻结后发 `ledger.matching-command` 才能撮合；Matching Gateway；
> `userSequence` 由 Ledger Apply 生成。总体见 ADR-0010；已确认子项见 ADR-0011/0012/0013；
> 2026-12-31 决议见 ADR-0014 至 ADR-0018。

| 文档 | 说明 | 状态 |
|---|---|---|
| [v1/README.md](v1/README.md) | V1 已冻结需求基线总览（Matching/Ledger/Risk/LS/Market Data；2027-01-01） | approved |
| [orders-and-matching.md](orders-and-matching.md) | V2 `ledger.user-command` → Ledger 冻结 → `ledger.matching-command` → Matching；订单/撤单/事件 | draft |
| [order-validation.md](order-validation.md) | OMS 基础校验 vs Ledger 最终校验；保证金/手续费预留 | draft |
| [accounts-and-settlement.md](accounts-and-settlement.md) | Ledger 账户、Position B、userId 分片、Trade Posting、结算收敛到 Ledger | draft |
| [ledger.md](ledger.md) | Ledger 状态机、Account/Hold、复式账本、MySQL 投影、WAL/Snapshot | draft |
| [margin-and-liquidation.md](margin-and-liquidation.md) | 保证金公式、Risk Tier、强平/ADL/保险基金（经 Ledger） | draft |
| [risk.md](risk.md) | Risk Monitor、Ledger 风险输入、快照、实时增量 + 全量校验 | draft |
| [funding.md](funding.md) | V2 Funding Engine 架构；公式/参数仍待确认 | draft |
| [config-and-symbol-rules.md](config-and-symbol-rules.md) | Symbol/Risk/Fee 配置、12 币对规则、配置版本 | draft |
| [glossary.md](glossary.md) | 交易/永续业务术语表（历史+新增） | draft |
| [trading-state-machines.md](trading-state-machines.md) | 订单/成交/仓位/资金/提币等状态机规范 | draft |

所有领域规则以「状态机 + 事件 + 不变量 + 验收」描述，不写代码细节。
未确认、冲突和缺失项统一登记在
[`../09-open-questions/README.md`](../09-open-questions/README.md) 与
[`../09-open-questions/v2-open-items.md`](../09-open-questions/v2-open-items.md)。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- V1 已冻结需求基线（2027-01-01）：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §7、§8、§8A P0-4。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1、§3、§5、§6、§14–§18、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§4、§9–§14、§19、§22–§24、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1–P0-9、P1、§二。
