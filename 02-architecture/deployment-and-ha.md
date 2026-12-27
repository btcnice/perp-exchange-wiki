---
status: draft
owner: TBD
updated: 2026-12-27
---

# 部署拓扑、高可用与容量验证

> 本页整理架构基线 V1.1 的部署拓扑、故障恢复原则和 500 Group 容量约束。
> SLO/NFR 待定项见 [`../00-charter/capacity-and-slo.md`](../00-charter/capacity-and-slo.md)；
> 故障处置见 `06-runbooks/`。

## 1. 逻辑部署（§17.1）

```text
Kafka Cluster
  Broker 1
  Broker 2
  Broker 3

Matching Cluster
  Machine A: 多个 JRaft Group Node
  Machine B: 多个 JRaft Group Node
  Machine C: 多个 JRaft Group Node

Settlement Cluster
  Settlement-1
  Settlement-2
  Settlement-3
  ...
  User DB Shards

MySQL
  OMS DB / User Account DB Shards / Config DB
  Matching durable state or event storage（按实现确定）

Redis
  配置缓存、行情/查询缓存、非权威计数缓存等
```

端到端部署域见 [system-overview.md](system-overview.md) 第 4 节。

## 2. 高可用基线

架构基线 §30.2、§5.1、§15：

- Kafka：至少 3 Broker、副本因子建议 3、`min.insync.replicas=2`；
- JRaft Matching：每 Group 3 副本，多数派 commit；Leader 故障由剩余多数派选举；
- Settlement：多实例扩展，权威状态在 MySQL；按 userId 的 Kafka Partition 与 DB shard 形成顺序边界；
- MySQL：资金权威；用户选择半同步复制方向；半同步不等于严格 RPO=0；
- Redis：缓存，可从事件流/历史库重建，不作为资金权威；
- Flink：Checkpoint 恢复，Kafka 保留期需覆盖可恢复窗口，下游按 version 幂等；
- Push：多个 Push Node；连接归属具体节点，故障时客户端重连 + REST 快照校准，不要求跨节点迁移
  TCP Session。

## 3. 故障恢复原则（§30.2）

- **Kafka 不可用**：OMS 已提交的 Outbox 保留待发；撮合命令不可因未确认而丢弃；
  按业务水位恢复；
- **JRaft Leader 故障**：多数派选举新 Leader；从 Snapshot + committed log 恢复；
  旧 Leader 受 term/epoch fencing；待发成交事件从可恢复日志/Outbox 重建；
- **Settlement 故障**：DB 事务提交前回滚；提交后 Offset 未提交则重复消费，由唯一键幂等；
  用户连续水位不跨过失败事件；
- **Mark Price 不健康**：停止基于过期/异常 Mark Price 的新自动清算判断，进入
  `PAUSED_MARKET_UNHEALTHY`；限制新增风险；已有清算 Case 保持可审计并在可靠价格恢复后重新评估；
  紧急保护策略必须由风险委员会/业务规则定义；
- **Flink 故障**：Checkpoint 恢复；Kafka 保留期覆盖可恢复窗口；下游按 Kline version 幂等；
- **Redis 故障**：缓存从事件流/历史库重建；REST 可降级到历史库/价格服务；资金与仓位权威不受影响；
- **Push Node 故障**：客户端重连到其他节点，REST 快照校准，不要求跨节点迁移 TCP Session；
- **MySQL 主从切换**：核对 GTID、隔离旧主、fencing、连接池恢复、Ledger/余额/Outbox 对账；
  半同步复制不等于严格 RPO=0。

## 4. MySQL 主从切换

架构基线 §15.5：用户已选择 MySQL 半同步复制方向。故障切换需要：

- GTID 集合核对；
- 确认新主包含应保留事务；
- 旧主隔离，防止双主写入；
- 使用 Epoch/Fencing 或等效机制阻止旧主继续接收写入；
- 应用连接切换和连接池恢复；
- 对 Outbox、Ledger、SettlementRecord 和账户余额做一致性检查。

运行手册见 [`../06-runbooks/mysql-failover.md`](../06-runbooks/mysql-failover.md)。

## 5. 500 Group 容量约束

架构基线 §21.5：

- 500 个币对 = 500 个 Raft Group；
- 每个 Group 3 个逻辑副本 = 1,500 个逻辑 Raft Node；
- 三台机器承载全部 500 个 Group 在逻辑上可行，但生产上不应仅凭逻辑可行就确定三台机器足够；
- 生产建议先按多故障域部署至少 5 台或更多撮合节点，采用每组 3 副本、跨机架/可用区放置；
  具体节点数由每 Group 订单率、日志大小、fsync 延迟、快照、CPU 和内存压测决定；
- Leader 尽量均衡分布；热点币对可独立分配更强节点资源或独立撮合集群；
- Raft Group 的成员变更、节点扩容、数据迁移、Group 创建和销毁必须由控制面编排，不能人工在
  生产机器上手工改 peer 配置。

必须测量：单 Group 峰值命令率、平均/最大订单簿深度、每条 Raft 日志大小、批量 Apply 大小、
磁盘 fsync P99、复制 RTT、快照耗时、Leader 变更恢复时间、单进程可稳定承载的 Group 数量。

## 6. 评审 P0-10：容量与部署结论尚未形成

评审意见 V1 P0-10 指出，源文档没有给出：

- 500 Group × 3 副本 = 1,500 个逻辑 Node 的 CPU、堆、线程、fsync、RocksDB 内存是否够；
- 单机 Group 数上限、每 Group 的 WAL fsync 方式、aggregate batch、Snapshot；
- 每台机器 Leader 分布、故障切换后剩余机器容量、leader 选举风暴保护；
- Kafka 500 symbols vs 256 partitions（已决定 256，见 ADR-0008）、Broker 容量、retention；
- MySQL 逻辑分片、物理库数、连接池、主从切换半同步的 RPO；
- 多 AZ/多机房、Redis/Push/Flink 的 HA、RTO/RPO、灾备。

评审结论：现在只能称为「逻辑架构」，不能称为「已验证的高并发高可用系统」；必须先补负载模型、
SLO、压测报告和故障演练。

## 7. 评审要求的压测/演练

评审 §五「必须做的压测/演练」：

- 500 Group、3 副本，5/10 台机器，逐步加负载；测 Group 数对 CPU/内存/GC/fsync 的影响；
- Kill Leader → 选主 + apply 补齐；Kill 整机 → 所有受影响 Group 选举；
- Kafka Broker 挂 1 台、2 台；Consumer 重平衡；
- MySQL 主从切换、半同步退化、旧主隔离；
- Redis/Flink/Push Node 故障；
- 极端行情：Mark 价格高频更新、强平风暴、ADL 批量执行；
- 头号币对流量倾斜、单用户热点成交、同用户跨 500 币对结算；
- WebSocket 1M/5M 连接与重连风暴。

## 8. 不变量

- 每个 stream（symbol/account）内严格有序，同 key 只有一个 leader 写；
- 已 commit 状态可在故障切换后恢复；
- 旧 Leader/旧主写入必须被 fencing 拒绝；
- 待发布撮合事件不能只存在 Leader 内存；
- 缓存/投影故障不能改变资金权威；
- 半同步复制不宣称 RPO=0。

## 9. 待决策

- 部署机器数、故障域、每个 Group 副本放置；
- 多 AZ/多机房/DR、RTO/RPO；
- 单机 Group 数上限与 Leader 分布策略；
- Kafka/MySQL/Redis/Flink/Push 的容量与 HA 方案；
- 迁移/扩容/成员变更流程；
- 压测场景、硬件规格、验收阈值；
- 故障演练排期与演练报告格式。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5.1、§15、§17、§21.5、§30.2、§30.4。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-10、§四、§五。
