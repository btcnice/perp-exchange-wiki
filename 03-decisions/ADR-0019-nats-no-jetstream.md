---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0019
---

# ADR-0019: NATS 不启用 JetStream 持久化

## Context

V2 架构中 NATS 负责实时行情/事件分发，并曾把 Core NATS 与 JetStream 作为待确认项
（V2 §29.4 第 19 条）。2026-12-31 的《开发规范与约束汇总》§1.7 明确：**NATS 不启用
JetStream 持久化（已决定，待补 ADR 记录）；持久化与重放由 Kafka / Raft WAL / Snapshot 承担；
NATS 不得替代资金事件的权威来源。**

## Options

- **方案 A（采用）**：NATS 仅做实时分发（Core NATS），不启用 JetStream 持久化；持久化/重放
  由 Kafka、Raft WAL、Snapshot 承担。
- **方案 B（不采用）**：使用 JetStream 持久化并承担部分消息重放。

## Decision

采用方案 A：

1. NATS 只用于实时行情/事件分发和低延迟通知，不启用 JetStream 持久化；
2. 业务事实的持久化与重放由 Kafka（可重放业务事件）、Ledger/Matching Raft WAL/Snapshot
   承担；
3. NATS 丢失/断线不改变 Ledger 资金/仓位/订单权威；客户端通过 REST/快照/业务 cursor 补偿；
4. 私有事件如需可靠推送，仍通过 Kafka/Ledger 事件 + 客户端补偿机制，不依赖 NATS 持久化；
5. 若未来要启用 JetStream，需另提 ADR 并明确 retention/ack/重放边界。

## Consequences

- 移除 V2 中「JetStream 可选」的开放方向；NATS Core 不可靠投递是已知代价；
- 所有需要离线重放的消息必须由 Kafka/WAL/Snapshot 等持久化层承载；
- 需要更新 market-data-and-push、data-architecture、v2-open-items、source-open-items 等；
- 需要明确 NATS Subject/ACL、慢消费者、断线重连和 REST 补偿；
- 与 ADR-0010 并存：本 ADR 固化其中已明确决定的一项；V2 后由 ADR-0020 冻结为开发基线。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md`
  §1.7、§10 第 28 条、§11。
- 用户更新：2026-12-31。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §13.1、§29.4 第 19 条。
- 相关：ADR-0010。
