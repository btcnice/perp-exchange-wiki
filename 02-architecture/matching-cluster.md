---
status: draft
owner: TBD
updated: 2026-12-31
---

# JRaft 撮合集群（Multi-Raft）

> **V2 架构（2026-12-31 同步，待冻结）**：Matching 只接受 Ledger 已批准的 `ORDER_READY` /
> `CANCEL_READY` / `LIQUIDATION_ORDER_READY` / `ADL_ORDER_READY`，只输出 Trade / OrderLifecycle /
> Depth，不直接改资金和仓位。V2 采用统一 Matching Gateway 消费 Kafka 并按 symbol 路由到
> Raft Leader（即 V1 P0-2 的方案 B，待 V2 冻结确认）。每 symbol 一个 JRaft Group 继续保留。
> 订单簿与撮合确定性规则见 [../01-domain/orders-and-matching.md](../01-domain/orders-and-matching.md)。
> Kafka 侧见 [kafka-topics.md](kafka-topics.md)。

## 1. 为什么用 JRaft

架构基线 §6.1：

- 撮合引擎需要在单个币对内保证严格确定性顺序；
- Raft 负责把 Leader 接收的命令复制到多数派，并按日志顺序 Apply 到状态机；
- Leader 接收订单命令并发起 Raft 提交；Follower 复制日志；多数派确认后日志 Commit；
- 各副本按相同顺序 Apply；
- 状态机在同样的初始状态和命令序列下必须得到相同结果。

Raft 解决的是副本一致性，**不自动解决**业务资金结算、Kafka 消息投递或跨币对全局顺序。

## 2. Multi-Raft：每币对一个 Group

架构基线 §6.2 的初始讨论示例：100 个币对、3 台撮合机器；每个币对一个 Raft Group，
每个 Group 3 个副本，三台机器各承载该 Group 的一个 Node。

- 100 个币对 = 100 个 Raft Group；
- 每个 Group 3 个副本；
- 三台机器各自运行约 100 个 Group Node；
- 总计 300 个逻辑 Raft Node，但不是 300 台物理机器；
- 各 Group 独立选举 Leader；
- 一台机器故障时，剩余两台仍可形成多数派；两台故障时，3 副本组无法形成多数派，停止写入；
- 必须通过 Leader 分布策略避免某台机器承载过多热点币对。

目标规模 500 币对时的部署容量见 [deployment-and-ha.md](deployment-and-ha.md) 与
[../00-charter/capacity-and-slo.md](../00-charter/capacity-and-slo.md)。

## 3. Group 内部模块

架构基线 §6.3：

```text
Matching Node
  |
  +-- Kafka Order Consumer / Router
  |
  +-- RaftGroupManager
  |     +-- BTCUSDT Group
  |     +-- ETHUSDT Group
  |     +-- XRPUSDT Group
  |
  +-- JRaft Node / Replicator
  |
  +-- StateMachine
  |     +-- OrderBook
  |     +-- Matching Algorithm
  |     +-- Event Deduplication
  |     +-- Business Apply Offset
  |     +-- Snapshot
  |
  +-- Matching Event Outbox / Publisher
```

## 4. 状态机要求

架构基线 §6.4：

`StateMachine.onApply(Iterator)` 执行确定性业务逻辑：

- 订单新增、撤单、撮合；
- 更新内存 OrderBook；
- 更新订单/事件幂等状态；
- 更新来源 Kafka `(topic, partition)` 的 Business Apply Offset；
- 产生确定性成交结果/事件记录；
- 维护可 Snapshot 的状态。

Follower 也会 Apply，因此不能依赖本机时间、外部行情、Kafka/WebSocket/API 副作用、
随机数、非确定性迭代顺序或本地机器状态。详见
[../01-domain/orders-and-matching.md](../01-domain/orders-and-matching.md) 第 6.2 节。

## 5. 持久化与目录

架构基线 §6.5：

- 每个 Group 必须有独立 groupId、Node 身份、日志/快照存储目录和状态机实例；
- 同一 Group 的不同副本必须有各自独立的本地存储路径，不能多个 Node 共享同一目录；
- RPC Server 可以由同一进程共享监听端口，但 Group Node、状态机、日志存储必须正确隔离。

示例目录：

```text
/data/matching/
  BTCUSDT/
    raft-log/
    raft-meta/
    snapshot/
    state/
  ETHUSDT/
    raft-log/
    raft-meta/
    snapshot/
    state/
```

## 6. Leader / Follower

架构基线 §6.6：

- Leader 负责接收当前 Group 的订单命令并提交 Raft Task；
- Follower 复制日志并 Apply，保持状态副本；
- 只有 Leader 应向上游确认当前撮合命令的最终处理结果；
- Follower Apply 后不能重复向外发布相同成交副作用；
- Leader 切换后，新 Leader 必须从 Raft 已提交状态恢复，不能使用旧 Leader 的本地内存状态
  直接接管；
- Leader Term 可作为审计和 fencing 信息，但仅在业务写入路径真正拒绝旧 Leader 后，
  才能形成有效 fencing。

## 7. 四个水位（§7）

### 7.1 定义

| 水位 | 含义 |
|---|---|
| Kafka Consumer Offset | Kafka Consumer 已提交的下一条待消费位置 |
| Raft Commit Index | 已被 Raft 多数派确认提交的日志索引 |
| Raft Applied Index | 状态机已经执行完成的最大连续 Raft 日志索引 |
| Business Apply Offset | 状态机已经连续处理完成的 Kafka 来源消息位点 |

Raft Index 与 Kafka Offset 是不同命名空间，不存在数值大小比较关系。

### 7.2 正确处理顺序

```text
Kafka poll
   |
   v
读取 topic/partition/offset
   |
   v
构造 Raft command（包含来源 offset、eventId）
   |
   v
Node.apply(Task)
   |
   v
Raft 多数派复制并 Commit
   |
   v
StateMachine.onApply
   |
   +--> 撮合状态变更
   +--> eventId 幂等记录
   +--> Business Apply Offset 连续推进
   +--> 输出待发布事件
   |
   v
Task Closure 成功完成
   |
   v
Kafka commit offset（下一条 offset）
```

### 7.3 Commit 与 Applied 的区别

- `Raft Commit Index` 可以领先 `Raft Applied Index`；
- `Raft Applied Index` 不能领先 `Raft Commit Index`；
- `TaskClosure.onCommitted()` 表示日志已被多数派提交，但状态机可能还未 Apply；
- 不应在 `onCommitted()` 中提交 Kafka Offset；
- 应在状态机 Apply 成功、业务连续水位推进后，才允许 Kafka Offset 前进；
- `Node.apply(Task)` 通常是异步提交入口，不应把调用返回理解成已经提交或已经 Apply。

### 7.4 Business Apply Offset

必须按 `(topic, partition)` 分别维护，不能只有一个全局 long。例如：

```text
contract-order / partition-0 -> nextOffset=501
contract-order / partition-1 -> nextOffset=882
```

推进规则：

- 只有连续完成的消息才能推进水位；
- 不能因为 offset=502 已完成，就越过未完成的 501；
- `eventId` 用于业务事件幂等；
- `topic+partition+offset` 用于来源消息幂等；
- 不要假设 Kafka offset 在所有场景都一定按业务事件连续；应按实际消费记录维护已完成集合/
  连续前沿；
- Business Apply Offset 必须进入 Snapshot 和恢复流程，不能只放在 JVM AtomicLong 中。

### 7.5 Closure 与状态机

- Leader 提交的 Task 可关联 Closure；
- `StateMachine.onApply` 可能一次 Apply 多条日志；
- Follower 通常没有与 Leader 相同的客户端 Closure；
- Closure 成功应反映对应命令在状态机 Apply 后成功；
- Closure 的异常/取消回调细节需按实际使用的 SOFAJRaft 版本源码确认，不能假设所有异常都恰好
  回调一次；
- Closure 不是唯一幂等机制；必须持久化业务 eventId/来源位点。

## 8. 撮合事件 Outbox（P0 缺口）

架构基线 §13.2 要求：

- 撮合状态机 Apply 后产生确定的成交事实；
- 外部发布不能直接在 `onApply` 中调用 Kafka；
- 可以把待发布事件作为确定性状态的一部分持久化/Snapshot，或采用与 Raft 日志可恢复关联的
  事件发布机制；
- 不能只把事件放在 Leader JVM 内存中，否则 Leader 切换可能丢失待发成交事件。

`matching_event_outbox`（或等价可靠事件日志）字段：event_id、raft_group_id/symbol、
raft_term、raft_index、symbol_sequence、event_type、payload、publish_status、
created_at/published_at。

评审意见 V1 P0-4 指出：源文档没有给出「与 Raft 状态原子绑定」的方案，风险包括：

- 状态机 Apply 成功、事件还没发布，Leader 崩溃 → 事件丢失；
- 事件发布后、水位没落盘，Old Leader 和新 Leader 各发一次 → 下游重复；
- Follower Apply 后也发事件 → 三份重复。

评审建议（**待拍板，尚未裁决**）：

- 事件（至少 `tradeId, eventId, payload, sourceIndex`）作为状态机的确定性输出；
  发布水位 `publishedRaftIndex` 进入 Snapshot；只有 Leader 的 Publisher 发布；
- 或把事件写入与 Raft 日志/Snapshot 可恢复关联的事件日志，Publish 用连续水位；
- 下游用 `tradeId` / `eventId` 幂等；
- 旧 Leader 发布必须带 epoch，下游做 fencing；
- 必须做故障注入测试：Apply 后崩溃、发布后崩溃、Snapshot 恢复后重发。

## 9. Matching 输入/输出与 Matching Gateway（V2）

V2 §8.2 Matching 输入：

- `ORDER_READY`：Ledger 已冻结并批准；
- `CANCEL_READY`：Ledger 已记录撤单请求；
- `LIQUIDATION_ORDER_READY` / `ADL_ORDER_READY`：Ledger 已确认仓位、数量和 fencing；
- Config activation / trading halt 等受控命令。

V2 §8.3 Matching 输出：

- `TRADE`：成交事实，必须可靠持久化；
- `ORDER_ACCEPTED` / `ORDER_REJECTED`；
- `ORDER_CANCELED` / `CANCEL_REJECTED`；
- `ORDER_EXPIRED` / `IOC_REMAINDER_CANCELED`；
- `DEPTH_SNAPSHOT` / `DEPTH_DELTA`。

V2 §8.4：Ledger Order State 与 Matching Order State 是两个关联状态；通过 eventId、orderId、
orderVersion、symbolSequence 和成交累计量协调，不能用一个字符串让两个服务各自更新。

**消费方式**：V2 §4 采用 Matching Gateway 统一消费 `ORDER_READY` 等命令，再按 symbol 路由到
对应 Raft Group。这相当于 V1 评审 P0-2 的方案 B：网关消费所有 command partition，Leader 切换
时由网关重试。V2 仍需补：

- Offset 从 Raft 状态机的 Business Apply Offset 恢复；
- Consumer 提交 Offset 只在 Apply 之后；
- 旧 Leader 被 fencing；
- 分区重分配和 Leader 切换不产生重复 apply。

> Q10 在 V1 中为 open；V2 选择了 Matching Gateway 方向，但 V2 自身「待冻结」，因此暂记为
> **V2 采用方案 B，待冻结确认**。256 个 Partition 下多 symbol 共用分区的问题，由 Matching
> Gateway 按 symbol 路由解决，但 Consumer/Offset/Fencing 细节仍需实现设计。
> 详见 [../09-open-questions/conflicts.md](../09-open-questions/conflicts.md) Q10。

## 10. 故障恢复与动态新增 Group

Leader 崩溃恢复、旧 Leader 隔离和待发布事件重建见
[../06-runbooks/matching-leader-failover.md](../06-runbooks/matching-leader-failover.md)。

动态新增币对（架构基线 §16）不要求重启三台撮合机器；控制面执行：创建 symbol 配置及版本 →
分配固定 Kafka Partition → 生成 groupId/peer/独立存储目录 → 三台机器启动 Group Node →
健康检查与 Leader 选举 → 初始化空订单簿 → 检查 Kafka 路由 → 各服务确认配置版本 →
状态从 INITIALIZING 切为 ACTIVE。约束：

- 每个 Group 使用独立存储目录；
- 三台机器的 Group Node 使用相同 groupId/peer 配置，但各自本地独立存储；
- Group 创建命令必须幂等；
- 控制面要处理部分机器启动失败、重试、回滚和状态恢复；
- Leader 分布应均衡；
- Kafka Partition 采用预留映射，避免临时扩 Partition 造成 key 路由变化；
- 同一 Group 不建议随意塞多个高流量币对；高流量币对独立 Group。

## 11. 评审补充的确定性/清理要求

- P0-8：BigDecimal 统一精度、禁止外部时间/随机数、稳定排序；
- P1：`tradeId` / `eventId` 应由 `symbol + raftIndex + 子序号` 确定性生成，或由上游确定性分配；
- P1：状态机 eventId 去重集合、Snapshot 后裁剪、按业务水位清理，避免 500 Group / 1 亿用户
  下撑爆内存；
- P1：每 Group 存储引擎选型（RocksDBLogStorage vs 分段日志）、500 Group 部署容量、
  Leader 分布、Snapshot/InstallSnapshot、Leader 切换发布 fencing；
- P1：撮合性能（事件批处理、订单簿结构、撤单 O(1)、GC）。

## 12. 容量与压测要求

架构基线 §21.5：500 币对 = 500 Group，每组 3 副本 = 1,500 逻辑 Raft Node；三台机器逻辑上可行，
但生产建议先按多故障域部署至少 5 台或更多撮合节点，具体节点数由每 Group 订单率、日志大小、
fsync 延迟、快照、CPU 和内存压测决定。必须至少测量：单 Group 峰值命令率、平均/最大订单簿深度、
每条 Raft 日志大小、批量 Apply 大小、磁盘 fsync P99、复制 RTT、快照耗时、Leader 变更恢复时间、
单进程可稳定承载的 Group 数量。

## 13. 待决策

- Kafka Consumer 与 Raft Leader 关系（A/B）；
- 500 symbol 与 Kafka partition 映射；
- 撮合事件 Outbox 与 Raft 日志/Snapshot 的原子恢复方案；
- 业务事件 ID 确定性生成；
- 幂等状态清理/快照裁剪；
- Group 存储引擎、GroupManager 实现、成员变更流程；
- 500 Group 部署容量、Leader 分布、选主风暴保护；
- 待发布事件与 fencing 的最终协议。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§8、§9、§19、§25、§27.4、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5.3–§5.4、§6、§7、§8、§13.2、§15.3、§16、§21.5、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-2、P0-3、P0-4、P1、§四。
- 用户决议：2026-12-27（Q8/Q9，ADR-0008；Q9 采用 256 分区）。
