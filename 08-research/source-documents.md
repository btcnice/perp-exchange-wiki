---
status: draft
owner: TBD
updated: 2027-01-01
---

# 本次整理的源文档登记

> 本页记录本 Wiki 使用的八份源文档，便于追溯。正文未复制进仓库；
> 各拆分文档以文件名 + 章节号引用。源文档中的「已确认/建议/示例/未决」标注在拆分文档中保留。

## 1. 架构基线 V1.1

| 项 | 内容 |
|---|---|
| 文件名 | `contract_trading_system_architecture_v1_1_100m_users_500_symbols.md` |
| 版本/日期 | V1.1 全链路架构设计与实施基线，整理日期 2026-12-26 |
| sha256 | `2e5a8f9412849605e0503ee3690438a61d50782e29b8525811407e18057740c7` |
| 范围 | OMS、Kafka、JRaft Multi-Raft 撮合、按 userId 分片结算、风险监控、逐仓/全仓爆仓、保险基金、ADL、指数/标记/成交行情、Flink K 线、Redis、REST、WebSocket 推送 |
| 性质 | V1.1 架构基线；已被 V2.0 重构稿取代，保留历史与映射 |

## 2. 评审意见 V1

| 项 | 内容 |
|---|---|
| 文件名 | `contract_architecture_review_v1.md` |
| 版本/日期 | V1 评审意见 |
| sha256 | `c0a22fd834d079d2b5188f23fac270648c7c1b8d4688dd4ed4bc98980ae5b2d8` |
| 视角 | 产品经理 / 技术架构 / 金融专家 |
| 结论 | 作为工程基线很扎实，但还不能据此判断能扛住 1 亿用户、500 币对的高并发高可用；需先补 P0 |
| 建议 | 阶段 0/1/2 修正路线，见 [review-remediation.md](../07-roadmap/review-remediation.md) |

## 3. V2 架构重构稿（Ledger + MySQL History + TDengine + NATS）

| 项 | 内容 |
|---|---|
| 文件名 | `contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md` |
| 版本/日期 | V2.0 架构重构稿，2026-12-31 同步；已由 ADR-0020 冻结为下一阶段开发基线 |
| sha256 | `9d2fa147d58691e1831b9545c77d1cf770616f30c391d4102e6f5591e3bcf104` |
| 核心变化 | Ledger 实时状态机成为唯一交易状态权威；MySQL 定位为历史记录/查询投影；TDengine 承担行情时序与 K 线；NATS 承担实时行情/私有事件分发；Kafka 继续作为可重放业务事件总线 |
| 已明确确认 | Ledger Multi-Raft 路线 A（固定数量 JRaft Groups 承载多个 virtual user shard）；MySQL Projection Checkpoint 必须进入 Ledger 状态机并纳入 Snapshot；Position 模型 B（多独立仓位、positionId）；继续支持 Hedge Mode + Cross/Isolated |
| 仍 open | Group 数量、持久化 fsync/group commit、MySQL 强一致要求、Kline 聚合实现、深度快照、清算参数、容量 SLO 等仍需确认；NATS 不启用 JetStream 已由 ADR-0019 决定；V2 冻结见 ADR-0020 |

## 4. 2026-12-31 架构决策记录（Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32）

| 项 | 内容 |
|---|---|
| 文件名 | `contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md` |
| 版本/日期 | 2026-12-31，状态：核心方向已确定；部分可靠性协议仍需实现前冻结 |
| sha256 | `04793d908608c22b0cb906f53853483cb439179a5e5096783b546d98eea8822d` |
| 关键变更 | 目标改为 256 币对；256 个 Partition，一币对一分区；OMS→Ledger 统一 `ledger.user-command`；Ledger→Matching 统一 `ledger.matching-command`；Matching Gateway；Matching eventId/Outbox 原则；`userSequence` 由 Ledger Apply 生成；Q30 建议 `matching.execution-event` |
| 拆分到 | ADR-0014 至 ADR-0018；Kafka/事件/接口/架构文档；09-open-questions |

## 5. 开发规范与约束汇总

| 项 | 内容 |
|---|---|
| 文件名 | `开发规范与约束-汇总.md` |
| 版本/日期 | 2026-12-31，供 Agent 拆分迁移到 Wiki；原文为历史规范，部分已过时或冲突 |
| sha256 | `2feb271d967dd486856f0d13ed21737ecae8c62847149200bfbdb394d415317f` |
| 来源构成 | 8 份历史资料（2018 年 Coinmex/kubiex 体系）的 Markdown/PDF 摘要 + 2 份 2026-12-31 建议稿（交易所安全架构、工程规范升级） |
| 处理 | 所有内容先为 draft；旧技术栈/示例凭据/过时安全配置不继承；NATS 不启用 JetStream 已单独固化 ADR-0019；256 币对/256 分区在汇总编写时未确认，但已由 ADR-0014 决定 |
| 拆分到 | `05-standards/` 下 java-standards、branching、security、exchange-security、bug-process、financial-computing、event-messaging、idempotency-and-retry、data-consistency、concurrency、rest-api-security、testing、ci-cd-security、observability；`04-contracts/rest-api`、`api-and-error-codes`、`boss-admin-pagination`；`01-domain/glossary`、`trading-state-machines`；`02-architecture/security-control-plane`；`06-runbooks/security-incident`；`09-open-questions/standards-open-items` |

## 6. V1 已冻结需求基线（2027-01-01）

| 项 | 内容 |
|---|---|
| 文件名 | `V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md` |
| 版本/日期 | 2027-01-01；V1 USDT 线性永续合约交易系统已冻结需求汇总（持续版本化） |
| sha256 | `76dff5d54915c7e0a54d9a01a79398005e8352c9f004cbb85aa136da13b39d8f` |
| 状态 | V1 范围/架构/Matching/Ledger/Risk/Market Data/WS/Kline 已冻结；LS Partially Frozen；§11 Open Items 未冻结 |
| 显式需求 ID | 15 个（全部 Liquidation Service，均 Frozen）；其他章节按 Markdown 标题/模块定位 |
| 拆分到 | `01-domain/v1/` 总览、Matching、Ledger、Risk Engine、Liquidation Service、Market Data、Invariants、Requirements Index、Version History；`09-open-questions/v1-open-items.md` |
| 后续基线 | 2027-01-02 V1 需求基线 1.0 为后续冻结基线；历史 V2 方案归档，不混入 V1 |

## 7. V1 需求基线 1.0（2027-01-02）

| 项 | 内容 |
|---|---|
| 文件名 | `V1_Frozen_Requirements_Baseline_2027-01-02.md` |
| 版本/日期 | 1.0 / 2027-01-02；V1 USDT 线性永续合约交易所已冻结需求基线 |
| sha256 | `547d2a424f9ef8e738048ab21f64bc01cc36e2381765929d2c91d9dd145a233d` |
| 状态 | 37 个新增显式 ID 全部 FROZEN；旧 15 个冻结 ID 保留；Open Items 见 `09-open-questions/v1-open-items.md` |
| 拆分到 | `01-domain/v1/liquidation-execution.md`、`bankruptcy-insurance-adl.md`、`risk-recovery-saga.md`、`adl-position-reservation.md`、`adl-symbol-scheduler.md`；Open Items 索引更新 |
| 说明 | V1 为唯一持续维护需求基线；历史 V2 方案归档，不混入 V1 冻结基线；未冻结项未被标为 FROZEN |

## 8. Risk Recovery Saga 需求基线（2027-01-02）

| 项 | 内容 |
|---|---|
| 文件名 | `Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md` |
| 版本/日期 | 2027-01-02；Risk Recovery Saga 消息协议、幂等、错误码治理、Saga Step/Attempt、Retry Policy |
| sha256 | `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34` |
| 状态 | 01–81 共 81 项全部 FROZEN；§4 尚待讨论项保持 Open/Pending |
| 拆分到 | `01-domain/v1/message-protocol.md`、`message-id-outbox-idempotency.md`、`message-error-governance.md`、`saga-step-attempt.md`、`saga-attempt-outbox-retry.md`；Open Items 增加 Saga/消息未决项 |
| 说明 | 错误码治理 40–58 已结束，不重开；不得把待讨论项标为 FROZEN |

## 9. 拆分映射

### 4.1 V1.1 源文档

| 源文档内容 | 拆分到 |
|---|---|
| 目标、范围、已确认业务选择、规模/SLO | [00-charter/product-scope.md](../00-charter/product-scope.md)、[capacity-and-slo.md](../00-charter/capacity-and-slo.md) |
| 订单/撮合/校验/配置 | [01-domain/orders-and-matching.md](../01-domain/orders-and-matching.md)、[order-validation.md](../01-domain/order-validation.md)、[config-and-symbol-rules.md](../01-domain/config-and-symbol-rules.md) |
| 账户/结算/账本/风险/强平/ADL/资金费率 | [01-domain/accounts-and-settlement.md](../01-domain/accounts-and-settlement.md)、[ledger.md](../01-domain/ledger.md)、[margin-and-liquidation.md](../01-domain/margin-and-liquidation.md)、[risk.md](../01-domain/risk.md)、[funding.md](../01-domain/funding.md) |
| 架构/数据流/HA/技术选型 | [02-architecture/README.md](../02-architecture/README.md) 下各页 |
| 已确认架构决策 | ADR-0002 至 ADR-0007（其中 0002/0003/0004/0006 已 deprecated） |
| 接口/事件/错误码 | [04-contracts/README.md](../04-contracts/README.md) 下各页 |
| 测试/监控/精度规范 | [05-standards/README.md](../05-standards/README.md) 下各页 |
| 故障恢复/对账/演练 | [06-runbooks/README.md](../06-runbooks/README.md) 下各页 |
| 实施顺序/修正路线 | [07-roadmap/README.md](../07-roadmap/README.md) 下各页 |
| 未决/冲突/缺口 | [09-open-questions/README.md](../09-open-questions/README.md) 下各页 |

### 4.2 V2 源文档

| V2 内容 | 拆分到 |
|---|---|
| 目标、变化、原则、总体架构 | [00-charter/product-scope.md](../00-charter/product-scope.md)、[02-architecture/system-overview.md](../02-architecture/system-overview.md) |
| Ledger 集群、状态机、命令、读接口、WAL/Snapshot/恢复 | [02-architecture/ledger-cluster.md](../02-architecture/ledger-cluster.md)、[01-domain/ledger.md](../01-domain/ledger.md) |
| OMS OrderIntent、Matching、Trade/Depth/Lifecycle | [01-domain/orders-and-matching.md](../01-domain/orders-and-matching.md)、[02-architecture/matching-cluster.md](../02-architecture/matching-cluster.md) |
| 资金/订单/仓位模型、Position B | [01-domain/accounts-and-settlement.md](../01-domain/accounts-and-settlement.md)、ADR-0012 |
| MySQL 历史/投影、Projector、checkpoint | [02-architecture/data-architecture.md](../02-architecture/data-architecture.md)、ADR-0011 |
| Market Data、TDengine、Kline、NATS、WebSocket | [02-architecture/market-data-and-push.md](../02-architecture/market-data-and-push.md) |
| 风控、爆仓、保险基金、ADL | [01-domain/risk.md](../01-domain/risk.md)、[01-domain/margin-and-liquidation.md](../01-domain/margin-and-liquidation.md) |
| 资金费率 | [01-domain/funding.md](../01-domain/funding.md) |
| Kafka Topic/事件契约 | [02-architecture/kafka-topics.md](../02-architecture/kafka-topics.md)、[04-contracts/event-schema.md](../04-contracts/event-schema.md) |
| 幂等/顺序/一致性/故障处理 | [02-architecture/ledger-cluster.md](../02-architecture/ledger-cluster.md)、[06-runbooks/README.md](../06-runbooks/README.md) |
| 分片/扩容/部署 | [02-architecture/deployment-and-ha.md](../02-architecture/deployment-and-ha.md) |
| 开发实施顺序 | [07-roadmap/v2-implementation.md](../07-roadmap/v2-implementation.md) |
| V2 待确认项 | [09-open-questions/v2-open-items.md](../09-open-questions/v2-open-items.md) |

## 10. 说明

- V1.1 中明确标注「已确认」的决策曾固化在 ADR-0002 至 ADR-0007；V2 重构后，与之冲突的
  ADR-0002/0003/0004/0006 已 deprecated，保留的决策见 ADR-0005/0007/0009。
- V2 已明确确认的 Ledger Multi-Raft 路线、MySQL Projection Checkpoint、Position B 与保留的
  交易模型见 ADR-0011/0012/0013；V2 已由 ADR-0020 冻结为下一阶段开发基线，ADR-0010 为
  approved；V2 §29 未决项仍 open。
- 2026-12-31 决策记录把目标改为 **256 币对**、256 Partition 一币对一分区，并将 Q8/Q9/Q10/
  Q11/Q12/Q31/Q32 的方向/原则固化到 ADR-0014 至 ADR-0017；Q30 仍为建议方案（ADR-0018 draft）；
  ADR-0008 由 ADR-0014 取代并 deprecated。
- V1/V2 直接冲突/未定义的点登记在 [09-open-questions/conflicts.md](../09-open-questions/conflicts.md)
  与 [v2-open-items.md](../09-open-questions/v2-open-items.md)；未擅自裁决。
- 开发规范与约束汇总中：NATS 不启用 JetStream 已由 ADR-0019 固化；其余历史/建议规范均先
  为 draft；256 币对/256 分区在汇总编写时未确认，但已由 ADR-0014 决定。规范待拍板项见
  [standards-open-items.md](../09-open-questions/standards-open-items.md)（S1–S29）。
- 若需复核原文，请以文件名与 sha256 为准。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`。
- 评审意见 V1：`contract_architecture_review_v1.md`。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`。
- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`。
- 开发规范与约束汇总：`开发规范与约束-汇总.md`。
- V1 已冻结需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`。
- V1 需求基线 1.0：`V1_Frozen_Requirements_Baseline_2027-01-02.md`。
- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`。
