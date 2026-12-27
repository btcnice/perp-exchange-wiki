---
status: draft
owner: TBD
updated: 2026-12-27
---

# 源文档冲突与未定义项

> 本页只列出两份源文档之间**互相冲突或一方缺失、另一方要求补齐**的点，不做裁决。
> 每个条目在开发前必须拍板；拍板后应写入对应领域/架构文档，必要时新增 ADR。
> 2026-12-27 用户已对 Q8/Q9/Q12 作出决议，见 ADR-0008/ADR-0009；其余仍为 open。

## 冲突/缺口总表

| # | 问题 | 架构基线 V1.1 | 评审意见 V1 | 当前状态 |
|---|---|---|---|---|
| Q8 | 下单与撤单是否合并同一有序命令流 | §5.2 拆为 `contract-order` 与 `contract-order-cancel`，仅注明「需协调顺序」 | P0-1：跨 Topic 无顺序，建议合并为 `contract-order-command`，用 `commandType` 区分 | resolved：合并为同一命令流（[ADR-0008](../03-decisions/ADR-0008-command-stream-and-order-partitions.md)） |
| Q9 | Kafka 订单入口 Partition 数与 500 币对 | §5.3 建议预留 128 个 Partition；§21 目标 500 币对 | P0-3：128 与 500 对不上，建议至少 512/1024 或每 symbol 独立路由 | resolved：256 个 Partition（[ADR-0008](../03-decisions/ADR-0008-command-stream-and-order-partitions.md)）；256<500，多 symbol 共用分区，Q10 仍需处理 |
| Q10 | Matching Consumer 与 Raft Leader 的关系 | §5.4 定义 `matching-order-cg`；§6.6 只有 Leader 确认；未说明消费组归属 | P0-2：Leader-only 消费 vs 统一 Matching Gateway，推荐 A，并补 offset/fencing | open；256 分区下多个 symbol 共用分区，需继续拍板 |
| Q11 | 撮合事件 Outbox 与 Raft 状态的原子绑定 | §13.2 要求不能只放 Leader 内存，要求可恢复；未给具体方案 | P0-4：要求事件作为确定性输出/可恢复日志、发布水位入 Snapshot、旧 Leader epoch fencing | open |
| Q12 | 用户跨币对结算的全局排序 | §9.4 承认 `userSettlementSeq` 生成位置未定；V1 可先用用户级串行 | P0-5：只有 userId key 不够，需用户级统一 Sequencer，并明确用户库写权限 | resolved（顺序部分）：用户串行、用户间并行，不额外引入全局排序（[ADR-0009](../03-decisions/ADR-0009-user-settlement-order.md)）；用户库写权限 Q21 仍 open |
| Q30 | `contract-trade` 的 key 与 Trade Fan-out 顺序 | §5.2 明确「具体策略需定义」；建议撮合输出 trade fact 再 fan-out | §四 指出 key/fan-out 顺序、Outbox 多 Publisher 有序性需明确 | open |

## 说明

- Q8/Q9 是两份源文档的直接冲突，已由 2026-12-27 用户决议关闭；Q12 的顺序部分也由用户决议关闭。
- Q10/Q11/Q30 以及 Q12 中「用户库写权限」部分仍未决；评审 P0-2/P0-4/P0-5 的其余要求继续有效。
- 这些冲突不改变已确认的高层决策（ADR-0003/0004），但会影响实现细节、Kafka 拓扑和状态机设计。
- 未决项开发前必须按 [review-p0.md](review-p0.md) 与 [review-remediation.md](../07-roadmap/review-remediation.md)
  阶段 0 的要求完成设计；本页不替团队选择方案。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5.2–§5.4、§6.6、§9.4、§13.2、§21.4、§21.5。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P0-4、P0-5、§四。
