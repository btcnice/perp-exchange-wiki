---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0016
---

# ADR-0016: Q11 Matching Raft Log 与 Trade Outbox 原子性

## Context

评审 V1 P0-4 与 V2 都要求撮合事件可恢复；Q11 曾问 Raft Log 与 Trade/OrderLifecycle Outbox
如何保证不丢不重。2026-12-31 架构决策记录明确原则：**Raft 已提交的撮合日志是撮合事实的
权威来源**；Kafka 发布失败不能导致已提交成交事实丢失。

## Options

- **路线 A（StateMachine Outbox）**：Apply 时将确定性事件和 Outbox 状态纳入状态机持久化/
  Snapshot；Publisher 读未发布事件，Kafka ACK 后推进发布水位；
- **路线 B（从已提交 Raft Log 派生事件）**：事件由 committed log 确定性重建，另有持久化
  消费/发布游标；必须保证快照裁剪日志后仍能恢复未发布事件；
- 不能只在内存维护 Outbox；不能只依赖 Kafka Producer 回调作为持久化证明。

## Decision

原则已确定：

1. Raft 已提交的撮合日志是撮合事实权威来源；Kafka 发布失败不能丢失已提交成交；
2. Matching 事件的 `eventId = matchingGroupId + raftIndex + ordinal`；`ordinal` 是同一 Raft
   Apply 中事件的确定性序号；事件还包含 symbol、symbolSequence、eventType、commandId、
   orderId/tradeId、raftTerm/raftIndex、schemaVersion；
3. StateMachine Apply 必须确定性：更新订单簿/订单状态；生成 Trade/OrderLifecycle 等事件；
   写入可恢复 Outbox/事件日志，或保证能从 committed Raft Log 确定性重建；维护发布进度；
   Snapshot 保存恢复所需数据；
4. 发布顺序：按 `raftIndex + ordinal` 读取 → 发布 Kafka → 等 ACK → 推进持久化发布水位；
   崩溃恢复后从持久化水位继续；
5. Kafka ACK 后、发布水位推进前崩溃会导致重发，因此链路按**至少一次 + eventId 幂等**设计，
   不假设端到端 exactly-once；
6. Snapshot 至少覆盖：当前订单簿/订单状态、symbolSequence、已提交/已 Apply 的 Raft Index/
   Term、未发布 Outbox 或足以重建未发布事件的信息、Outbox 发布水位/游标、命令幂等记录、
   其他影响恢复后确定性的状态。

**未冻结**：选择路线 A 还是 B；日志保留、Snapshot 裁剪、发布水位、故障注入测试协议；
未完成故障注入测试前不能宣称链路无丢失（Q11 剩余项）。

## Consequences

- 事件 ID 确定性规则对 Matching 事件生效；
- 需要 Outbox/事件日志与 Snapshot 设计；
- 需要至少一次发布、下游 eventId 幂等、重复/崩溃恢复测试；
- 需要与 Q30（Trade/OrderLifecycle 事件流）和 Q10（Gateway ACK）一起冻结；
- 需要更新 matching-cluster、event-schema、determinism、runbooks 和测试清单。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §1、§5、§11.3、§12、§14。
- 用户更新：2026-12-31。
- 相关：ADR-0015、ADR-0018；评审意见 V1 P0-4。
