---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0011
---

# ADR-0011: Ledger Multi-Raft Groups 与 MySQL Projection Checkpoint

## Context

V2 重构稿 §6.2 明确：**已确认采用路线 A：固定数量的 Ledger JRaft Groups（Multi-Raft）**，
每个 Group 承载多个 virtual user shard。具体 Group 数、每 Group 虚拟分片数、节点部署和迁移
策略仍需压测确定。

V2 §6.3、§29.1 明确：**MySQL Projection Checkpoint 已确定必须进入 Ledger 状态机并纳入
Raft Snapshot**。Projector 先提交 MySQL 业务行和幂等记录，再向 Ledger 提交
`AdvanceMysqlProjectionCheckpoint` 命令；Ledger Raft Commit/Apply 后才算正式推进投影水位。

## Options

- **方案 A（已确认）**：固定数量 Ledger JRaft Groups，承载多个 virtual user shard；
  MySQL Projection Checkpoint 作为 Ledger 状态机持久化元数据并进入 Snapshot。
- **方案 B（V1.1）**：以 MySQL 为资金权威、不使用 Ledger Raft 状态机；该方案已被 V2 取代。

## Decision

1. 采用固定数量 Ledger JRaft Groups（Multi-Raft）承载多个 virtual user shard；
   用户路由链路为 `userId -> hash(userId) -> virtualUserShard -> ledgerGroupId`；
2. 同一用户的 Account、Order、Position、Reservation、Ledger Entry、Funding State 和
   Liquidation Case 属于同一 Ledger Group；不同 Group 可并行；
3. Group 数量、每 Group virtual shard 数、节点分布、快照并发度和迁移策略由压测/演练决定；
   不把 1 亿用户映射为 1 亿 Group；
4. 每个 Ledger Group 在状态机内持久化：
   - `mysqlProjectionCheckpoint`（连续完成的 Ledger 位点，建议包含 `ledgerIndex + eventOrdinal`）；
   - `projectionEpoch`；
   - 可选 `projectorLeaseEpoch`；
   - Snapshot 必须包含上述 checkpoint/epoch 和活动对象、幂等状态、Outbox 等恢复所需状态；
5. MySQL 事务提交成功后才提交 `AdvanceMysqlProjectionCheckpoint`；禁止先推进 Ledger 水位再写
   MySQL；MySQL 已提交、Ledger 水位未提交时允许重放并依靠 MySQL 唯一键/幂等去重；
6. checkpoint 必须是连续完成水位，不能越过中间 gap；Projector 发现 sequence gap 必须暂停该
   分片/Group 后续投影并告警。

## Consequences

- 需要设计 Ledger Snapshot 格式、WAL/Raft 日志保留与清理、跨故障域备份和 Snapshot 恢复演练；
- 需要设计 Projector 的 Kafka Offset / MySQL checkpoint / Ledger index 三类水位的恢复优先级，
  不能相互赋值；
- 需要观测 Projector lag、sequence gap、重放量和 MySQL 投影水位；
- Group 数量、virtual shard 数量、节点拓扑和迁移策略仍是 V2 §29.1 的 open 项；
- 本 ADR 只批准已确认的 Multi-Raft 路线与 Projection Checkpoint，不批准具体 Group 数或
  持久化介质/fsync 策略。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §6.2、§6.3、§22、§25.2、§29.1。
- 相关：ADR-0010、ADR-0004（deprecated）。
