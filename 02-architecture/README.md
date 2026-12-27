---
status: draft
owner: TBD
updated: 2026-12-27
---

# 02 · 架构（Architecture）

## 1. 组件总览（草案）

```
Client / API ──▶ Gateway ──▶ OMS ──▶ Command/Event Bus (Kafka)
                                      │
                                      ▼
                                 Matching (per symbol, single writer)
                                      │ events
                                      ▼
                            Settlement / Ledger (per account shard, single writer)
                                      │ events
                                      ▼
                         Risk / Funding / Market Data / Projection
                                      │
                                      ▼
                                   PostgreSQL（查询/报表投影）
```

> 上图是初稿，细节需 ADR 评审；输入来源（Kafka / HTTP / WS）与模块拆分待定。

## 2. 核心原则
- **按 key 分片**：symbol → 撮合 shard；account → 账本 shard；每 shard 一个 leader。
- **热路径不碰 DB 事务**：内存状态机 + WAL/事件日志 + 多数派复制。
- **命令幂等**：每个命令带唯一业务键，重试安全。
- **事件日志为准**：DB 是异步投影；查单/查余额需定义一致性级别（leader 读 / minSeq 读己之写 / 最终一致）。
- **先 commit 后回执**：未到多数派 commit 的命令不得返回成功、不得 apply。
- **Kafka 是输入日志**：消费后作为 Raft 命令 propose，offset 与 commit 绑定，未 commit 可重放。
- **故障恢复**：leader 切换 + fencing、WAL 回放、快照、对账。

## 3. 高可用（草案）
- 每种有状态角色：leader + follower 复制，quorum commit。
- 网关/OMS/结算消费者：无状态多实例。
- Kafka：高可用分区 + 足够保留时间。
- DB：投影/报表，可重建。

## 4. 可观测性
- 延迟、错误、队列深度、复制延迟、commit 延迟、投影滞后、对账差异。
- 全链路 trace + 审计日志（不含凭据）。

## 5. 待决策
- 具体技术选型（Java/JRaft/Kafka/PostgreSQL/Redis 等）、部署形态、容量模型、多活方案。
