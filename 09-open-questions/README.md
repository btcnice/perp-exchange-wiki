---
status: draft
owner: lead
updated: 2026-12-27
---

# 09 · 待决策问题（Open Questions）

> 本页汇总目标、领域、架构、契约和评审中尚未拍板/互相冲突的问题。
> 拍板后：把结论写进对应领域/架构文档或新增 ADR，并把本文状态改为 resolved。
> **本页不替团队裁决。**

## 详细清单

| 文档 | 内容 | 状态 |
|---|---|---|
| [conflicts.md](conflicts.md) | 两份源文档直接冲突/未定义项（Q8–Q12、Q30） | draft |
| [review-p0.md](review-p0.md) | 评审 P0-1 至 P0-10 问题与建议 | draft |
| [review-p1.md](review-p1.md) | 评审 P1 问题与补充清单 | draft |
| [source-open-items.md](source-open-items.md) | 架构基线 §19.4 与「必须开发前确认」逐条 | draft |
| [financial-gaps.md](financial-gaps.md) | 金融/会计视角缺口 | draft |
| [product-gaps.md](product-gaps.md) | 产品功能缺口清单 | draft |

## 问题总表

| # | 问题 | 影响 | 状态 | 详情 |
|---|---|---|---|---|
| Q1 | 目标市场、用户、合规边界 | 产品范围 | 部分有结论：USDT 本位永续已确认；用户/合规 TBD | [product-scope.md](../00-charter/product-scope.md) |
| Q2 | 逐仓/全仓是否都做 | 保证金/强平设计 | resolved：Cross + Isolated 均确认 | [ADR-0002](../03-decisions/ADR-0002-trading-model-and-account-boundary.md) |
| Q3 | 强平/保险基金/ADL 规则 | 风控与账本 | 部分：模式 A 已确认；正式规则待定 | [review-p0.md](review-p0.md) |
| Q4 | 资金费率周期与公式 | 结算 | open（源文档未设计，P0-6） | [funding.md](../01-domain/funding.md) |
| Q5 | 订单类型、STP、改单 | 撮合 | 部分：LIMIT/MARKET 与 GTC/IOC/FOK/PostOnly 已确认；STP/改单待定 | [product-gaps.md](product-gaps.md) |
| Q6 | 技术栈与部署形态 | 架构/迁移 | 部分：Kafka/MySQL/JRaft/Redis/Flink/WS Push 已确认；部署/容量待定 | [review-p0.md](review-p0.md) |
| Q7 | SLO 具体数字（延迟/可用性/RTO/RPO） | 容量与验收 | open | [capacity-and-slo.md](../00-charter/capacity-and-slo.md) |
| Q8 | 下单/撤单是否合并同一命令流 | 同币对顺序 | resolved：合并同一命令流（ADR-0008，2026-12-27） | [conflicts.md](conflicts.md) |
| Q9 | Kafka Partition 数与 500 币对 | 顺序/容量 | resolved：订单入口 256 分区（ADR-0008，2026-12-27）；256<500，多 symbol 共用分区 | [conflicts.md](conflicts.md) |
| Q10 | Matching Consumer 与 Raft Leader 关系 | 正确性/重复 | open；256 分区下多 symbol 共用分区，需继续拍板 | [conflicts.md](conflicts.md) |
| Q11 | 撮合事件 Outbox 与 Raft 原子恢复 | 不丢不重 | open | [conflicts.md](conflicts.md) |
| Q12 | 用户跨币对结算全局排序 | 全仓资金正确性 | resolved：用户串行、用户间并行，不额外引入全局排序（ADR-0009，2026-12-27） | [conflicts.md](conflicts.md) |
| Q13 | 复式记账与平台会计 | 全局资金守恒 | open（P0-7） | [review-p0.md](review-p0.md) |
| Q14 | 舍入规则与残差账户 | 资金精度 | open（P0-8） | [review-p0.md](review-p0.md) |
| Q15 | 强平/ADL/保险基金跨分片与会计 | 清算正确性 | open（P0-9） | [review-p0.md](review-p0.md) |
| Q16 | 容量/NFR/SLO/多 AZ/DR 证明 | 上线验收 | open（P0-10） | [review-p0.md](review-p0.md) |
| Q17 | 持仓唯一键与 `margin_mode` | 仓位模型 | open | [review-p1.md](review-p1.md) |
| Q18 | `cross_margin_account` 冗余字段 | 资金权威 | open | [review-p1.md](review-p1.md) |
| Q19 | 幂等/去重状态与 Outbox 清理 | 内存/DB 容量 | open | [review-p1.md](review-p1.md) |
| Q20 | 200 笔挂单计数唯一写者 | 计数正确性 | open | [review-p1.md](review-p1.md) |
| Q21 | 用户库多写者与统一事件顺序 | 并发正确性 | open | [review-p1.md](review-p1.md) |
| Q22 | 事件 ID 确定性 | 主备一致性 | open | [review-p1.md](review-p1.md) |
| Q23 | 权益/保证金口径 | 保证金/强平 | open | [financial-gaps.md](financial-gaps.md) |
| Q24 | Hedge 对冲抵扣/组合保证金 | 风险计算 | open | [financial-gaps.md](financial-gaps.md) |
| Q25 | USDT 稳定币风险 | 极端行情 | open | [financial-gaps.md](financial-gaps.md) |
| Q26 | 合约生命周期/下架结算 | 产品/风控 | open | [financial-gaps.md](financial-gaps.md) |
| Q27 | 财务审计/凭证/审计追踪 | 会计/合规 | open | [financial-gaps.md](financial-gaps.md) |
| Q28 | 源文档未决参数与开发前确认项 | 开发前置 | open | [source-open-items.md](source-open-items.md) |
| Q29 | 产品功能缺口（条件单、STP、账户 API 等） | 产品范围 | open | [product-gaps.md](product-gaps.md) |
| Q30 | `contract-trade` key 与 Trade Fan-out 顺序 | 结算顺序 | open | [conflicts.md](conflicts.md) |

## 已确认、不再列为 open 的高层决策

以下由架构基线明确标注「已确认」，已固化为 ADR；其未决实现细节仍在上面清单中：

- ADR-0002：USDT 本位线性永续、Hedge Mode、Cross + Isolated、钱包/合约账户分离、MySQL 资金权威；
- ADR-0003：Transactional Outbox、symbol 路由、每币对 JRaft Group、Apply 后提交 Offset；
- ADR-0004：userId 分片结算、用户内串行、买卖双方独立本地事务；
- ADR-0005：风控模式 A、梯度减仓 A、ADL A；
- ADR-0006：Java Price Engine、Flink Kline、Redis 缓存、独立 Push Service；
- ADR-0007：动态新增币对/Group 生命周期（配置版本化仍为 draft，未列入已确认清单）；
- ADR-0008：2026-12-27 用户决议 Q8/Q9——下单/撤单合并命令流、订单入口 256 分区；
- ADR-0009：2026-12-27 用户决议 Q12——用户串行、用户间并行，不额外引入全局排序。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §19.4、§21、§30、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §一、§二、§三、§五、§六。
- 现有 Wiki：`09-open-questions/README.md` 历史 Q1–Q7。
