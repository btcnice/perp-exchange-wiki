---
status: draft
owner: lead
updated: 2026-12-31
---

# 03 · 架构决策记录（ADR）

> 2026-12-31 同步 V2.0 架构重构稿。V2 中明确确认的 Ledger Multi-Raft、MySQL Projection
> Checkpoint、Position B 与保留的交易模型分别固化到 ADR-0011/0012/0013。
> **2026-12-31 追加**：Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 决议已同步，目标规模调整为 256 个币对，
> 固化到 ADR-0014 至 ADR-0018（ADR-0018 为 Q30 建议，保持 draft）。V1.1 及 V2 中被取代的
> ADR 已标记 deprecated。
> **2026-12-31 冻结**：用户决定 V2 为下一阶段开发基线（Q33），见 ADR-0020；V2 总体 ADR-0010
> 随之 approved。V2 §29 未决项仍 open。
> **2026-12-31 规范同步**：开发规范与约束汇总中的「NATS 不启用 JetStream」已由 ADR-0019
> 固化；其余规范/安全建议均先为 draft。

| ID | 标题 | 状态 | 来源 |
|---|---|---|---|
| [ADR-0001](ADR-0001-wiki-as-source-of-truth.md) | Wiki 作为唯一开发依据，长期记忆仅作检索 | approved | 现有 Wiki 约定 |
| [ADR-0002](ADR-0002-trading-model-and-account-boundary.md) | 交易品种、持仓模式与账户边界 | deprecated | V1.1；V2 由 ADR-0013/0010 取代 |
| [ADR-0003](ADR-0003-order-matching-consistency.md) | 订单/撮合一致性：Transactional Outbox、symbol 路由与每币对 JRaft | deprecated | V1.1；V2 由 ADR-0010 取代 |
| [ADR-0004](ADR-0004-userid-sharded-settlement.md) | userId 分片结算与用户内串行 | deprecated | V1.1；V2 结算收敛到 Ledger |
| [ADR-0005](ADR-0005-risk-liquidation-adl-strategy.md) | 风控模式 A、梯度减仓 A 与 ADL A | approved | V1.1；V2 §16/§17 延续 |
| [ADR-0006](ADR-0006-market-data-kline-push.md) | 行情与 K 线：Java Price Engine + Flink Kline + Redis + Push | deprecated | V1.1；V2 由 ADR-0010 取代 |
| [ADR-0007](ADR-0007-dynamic-symbol-listing.md) | 动态新增币对与 Group 生命周期 | approved | V1.1；V2 §26.3 扩展 |
| [ADR-0008](ADR-0008-command-stream-and-order-partitions.md) | 下单/撤单合并命令流与订单入口 256 分区 | deprecated | 2026-12-27 决议；2026-12-31 由 ADR-0014 取代 |
| [ADR-0009](ADR-0009-user-settlement-order.md) | 用户结算顺序：按用户串行、用户间并行 | approved | 用户决议 Q12（2026-12-27）；V2 一致 |
| [ADR-0010](ADR-0010-v2-ledger-authority.md) | V2 权威与数据平面：Ledger 实时权威、MySQL 历史投影、TDengine 行情时序、NATS 实时分发 | approved | V2 §1–§5、§6、§9–§13、§19–§23、§25、§30；ADR-0020 冻结 |
| [ADR-0011](ADR-0011-ledger-multiraft-and-projection-checkpoint.md) | Ledger Multi-Raft Groups 与 MySQL Projection Checkpoint | approved | V2 §6.2、§6.3、§29.1（明确确认） |
| [ADR-0012](ADR-0012-position-model-b.md) | Position 多独立仓位模型（V2 已确认 B） | approved | V2 §14.3、§29.1 第 3 条 |
| [ADR-0013](ADR-0013-v2-retained-trading-model.md) | V2 保留的交易模型（USDT 本位线性永续、Hedge、Cross + Isolated） | approved | V2 §1.1、§29.5 第 22 条 |
| [ADR-0014](ADR-0014-user-command-stream-and-256-symbol-one-to-one.md) | Q8/Q9/Q31 用户命令流、256 币对与 256 分区一一映射 | approved | 2026-12-31 决策记录 Q8/Q9/Q31 |
| [ADR-0015](ADR-0015-matching-gateway-and-matching-command.md) | Q10/Q32 Matching Gateway 与 `ledger.matching-command` | approved | 2026-12-31 决策记录 Q10/Q32（ACK/fencing 待冻结） |
| [ADR-0016](ADR-0016-matching-event-outbox-and-id.md) | Q11 Matching Raft Log 与 Trade Outbox 原子性 | approved | 2026-12-31 决策记录 Q11（路线 A/B 待冻结） |
| [ADR-0017](ADR-0017-user-sequence.md) | Q12 `userSequence` 由 Ledger Apply 生成 | approved | 2026-12-31 决策记录 Q12（跨 Topic 屏障待定义） |
| [ADR-0018](ADR-0018-matching-execution-event.md) | Q30 建议：Trade 与 OrderLifecycle 合并为 `matching.execution-event` | draft | 2026-12-31 决策记录 Q30（建议方案，待最终 Topic 决议） |
| [ADR-0019](ADR-0019-nats-no-jetstream.md) | NATS 不启用 JetStream 持久化 | approved | 开发规范与约束汇总 §1.7/§10 第 28 条（已决定） |
| [ADR-0020](ADR-0020-v2-architecture-freeze.md) | V2 架构冻结为下一阶段开发基线（Q33） | approved | 用户决定 2026-12-31；V2 §1–§30；ADR-0010 至 ADR-0019 |

> V2 已由 ADR-0020 冻结为下一阶段开发基线；ADR-0010 为 approved。V2 §29 的未决项仍见
> [`../09-open-questions/v2-open-items.md`](../09-open-questions/v2-open-items.md)。

模板：[`../templates/adr.md`](../templates/adr.md)

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §19.1、§22.1、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§一。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1–§6、§14、§19–§23、§25、§29–§30。
- 2026-12-31 决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §1.7、§10 第 28 条、§11。
