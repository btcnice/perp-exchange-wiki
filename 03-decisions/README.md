---
status: approved
owner: lead
updated: 2026-12-27
---

# 03 · 架构决策记录（ADR）

| ID | 标题 | 状态 | 来源 |
|---|---|---|---|
| [ADR-0001](ADR-0001-wiki-as-source-of-truth.md) | Wiki 作为唯一开发依据，长期记忆仅作检索 | approved | 现有 Wiki 约定 |
| [ADR-0002](ADR-0002-trading-model-and-account-boundary.md) | 交易品种、持仓模式与账户边界 | approved | 架构基线 §19.1、最终已确认第 1–2、7 条 |
| [ADR-0003](ADR-0003-order-matching-consistency.md) | 订单/撮合一致性：Transactional Outbox、symbol 路由与每币对 JRaft | approved | 架构基线 §4.2–§4.3、§5.3、§6–§7、最终已确认第 3–5 条 |
| [ADR-0004](ADR-0004-userid-sharded-settlement.md) | userId 分片结算与用户内串行 | approved | 架构基线 §9、最终已确认第 6–7 条 |
| [ADR-0005](ADR-0005-risk-liquidation-adl-strategy.md) | 风控模式 A、梯度减仓 A 与 ADL A | approved | 架构基线 §22.1、最终已确认第 8–10 条 |
| [ADR-0006](ADR-0006-market-data-kline-push.md) | 行情与 K 线：Java Price Engine + Flink Kline + Redis + Push | approved | 架构基线 §25–§28、最终已确认第 11–13 条 |
| [ADR-0007](ADR-0007-dynamic-symbol-listing.md) | 动态新增币对与 Group 生命周期 | approved | 架构基线 §16、§19.1 |

> ADR-0002 至 ADR-0007 只固化源文档明确标注「已确认」的部分；源文档中的示例参数、建议方案、
> 未决项以及评审发现的 P0/P1 缺口不在批准范围内，见
> [`../09-open-questions/README.md`](../09-open-questions/README.md)。

模板：[`../templates/adr.md`](../templates/adr.md)

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §19.1、§22.1、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§一。
