---
status: draft
owner: TBD
updated: 2026-12-31
---

# 源文档冲突与未定义项

> 本页列出源文档之间**互相冲突或一方缺失、另一方要求补齐**的点，不做裁决。
> 每个条目在开发前必须拍板；拍板后应写入对应领域/架构文档，必要时新增 ADR。
> 2026-12-27 用户对 Q8/Q9/Q12 作出决议（ADR-0008/0009）；2026-12-31 又对 Q8/Q9/Q10/Q11/
> Q12/Q30/Q31/Q32 作出方向/原则决议（ADR-0014 至 ADR-0018）；仍有可靠协议/参数待冻结。
> 本页保留历史冲突与当前状态。

## 冲突/缺口总表

| # | 问题 | 架构基线 V1.1 | 评审意见 V1 | 当前状态 |
|---|---|---|---|---|
| Q8 | 下单与撤单是否合并同一有序命令流 | §5.2 拆为 `contract-order` 与 `contract-order-cancel`，仅注明「需协调顺序」 | P0-1：跨 Topic 无顺序，建议合并 | resolved 方向：统一 `ledger.user-command`（[ADR-0014](../03-decisions/ADR-0014-user-command-stream-and-256-symbol-one-to-one.md)）；多 OMS 入口排序协议仍 open |
| Q9 | Kafka 订单入口 Partition 数与币对规模 | §5.3 建议 128 个 Partition；§21 目标 500 币对 | P0-3：128 与 500 对不上，建议 512/1024 或每 symbol 独立路由 | resolved：目标改为 256 币对、256 Partition、一币对一分区（[ADR-0014](../03-decisions/ADR-0014-user-command-stream-and-256-symbol-one-to-one.md)） |
| Q10 | Matching Consumer 与 Raft Leader 的关系 | §5.4 定义 `matching-order-cg`；§6.6 只有 Leader 确认；未说明消费组归属 | P0-2：Leader-only 消费 vs 统一 Matching Gateway | resolved 方向：Matching Gateway（[ADR-0015](../03-decisions/ADR-0015-matching-gateway-and-matching-command.md)）；ACK/Offset/fencing 待冻结 |
| Q11 | 撮合事件 Outbox 与 Raft 状态的原子绑定 | §13.2 要求不能只放 Leader 内存，要求可恢复；未给具体方案 | P0-4：要求事件作为确定性输出/可恢复日志、发布水位入 Snapshot、旧 Leader epoch fencing | resolved 原则：Raft committed log 权威、eventId=matchingGroupId+raftIndex+ordinal、Outbox/至少一次+幂等（[ADR-0016](../03-decisions/ADR-0016-matching-event-outbox-and-id.md)）；路线 A/B 待冻结 |
| Q12 | 用户跨币对结算的全局排序 | §9.4 承认 `userSettlementSeq` 生成位置未定；V1 可先用用户级串行 | P0-5：只有 userId key 不够，需用户级统一 Sequencer | resolved 原则：用户串行、用户间并行，`userSequence` 只由 Ledger Apply 生成（[ADR-0017](../03-decisions/ADR-0017-user-sequence.md)）；跨 Topic 业务屏障待定义 |
| Q30 | `contract-trade` key 与 Trade/OrderLifecycle 顺序 | §5.2 明确「具体策略需定义」 | §四 指出 key/fan-out 顺序、Outbox 多 Publisher 有序性需明确 | 建议：统一 `matching.execution-event`（[ADR-0018](../03-decisions/ADR-0018-matching-execution-event.md)，draft）；最终 Topic 决议待定 |
| Q31 | V2 `order.intent`/`order.cancel-intent` 与 Q8 合并命令流的冲突 | V1 Q8 已决定合并（ADR-0008） | V2 §19 使用两个 Topic | resolved 方向：统一 `ledger.user-command`（[ADR-0014](../03-decisions/ADR-0014-user-command-stream-and-256-symbol-one-to-one.md)） |
| Q32 | V2 Ledger→Matching 的 OrderReady/CancelReady 跨 Topic 顺序 | V1 Q8 要求同一命令流；V2 分属不同 Topic | 需证明同 symbol 顺序，或合并/加 sequencer | resolved 方向：统一 `ledger.matching-command`（[ADR-0015](../03-decisions/ADR-0015-matching-gateway-and-matching-command.md)）；多 Ledger Group 汇聚顺序待冻结 |

## 说明

- Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 在 2026-12-31 的架构决策记录中给出了方向/原则，已固化到
  ADR-0014 至 ADR-0018；其中 Q30 仍是建议方案（ADR-0018 draft）。
- Q8/Q9/Q31 的方向已关闭：`ledger.user-command`、256 币对/256 Partition 一币对一分区；
  多 OMS 入口排序协议仍 open。
- Q10/Q32 方向已关闭：Matching Gateway + `ledger.matching-command`；ACK/Offset/fencing、
  多 Ledger Group 汇聚顺序仍 open。
- Q11 原则已关闭：Raft committed log 权威、确定性 eventId、Outbox/至少一次；路线 A/B、
  Snapshot/发布水位等仍 open。
- Q12 原则已关闭：`userSequence` 只由 Ledger Apply 生成；跨 Topic 业务屏障/cutoff 仍 open。
- Q30 建议统一 `matching.execution-event`；最终 Topic 决议待定（ADR-0018 draft）。
- 旧 ADR-0008 已 deprecated（由 ADR-0014 取代）；V1 的 ADR-0003/0004 已 deprecated；V2 总体
  见 ADR-0010，冻结见 ADR-0020。
- 未决项开发前必须按 [review-p0.md](review-p0.md)、[v2-open-items.md](v2-open-items.md) 与
  [review-remediation.md](../07-roadmap/review-remediation.md) 的要求完成设计；本页不替团队
  选择方案。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§8、§19、§25、§29（V2 Topic 划分/Q31/Q32）。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5.2–§5.4、§6.6、§9.4、§13.2、§21.4、§21.5。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P0-4、P0-5、§四。
