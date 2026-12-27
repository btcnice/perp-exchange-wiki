---
status: draft
owner: TBD
updated: 2026-12-27
---

# 02 · 架构（Architecture）

> 本目录整理架构基线 V1.1 与评审意见 V1。评审明确：目前是逻辑架构，尚未通过容量压测、
> 故障演练证明；未决/冲突项见 [`../09-open-questions/README.md`](../09-open-questions/README.md)。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [system-overview.md](system-overview.md) | 总链路、服务边界、核心原则、部署域 | draft |
| [matching-cluster.md](matching-cluster.md) | JRaft Multi-Raft、四水位、Leader/Follower、撮合 Outbox | draft |
| [kafka-topics.md](kafka-topics.md) | Kafka 基础、Topic/Partition、Consumer Group、Offset | draft |
| [settlement-service.md](settlement-service.md) | userId 分片结算、Trade Fan-out、MySQL 切换 | draft |
| [data-architecture.md](data-architecture.md) | 表清单、数据库分层、虚拟分片、数据保留 | draft |
| [market-data-and-push.md](market-data-and-push.md) | Index/Mark、Flink K 线、Redis、WebSocket Push | draft |
| [deployment-and-ha.md](deployment-and-ha.md) | 部署拓扑、故障恢复、500 Group 容量验证 | draft |

## 1. 核心原则

- **按 key 分片**：symbol → 撮合 shard；userId → 账本/结算 shard；每 shard 一个 leader；
- **MySQL 是资金权威**；Redis 只做缓存；
- **撮合热路径不直接写 MySQL**：撮合状态使用 Raft 状态机 + WAL/快照；订单/资金在 OMS/用户库
  本地事务中完成，详细边界见各页；
- **命令幂等**：每个命令带唯一业务键，重试安全；
- **事件日志为准**：撮合状态以 JRaft 日志/状态机为准；MySQL 是资金权威；SQL 查询与
  缓存的一致性级别需按场景定义；
- **先 commit 后回执**：未到多数派 commit 的命令不得返回成功、不得 apply；
- **Kafka 是输入日志**：消费后作为 Raft 命令 propose，offset 与业务水位绑定，未 commit 可重放；
- **故障恢复**：leader 切换 + fencing、WAL 回放、快照、对账。

## 2. 高可用（草案）

- 每种有状态角色：leader + follower 复制，quorum commit；
- 网关/OMS/结算消费者：多实例扩展；订单/资金权威在 MySQL，结算顺序由 userId Partition +
  DB shard 保护；
- Kafka：高可用分区 + 足够保留时间；
- MySQL：用户选择半同步复制方向，半同步不等于严格 RPO=0；
- DB：资金权威，按 user shard 备份/恢复；
- Redis/Flink/Push：缓存/计算/连接层，可重建或重连。

## 3. 可观测性

延迟、错误、队列深度、复制延迟、commit 延迟、投影滞后、对账差异；
全链路 trace + 审计日志（不含凭据）。详细指标见
[`../05-standards/observability.md`](../05-standards/observability.md)。

## 4. 待决策

- 具体技术选型、部署形态、容量模型、多活方案；
- Kafka Consumer 与 Raft Leader 关系；
- 500 symbol 与 Kafka partition 映射；
- 撮合事件 Outbox 原子恢复；
- 用户库单一写者（Q21；用户串行/用户间并行已由 ADR-0009 决议）；
- 多 AZ/DR、RTO/RPO。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.2–§1.3、§2–§3、§5–§9、§13–§17、§21–§30。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§一、§四、§五。
- 用户决议：2026-12-27（Q8/Q9/Q12，ADR-0008/ADR-0009）。
- 现有 Wiki：本文件历史草案。
