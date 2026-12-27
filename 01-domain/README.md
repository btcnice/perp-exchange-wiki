---
status: draft
owner: TBD
updated: 2026-12-27
---

# 01 · 领域文档

| 文档 | 说明 | 状态 |
|---|---|---|
| [orders-and-matching.md](orders-and-matching.md) | 订单模型、状态机、撤单、撮合确定性与事件 | draft |
| [order-validation.md](order-validation.md) | 下单校验顺序、tick/step、最小名义价值、200 笔限制、保证金/手续费预留 | draft |
| [accounts-and-settlement.md](accounts-and-settlement.md) | 钱包/合约账户、全仓池、Position、userId 分片、Trade Fan-out、用户级结算事务 | draft |
| [ledger.md](ledger.md) | 不可变流水、Reservation、结算幂等、复式记账/舍入缺口 | draft |
| [margin-and-liquidation.md](margin-and-liquidation.md) | 保证金公式、Risk Tier、强平状态机、保险基金、ADL | draft |
| [risk.md](risk.md) | Risk Monitor、风险输入、快照、实时增量 + 全量校验 | draft |
| [funding.md](funding.md) | 资金费率缺口与待设计项（源文档未设计） | draft |
| [config-and-symbol-rules.md](config-and-symbol-rules.md) | Symbol/Risk/Fee 配置、12 币对规则、配置版本 | draft |

所有领域规则以「状态机 + 事件 + 不变量 + 验收」描述，不写代码细节。
未确认、冲突和缺失项统一登记在
[`../09-open-questions/README.md`](../09-open-questions/README.md)。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§4、§9–§14、§19、§22–§24、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1–P0-9、P1、§二。
