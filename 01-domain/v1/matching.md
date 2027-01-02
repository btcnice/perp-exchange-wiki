---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Matching
---

# V1 需求基线 · Matching

> 需求状态：**Frozen**。V1 需求基线。

### 2.1 Matching

-   V1 规划 3 台 Matching 机器。
-   V1 规划 256 个 Symbols。
-   每个 Symbol 对应：
    -   一个 Kafka Partition；
    -   一个独立 JRaft Group；
    -   一个三副本 Raft 组。
-   每个 Matching Engine 可独立部署，并可承载一个或多个 Symbol。
-   Symbol 到 Matching
    节点的分配由配置管理；不要求每台机器都常驻维护全部 Symbol
    的完整深度。
-   节点资源规划与故障后的容量承载必须通过实际压测验证，不能假设三台机器同时承载全部
    Symbol 一定安全。

## 4. Matching 撮合与高可用

### 4.1 Leader 与 Kafka 消费

-   每个 Symbol 独立一个 JRaft Group。
-   Symbol Leader 消费对应 Kafka Partition，使用手动 `assign` 模式。
-   只有通过 Raft 领导权和提交条件确认的 Leader 才能处理该 Symbol 的
    Kafka 输入。
-   不能仅凭 `isLeader()` 判断节点可以安全消费。
-   Raft Term、Leader 身份和多数派提交构成最终安全边界。
-   新旧 Leader 切换时必须防止旧 Leader 继续产生有效业务输出。

### 4.2 状态机与确定性

-   Matching StateMachine Apply 必须确定性。
-   撮合规则以价格优先、时间优先（FIFO）为基础。
-   部分成交、剩余数量、订单状态和成交序列必须可通过日志重放得到相同结果。
-   Raft Log 是撮合状态机事实来源。
-   不能依赖不确定的本地时间、随机数或外部可变状态决定 Apply 结果。
-   订单簿内存状态可由 Snapshot + committed Raft log 恢复。

### 4.3 Outbox 与事件发布

-   在同一次确定性 Apply 中生成对应 Outbox 事件。
-   事件 ID 使用 `groupId + raftIndex + ordinal` 等确定性方式生成。
-   每个 Symbol 的 `symbolSequence` 单调递增。
-   Outbox Publisher 发布 Kafka 后收到 Broker ACK，再通过 Raft 记录
    `MarkOutboxPublishedThrough`。
-   只能确认连续的 Symbol
    Sequence；不能跨越未成功发布的事件确认后续事件。
-   Outbox reclaim 必须等待相关 Raft Commit + Apply 条件满足。
-   发布语义为 at-least-once；下游必须按 eventId 幂等。
-   Kafka ACK 不能等同于本地 enqueue 成功。

### 4.4 Publisher 与 Kafka 配置

-   每个 Symbol 使用稳定的 Kafka `transactional.id`，不能使用 nodeId 或
    Term 作为唯一身份。
-   新 Leader 通过 `initTransactions()` 对旧 Producer 实施 fencing。
-   消费端使用 `read_committed`。
-   Producer 使用幂等配置、`acks=all`，并按目标可靠性配置 replication
    factor / min ISR。
-   同一 Symbol 由一个有序 Publisher 发布。
-   建议批量上限 100 events，或首条事件等待 10ms 后发送。
-   约 85 个活跃
    Producer/机器只是均衡分布估算，必须通过压测验证，不是已验证容量指标。

------------------------------------------------------------------------

## 2027-01-02 基线补充：Matching 与订单事实

1. Matching 只执行 Ledger 授权的订单。
2. Matching 对订单创建幂等：同一 ID、同一请求返回原订单状态；同一 ID、不同请求内容拒绝。
3. Matching 在 Symbol JRaft Group 内串行处理撮合与撤单。
4. 同一 Symbol 的 `symbolSequence` 单调递增。
5. Matching 订单状态事件与成交事实事件分开表达。
6. 成交事实使用唯一 `fillEventId`。
7. Ledger 消费 Matching 事件，完成成交结算并发布业务结果。
8. `FILL_SETTLED` 只能在 Ledger 完成结算后产生。
9. Matching 终态不代表 Ledger 已完成所有 Fill 结算。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
