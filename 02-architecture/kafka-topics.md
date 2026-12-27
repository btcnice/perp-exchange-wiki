---
status: draft
owner: TBD
updated: 2026-12-27
---

# Kafka 集群、Topic 与 Offset 规则

> 本页整理架构基线 V1.1 的 Kafka 基础、Topic 规划、Partition、Consumer Group 与 Offset。
> 评审意见 V1 指出下单/撤单 Topic 拆分、Partition 数与 500 币对、Consumer 与 Raft Leader
> 关系存在 P0 缺口；本页只登记冲突，不裁决。详见
> [`../09-open-questions/conflicts.md`](../09-open-questions/conflicts.md)。

## 1. Kafka 集群基础

架构基线 §5.1 的生产建议：

- 至少 3 个 Broker，副本因子建议 3；
- `min.insync.replicas=2`，生产者 `acks=all`；
- 生产者启用幂等；若使用事务，明确事务语义边界；
- Consumer 关闭自动提交；
- Topic 保留时间按重放、审计和容量规划确定；
- 监控 ISR、UnderReplicatedPartitions、请求延迟、磁盘、网络和 Consumer Lag；
- Kafka 不是撮合状态的权威存储；JRaft 状态机是撮合状态的复制执行机制。

架构基线 §21.4 生产基线建议：`replication.factor=3`、`min.insync.replicas=2`、
`acks=all`、幂等生产者开启；关键命令 Topic 禁止自动提交 Offset；关键 Topic 使用独立 ACL、
配额、保留策略和告警。是否启用 Kafka 事务应按具体链路定义，不能把 Kafka EOS 当成
MySQL/JRaft/Redis/WebSocket 的端到端 exactly-once。

## 2. Topic 规划（源文档建议 V1 + 2026-12-27 决议）

架构基线 §5.2；2026-12-27 用户决议 Q8：下单/撤单合并为同一命令流（见
[ADR-0008](../03-decisions/ADR-0008-command-stream-and-order-partitions.md)）。

| Topic | Key | 作用 | 顺序边界 |
|---|---|---|---|
| `contract-order-command`（暂名；原 `contract-order` + `contract-order-cancel` 合并） | symbol | 下单/撤单/批量撤单/改单等订单命令 | 同 symbol 同 Partition；用 `commandType` 区分 |
| `contract-order-result` | symbol | 接受、拒绝、撤单确认等 | 同 symbol |
| `contract-trade` | userId 或 trade 路由键 | 成交事实/撮合输出 | 具体策略需定义 |
| `contract-settlement` | userId | 用户级结算事件 | 同 userId 同 Partition |
| `contract-config-change` | symbol/config scope | 配置变更通知 | 按配置实体 |
| `contract-risk-command` | userId | 风险动作/强平命令 | 同用户有序入口 |

源文档特别说明：`contract-trade` 的 key 不能随意决定。撮合输出天然按 symbol 有序；结算需要
按 userId 有序。若单个 Trade 要同时送达买卖双方，建议由撮合输出一份 trade fact，再由
Trade Fan-out / Settlement Event Builder 拆成两个 user settlement event，分别以 userId 为 key
写入 `contract-settlement`。不要假设一条以 symbol 为 key 的消息自动满足用户跨币对顺序。

## 3. Partition 规划

架构基线 §5.3：

- 订单入口：固定 `symbol -> partition` 映射；同一币对所有订单命令进入同一个 Partition；
  **2026-12-27 已决定订单入口采用 256 个 Partition**（ADR-0008）；256 小于 500 个币对，
  因此存在多个 symbol 共用同一 Partition；
- 不要随意增加 Partition 后继续使用简单 hash 路由，因为 key 到 Partition 的映射可能变化，
  破坏历史顺序边界；可以使用自定义稳定路由表 `symbol_partition_mapping`；
- 结算入口：`contract-settlement` 以 userId 为 key；同一用户不同币对的结算事件进入同一
  Partition；多个 Settlement 实例加入同一个 Consumer Group，共同消费 Partition；
  同一 Consumer Group 中一个 Partition 同一时刻只分配给一个 Consumer 成员；不同 Partition
  可并行；
- Kafka 分区分配不是 DB 写入唯一保护；Rebalance 时仍可能有旧 Consumer 的在途任务，
  必须用数据库幂等、事务锁和必要的 fencing。

> 评审 P0-3 指出 128 个 Partition 与 500 个 symbol 对不上。2026-12-27 用户已决定采用 256 个
> Partition；256 仍小于 500，多个 symbol 共用 Partition，评审 P0-2/Q10（Consumer 与 Raft Leader
> 的关系）仍需继续拍板。

## 4. Consumer Group

架构基线 §5.4 建议：

| Consumer Group | 消费 | 作用 |
|---|---|---|
| `matching-order-cg` | `contract-order-command`（暂名） | 路由到对应 Raft Group |
| `trade-fanout-cg` | 撮合成交事实 | 拆分用户级结算事件 |
| `contract-settlement-cg` | `contract-settlement` | 按 userId 落到用户 DB shard |
| `contract-order-result-cg` | 订单结果 | 更新 OMS 订单状态/通知 |
| `risk-market-cg` | 成交、仓位和行情事件 | 风控 |

同一个 Topic 可由不同 Consumer Group 独立消费，各自有独立 Offset。

> 评审 P0-1 已由 2026-12-27 决议关闭：NEW / CANCEL / CANCEL_ALL / AMEND 合并到同一个命令流，
> 用 `commandType` 区分。评审 P0-2 仍未决：`matching-order-cg` 如何与 Raft Leader 绑定；
> 256 个 Partition 下多个 symbol 共用分区，更需要在 Q10 中明确消费与路由方式。

## 5. Kafka Offset 规则

架构基线 §5.5、§7：

- Kafka Offset 是 Consumer 在某 Partition 下一条要消费的位置；
- 处理 offset=500 成功后，提交 offset=501；
- 撮合 Consumer 不得在消息刚被拉取时提交 Offset；必须等该消息对应的 Raft 命令已经被
  状态机 Apply，并且 Business Apply 水位连续推进后，再提交 Kafka Offset；
- Settlement Consumer 也必须等 DB 本地事务提交后，才提交对应 Offset；
- Business Apply Offset 必须按 `(topic, partition)` 分别维护，并进入 Snapshot/恢复；
- 只有连续完成的消息才能推进水位。

完整四水位定义和正确顺序见 [matching-cluster.md](matching-cluster.md) 第 7 节。

## 6. 500 币对下的 Topic/Partition 规划

架构基线 §21.4：

- 500 个币对不等于必须给每个 Topic 建 500 个 Partition，也不等于每个业务 Topic 都使用同一
  Partition 数；
- 订单命令 Topic：稳定的 `symbol -> partition` 路由表；**当前决定为 256 个 Partition**
  （ADR-0008），256 < 500，需设计多 symbol 共用分区的路由/消费方案，并保留热点隔离能力；
  Partition 数一旦影响 key 映射，不可随意增加后继续使用默认 hash 路由；
- 成交事实 Topic：撮合原生顺序是 symbol 内顺序，按 symbol 路由；结算 fan-out 再拆成
  userId key 的 `contract-settlement`；
- 用户结算 Topic：Partition 数必须大于等于目标并行消费单元，并根据用户事件率、单分区吞吐、
  批量事务和 DB 能力压测确定；
- 行情 Topic：按 symbol 分区；成交、指数、标记价格可分 Topic，避免不同数据类型互相影响
  保留策略和消费延迟；
- 风控事件：按 userId 分区；强平命令按 symbol 路由到撮合，不能把 userId key 的事件直接当成
  撮合分区路由；
- 对高流量头部币对允许独立 Topic/Partition 池或专用集群，但迁移需要路由版本、双读/停写窗口
  和 offset 对账。

Kafka Broker 数量、磁盘吞吐、网卡、Partition 总数、每 Broker Partition 上限、复制流量和
retention 必须依据消息大小、峰值写入率、保留时长和副本因子计算。不能只根据 500 币对给出
固定 Broker 台数。

## 7. 不变量

- 同一 symbol 的订单命令进入固定 Partition，再进入对应 Raft Group；
- 同一 userId 的所有币对结算事件进入同一 Partition；
- Consumer 关闭自动提交，Offset 在 Apply/本地事务提交后提交；
- 不跳过未完成 offset 推进 Business Apply 水位；
- Kafka 不是资金/撮合状态的权威存储；
- 至少一次投递 + 业务幂等，不宣称端到端 exactly-once；
- Topic 保留时间不能因行情缓存消费落后而提前删除成交事实（源文档 §25.4）。

## 8. 待决策

- 256 个 Partition 下多 symbol 共用的 symbol -> partition 映射与热点隔离；
- Matching Consumer 与 Raft Leader 的关系（Q10）；
- Broker 规格、Retention、压测目标；
- `contract-trade` 的 key 与 fan-out 策略；
- 头部币对独立 Topic/Partition 池的迁移方案；
- Outbox 多 Publisher 的 aggregate 有序性；
- 幂等表留存与清理；
- Kafka 多 AZ、DR、压测。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.2、§4.3、§5、§7、§9.3、§21.4、§25.4、§30.2。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P1、§四。
- 用户决议：2026-12-27（Q8/Q9，ADR-0008）。
