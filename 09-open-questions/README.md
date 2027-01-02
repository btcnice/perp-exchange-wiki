---
status: draft
owner: lead
updated: 2027-01-01
---

# 09 · 待决策问题（Open Questions）

> 本页汇总目标、领域、架构、契约和评审中尚未拍板/互相冲突的问题。
> 拍板后：把结论写进对应领域/架构文档或新增 ADR，并把本文状态改为 resolved。
> **本页不替团队裁决。**
>
> **V2 更新（2026-12-31）**：用户已决定 V2 为下一阶段开发基线（Q33），见
> [ADR-0020](../03-decisions/ADR-0020-v2-architecture-freeze.md)；V2 已明确确认的
> Multi-Raft/Projection Checkpoint/Position B 已固化 ADR-0011/0012/0013。V2 §29 的 30 项
> 待确认事项见 [v2-open-items.md](v2-open-items.md)，其中未确认项仍 open。
>
> **开发规范更新（2026-12-31）**：开发规范与约束汇总的 29 项待拍板项见
> [standards-open-items.md](standards-open-items.md)（S1–S29）；原文历史冲突/过时项已标 draft。
>
> **V1 需求基线更新（2027-01-02）**：V1 的 Open Items（含冻结索引）见
> [v1-open-items.md](v1-open-items.md)；V1 需求基线总览见
> [01-domain/v1/README.md](../01-domain/v1/README.md)。V1 为唯一持续维护需求基线。
> Risk Recovery Saga 的 81 项冻结需求见 `01-domain/v1/` 的消息协议/Saga Step/Attempt/Retry Policy 页面。

## 详细清单

| 文档 | 内容 | 状态 |
|---|---|---|
| [v2-open-items.md](v2-open-items.md) | V2 §29 未决项（Q33 已 resolved） | draft |
| [v1-open-items.md](v1-open-items.md) | V1 需求基线 Open Items（OPEN/PARTIALLY_FROZEN + 冻结索引） | draft |
| [standards-open-items.md](standards-open-items.md) | 开发规范与约束 §10 的 29 项（S1–S29） | draft |
| [conflicts.md](conflicts.md) | 源文档冲突/未定义项（Q8–Q12、Q30–Q32） | draft |
| [review-p0.md](review-p0.md) | 评审 P0-1 至 P0-10 问题与建议 | draft |
| [review-p1.md](review-p1.md) | 评审 P1 问题与补充清单 | draft |
| [source-open-items.md](source-open-items.md) | 架构基线 §19.4 与「必须开发前确认」逐条 | draft |
| [financial-gaps.md](financial-gaps.md) | 金融/会计视角缺口 | draft |
| [product-gaps.md](product-gaps.md) | 产品功能缺口清单 | draft |

## 问题总表

| # | 问题 | 影响 | 状态 | 详情 |
|---|---|---|---|---|
| Q1 | 目标市场、用户、合规边界 | 产品范围 | 部分：USDT 本位永续已确认；用户/合规 TBD | [product-scope.md](../00-charter/product-scope.md) |
| Q2 | 逐仓/全仓是否都做 | 保证金/强平设计 | resolved：Cross + Isolated 继续支持（ADR-0013） | [ADR-0013](../03-decisions/ADR-0013-v2-retained-trading-model.md) |
| Q3 | 强平/保险基金/ADL 规则 | 风控与账本 | 部分：V2 延续模式 A/梯度 A/ADL A；参数与账务待定 | [v2-open-items.md](v2-open-items.md) |
| Q4 | 资金费率周期与公式 | 结算 | 部分：V2 有 Funding Engine 架构；公式/参数待定 | [funding.md](../01-domain/funding.md) |
| Q5 | 订单类型、STP、改单 | 撮合 | 部分：V1/V2 支持 LIMIT/MARKET 与 TIF；STP/改单待定 | [product-gaps.md](product-gaps.md) |
| Q6 | 技术栈与部署形态 | 架构/迁移 | 部分：Ledger/TDengine/NATS 方向已定；NATS 不启用 JetStream（ADR-0019）；JDK/框架/部署/容量待定 | [v2-open-items.md](v2-open-items.md) |
| Q7 | SLO 具体数字（延迟/可用性/RTO/RPO） | 容量与验收 | open | [capacity-and-slo.md](../00-charter/capacity-and-slo.md) |
| Q8 | 下单/撤单是否合并同一命令流 | 同币对顺序 | resolved 方向：统一 `ledger.user-command`（ADR-0014）；多 OMS 入口排序协议 open | [conflicts.md](conflicts.md) |
| Q9 | Kafka Partition 数与币对规模 | 顺序/容量 | resolved：256 币对、256 Partition、一币对一分区（ADR-0014） | [conflicts.md](conflicts.md) |
| Q10 | Matching Consumer 与 Raft Leader 关系 | 正确性/重复 | resolved 方向：Matching Gateway（ADR-0015）；ACK/Offset/fencing open | [conflicts.md](conflicts.md) |
| Q11 | 撮合事件 Outbox 与 Raft 原子恢复 | 不丢不重 | resolved 原则：Raft committed log 权威、eventId 确定性、Outbox/至少一次（ADR-0016）；路线 A/B open | [conflicts.md](conflicts.md) |
| Q12 | 用户跨币对结算全局排序 | 全仓资金正确性 | resolved 原则：`userSequence` 只由 Ledger Apply 生成（ADR-0017）；跨 Topic 业务屏障 open | [conflicts.md](conflicts.md) |
| Q13 | 复式记账与平台会计 | 全局资金守恒 | 部分：V2 Ledger Entry/debit-credit；科目表/试算平衡待定 | [review-p0.md](review-p0.md) |
| Q14 | 舍入规则与残差账户 | 资金精度 | open（P0-8） | [review-p0.md](review-p0.md) |
| Q15 | 强平/ADL/保险基金跨分片与会计 | 清算正确性 | 部分：V2 有 Ledger/独立保险基金；参数/账务待定 | [review-p0.md](review-p0.md) |
| Q16 | 容量/NFR/SLO/多 AZ/DR 证明 | 上线验收 | open（P0-10） | [review-p0.md](review-p0.md) |
| Q17 | 持仓唯一键与 `margin_mode` | 仓位模型 | resolved：V2 Position B，positionId（ADR-0012） | [ADR-0012](../03-decisions/ADR-0012-position-model-b.md) |
| Q18 | `cross_margin_account` 冗余字段 | 资金权威 | V2 设计已取代；待确认（MySQL 投影字段仍需设计） | [v2-open-items.md](v2-open-items.md) |
| Q19 | 幂等/去重状态与 Outbox 清理 | 内存/DB 容量 | open | [review-p1.md](review-p1.md) |
| Q20 | 200 笔挂单计数唯一写者 | 计数正确性 | open：V2 未重新确认该限制/计数 | [v2-open-items.md](v2-open-items.md) |
| Q21 | 用户库多写者与统一事件顺序 | 并发正确性 | V2 设计已解决：Ledger 唯一写状态，MySQL Projector 只写投影；待确认 | [v2-open-items.md](v2-open-items.md) |
| Q22 | 事件 ID 确定性 | 主备一致性 | 部分：Matching eventId 规则已确定（ADR-0016）；Ledger/其他事件仍待 | [review-p1.md](review-p1.md) |
| Q23 | 权益/保证金口径 | 保证金/强平 | 部分：V2 公式/Account 模型；口径细节待定 | [financial-gaps.md](financial-gaps.md) |
| Q24 | Hedge 对冲抵扣/组合保证金 | 风险计算 | open | [financial-gaps.md](financial-gaps.md) |
| Q25 | USDT 稳定币风险 | 极端行情 | open | [financial-gaps.md](financial-gaps.md) |
| Q26 | 合约生命周期/下架结算 | 产品/风控 | open | [financial-gaps.md](financial-gaps.md) |
| Q27 | 财务审计/凭证/审计追踪 | 会计/合规 | 部分：V2 MySQL 历史/审计；正式财务/审计口径待定 | [financial-gaps.md](financial-gaps.md) |
| Q28 | 源文档未决参数与开发前确认项 | 开发前置 | open | [source-open-items.md](source-open-items.md) |
| Q29 | 产品功能缺口（条件单、STP、账户 API 等） | 产品范围 | open | [product-gaps.md](product-gaps.md) |
| Q30 | `contract-trade` key 与 Trade/OrderLifecycle 顺序 | 结算顺序 | 建议：统一 `matching.execution-event`（ADR-0018 draft）；最终 Topic 决议待定 | [conflicts.md](conflicts.md) |
| Q31 | V2 `order.intent`/`order.cancel-intent` 与 Q8 合并决定冲突 | 同币对顺序 | resolved 方向：统一 `ledger.user-command`（ADR-0014） | [conflicts.md](conflicts.md) |
| Q32 | V2 Ledger→Matching 的 OrderReady/CancelReady 跨 Topic 顺序 | 同币对顺序 | resolved 方向：统一 `ledger.matching-command`（ADR-0015）；多 Ledger Group 汇聚顺序 open | [conflicts.md](conflicts.md) |
| Q33 | V2 架构是否冻结为开发基线 | 全局 | resolved：V2 冻结为下一阶段开发基线（ADR-0020） | [ADR-0020](../03-decisions/ADR-0020-v2-architecture-freeze.md) |

## 已确认/仍有效的高层决策

- ADR-0005：风控模式 A、梯度减仓 A、ADL A（V2 延续）；
- ADR-0007：动态新增币对/Group 生命周期（V2 §26.3 扩展）；
- ADR-0009：用户串行、用户间并行（V2 一致）；
- ADR-0011：Ledger Multi-Raft 路线 A + MySQL Projection Checkpoint 进状态机/Snapshot；
- ADR-0012：Position 多独立仓位模型 B；
- ADR-0013：V2 保留的 USDT 本位线性永续、Hedge、Cross + Isolated；
- ADR-0014：Q8/Q9/Q31 用户命令流、256 币对/256 分区一币对一分区；
- ADR-0015：Q10/Q32 Matching Gateway 与 `ledger.matching-command`；
- ADR-0016：Q11 Matching Raft Log/Outbox 事件 ID 与至少一次原则；
- ADR-0017：Q12 `userSequence` 只由 Ledger Apply 生成。
- ADR-0018（draft）：Q30 建议统一 `matching.execution-event`。

## 已废弃（V2 取代）

- ADR-0002：V1.1 交易模型/账户边界（MySQL 权威部分被取代）；
- ADR-0003：V1.1 OMS 本地冻结/Outbox 设计；
- ADR-0004：V1.1 独立 Settlement Service 直写 MySQL；
- ADR-0006：V1.1 Flink Kline/Redis/Push 具体组合；
- ADR-0008：Q8/Q9 2026-12-27 决议，由 ADR-0014 取代（256 币对/一币对一分区）。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §9、§10、§11。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §29、§30。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §19.4、§21、§30、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §一、§二、§三、§五、§六。
- 现有 Wiki：`09-open-questions/README.md` 历史 Q1–Q7。
