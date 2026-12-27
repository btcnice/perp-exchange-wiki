---
status: draft
owner: TBD
updated: 2026-12-27
---

# 本次整理的源文档登记

> 本页记录本次 Wiki 整理使用的两份源文档，便于追溯。正文未复制进仓库；
> 各拆分文档以文件名 + 章节号引用。源文档中的「已确认/建议/示例/未决」标注在拆分文档中保留。

## 1. 架构基线 V1.1

| 项 | 内容 |
|---|---|
| 文件名 | `contract_trading_system_architecture_v1_1_100m_users_500_symbols.md` |
| 版本/日期 | V1.1 全链路架构设计与实施基线，整理日期 2026-12-26 |
| sha256 | `2e5a8f9412849605e0503ee3690438a61d50782e29b8525811407e18057740c7` |
| 范围 | OMS、Kafka、JRaft Multi-Raft 撮合、按 userId 分片结算、风险监控、逐仓/全仓爆仓、保险基金、ADL、指数/标记/成交行情、Flink K 线、Redis、REST、WebSocket 推送 |
| 性质 | 可继续拆解开发的架构基线；已确认决策、建议方案、示例参数、待验证事项分别标注 |

## 2. 评审意见 V1

| 项 | 内容 |
|---|---|
| 文件名 | `contract_architecture_review_v1.md` |
| 版本/日期 | V1 评审意见 |
| sha256 | `c0a22fd834d079d2b5188f23fac270648c7c1b8d4688dd4ed4bc98980ae5b2d8` |
| 视角 | 产品经理 / 技术架构 / 金融专家 |
| 结论 | 作为工程基线很扎实，但还不能据此判断能扛住 1 亿用户、500 币对的高并发高可用；需先补 P0 |
| 建议 | 阶段 0/1/2 修正路线，见 [review-remediation.md](../07-roadmap/review-remediation.md) |

## 3. 拆分映射

| 源文档内容 | 拆分到 |
|---|---|
| 目标、范围、已确认业务选择、规模/SLO | [00-charter/product-scope.md](../00-charter/product-scope.md)、[capacity-and-slo.md](../00-charter/capacity-and-slo.md) |
| 订单/撮合/校验/配置 | [01-domain/orders-and-matching.md](../01-domain/orders-and-matching.md)、[order-validation.md](../01-domain/order-validation.md)、[config-and-symbol-rules.md](../01-domain/config-and-symbol-rules.md) |
| 账户/结算/账本/风险/强平/ADL/资金费率 | [01-domain/accounts-and-settlement.md](../01-domain/accounts-and-settlement.md)、[ledger.md](../01-domain/ledger.md)、[margin-and-liquidation.md](../01-domain/margin-and-liquidation.md)、[risk.md](../01-domain/risk.md)、[funding.md](../01-domain/funding.md) |
| 架构/数据流/HA/技术选型 | [02-architecture/README.md](../02-architecture/README.md) 下各页 |
| 已确认架构决策 | ADR-0002 至 ADR-0007 |
| 接口/事件/错误码 | [04-contracts/README.md](../04-contracts/README.md) 下各页 |
| 测试/监控/精度规范 | [05-standards/README.md](../05-standards/README.md) 下各页 |
| 故障恢复/对账/演练 | [06-runbooks/README.md](../06-runbooks/README.md) 下各页 |
| 实施顺序/修正路线 | [07-roadmap/README.md](../07-roadmap/README.md) 下各页 |
| 未决/冲突/缺口 | [09-open-questions/README.md](../09-open-questions/README.md) 下各页 |

## 4. 说明

- 源文档明确标注「已确认」的决策固化在 ADR-0002 至 ADR-0007；示例费率、示例风险档位、
  初始拓扑讨论等未被当作正式参数；
- 两份源文档直接冲突/未定义的点登记在
  [09-open-questions/conflicts.md](../09-open-questions/conflicts.md)；其中 Q8/Q9 已由用户
  2026-12-27 决议固化到 ADR-0008，Q12 固化到 ADR-0009，其余未决项未擅自裁决；
- 若需复核原文，请以文件名与 sha256 为准。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`。
- 评审意见 V1：`contract_architecture_review_v1.md`。
