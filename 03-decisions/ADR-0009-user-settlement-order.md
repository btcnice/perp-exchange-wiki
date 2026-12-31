---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0009
---

# ADR-0009: 用户结算顺序：按用户串行、用户间并行

> **V2 状态：继续有效，并由 ADR-0017 细化。** 2026-12-31 决议明确：`userSequence` 只由 Ledger
> StateMachine 在 Apply 时生成；同一用户状态同 Ledger Raft Group 串行；跨 Topic 业务先后需
> 业务屏障/cutoff，不能仅凭 Kafka Offset 推导。用户串行、用户间并行、不额外引入跨币对全局
> Sequencer 的原则保留。

## Context

架构基线 V1.1 §9.1 已确认：按 userId 分片结算，同一用户串行、不同用户并行。
评审意见 V1 P0-5 指出：仅靠 userId 作为 Kafka key 只能保证同一 Partition 内的顺序，不能保证
多个 symbol Group 产生成交时的跨币对全局顺序；建议引入用户级 Settlement Fan-out / Sequencer，
并明确用户库写权限。

2026-12-27 用户决定：Q12「用户结算就按照用户是串行，用户和用户之间是并行」。

## Options

- **方案 A（采用）**：以 userId 为顺序边界，同一用户所有币对的资金事件进入同一 Partition/
  用户级队列串行处理；不同用户并行；不额外引入跨币对全局 Sequencer。
- **方案 B（不采用）**：在 A 之外增加用户级全局单调序号（`userSettlementSeq`）并对跨币对事件
  做统一全局排序，以追求跨 symbol 的全局时间顺序。

## Decision

1. 同一 userId 的所有币对结算事件进入同一 Partition，由用户级入口/队列串行处理；
2. 不同 userId 之间并行处理；
3. 不额外引入跨币对全局 Sequencer；同一用户的事件按进入用户结算入口的顺序串行执行；
4. 继续使用用户级串行队列 + DB 行锁/乐观版本 + 幂等保证正确性；不跳过失败/未完成事件推进
   用户连续水位；
5. `userSettlementSeq` 不再作为必须的全局排序字段；如实现需要用于幂等/水位，可另行设计，
   但不得把它当作撮合跨币对全局时间顺序。

## Consequences

- 跨币对撮合的全局时间顺序不被保证；同一用户不同币对成交的先后，以进入用户结算入口的
  顺序为准；
- 全仓用户的保证金占用、可用余额、风险判定可能受该到达顺序影响，必须由用户内串行、DB 锁/
  版本、风险快照和幂等保护；
- 热点用户可能成为串行瓶颈，需后续实测优化，不能先拆散同一用户并发写共享账户；
- 用户库的单一写者/写权限问题（Q21）仍未解决：OMS 订单结果、结算、风控、强平可能并发写
  同一用户库，仍需明确所有者、锁顺序和重试策略；
- 需要监控用户级事件积压、连续水位、Trade 两边结算不一致持续时间；
- 若未来业务要求跨币对全局时间顺序，应新增 ADR，而不是在实现中隐式引入。

## 来源

- 用户决议：2026-12-27（Q12）；2026-12-31（ADR-0017 细化 `userSequence`）。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9、§14.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P1。
- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §6。
- [ADR-0004](ADR-0004-userid-sharded-settlement.md)、[ADR-0017](ADR-0017-user-sequence.md)。
