---
status: approved
owner: TBD
updated: 2026-12-31
---

# 部署拓扑、高可用与容量验证（V2）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：部署域增加固定数量 Ledger JRaft Groups、MySQL
> History Projector、TDengine、NATS；MySQL 不再是资金权威，而是历史/查询投影。V2 明确
> Ledger Multi-Raft 路线 A 和 Projection Checkpoint 进 Snapshot，但 Group 数量、持久化
> 介质/fsync、RPO/RTO、多 AZ/DR 仍待确认。SLO/NFR 见
> [../00-charter/capacity-and-slo.md](../00-charter/capacity-and-slo.md)。

## 1. 逻辑部署（V2 §2、§4、§26）

```text
[API / OMS]
  API Gateway -> Order Service -> Kafka Order Bus
[Kafka]
  ledger.user-command / ledger.matching-command / matching.execution-event(Q30 建议) /
  Settlement / Funding / Risk / Liquidation / ADL Topics
[Ledger Platform]
  Ledger Router -> fixed Ledger JRaft Groups (Multi-Raft)
  Per Group: WAL/Raft Log + Snapshot + State Machine + MySQL Projection Checkpoint + Outbox
  Ledger Projector -> MySQL History Projection
[Matching Platform]
  Matching Gateway -> JRaft Matching Nodes (每 symbol 一个 Group, 3 replicas/group)
  Per Group: Raft Log + Snapshot + OrderBook + durable event outbox
[History / Market]
  MySQL History DB (订单/成交/账户/仓位/账本/风险/保险/ADL 历史与投影)
  TDengine (行情 tick/Kline/funding history)
  Redis (可重建缓存)
  NATS (实时行情/私有事件分发)
  WebSocket Push Nodes
```

## 2. 高可用基线（V2 §25.3、§29）

- Kafka：至少 3 Broker、副本因子建议 3、`min.insync.replicas=2`；
- Ledger：固定数量 JRaft Groups（Multi-Raft），多数派 commit；Leader 切换从 committed
  log/Snapshot 恢复；旧 Leader fencing；
- Matching：每 symbol 一个 Group、每 Group 3 副本；Leader 切换从 Raft/Snapshot 恢复；
- MySQL：历史/查询投影，不再承担实时资金权威；仍需要主从/备份/连接池设计，主从切换 RPO
  待确认；
- TDengine：行情时序存储，需 WAL/replica/backup；版本/副本/保留待确认；
- NATS：实时分发，Core NATS，不启用 JetStream（ADR-0019）；不持久，持久化/重放由 Kafka/
  Raft WAL/Snapshot 承担；
- Redis：可重建缓存，不作权威；
- WebSocket Push Node：连接归属具体节点，故障时客户端重连 + REST 快照校准，不要求跨节点
  迁移 TCP Session。

## 3. 故障恢复（V2 §25.3）

- OMS 已发送但未收到 Ledger 回复：按 requestId 查询 Ledger，不盲目重建订单；
- Ledger 已 Apply、Kafka ack 前宕机：Outbox 重发，下游按 eventId 幂等；
- Ledger Leader 切换：从 committed log/Snapshot 恢复，旧 Leader fencing；
- Matching 已成交、Trade 未发出：Matching durable outbox 重发；
- Trade 只结算一方：Coordinator 重试另一方，对账告警；
- MySQL 不可用：Ledger 继续按自身持久化运行，Projector backlog 增长，恢复后补投影；
- NATS 不可用：实时推送降级/重连，不影响 Ledger 资金结算；客户端通过 REST 快照恢复；
- TDengine 不可用：Kline/tick writer 缓冲或 Kafka 重放；Mark 计算与推送独立于 Kline 写入；
- Mark 源不健康：暂停自动强平判断或进入明确降级规则；不能用 stale Mark 执行常规爆仓；
- Redis 不可用：缓存重建；资金与仓位权威不受影响。

## 4. Ledger WAL / Snapshot / 备份

V2 §22、§29.1：

- Ledger 每条命令必须有确定性序列；Raft Commit 后 Apply；状态可由 committed log 重放；
- Snapshot 至少包含 Account/全部占用、Reservation、Order、Position/Cross Pool、Funding
  State、Liquidation Case/fencing、幂等状态、连续水位、MySQL Projection Checkpoint、Outbox
  状态、lastIncludedIndex/Term、checksum；
- Snapshot 不能替代 WAL；恢复时先校验 Snapshot，再重放其后的 committed log；
- Snapshot 成功、校验通过并按 JRaft 安装/复制机制安全使用后，才能清理旧日志；
- 必须定期做 Snapshot 恢复演练，并将 Snapshot 与必要 Raft Log 备份到独立故障域；
- **待确认**：WAL 是否必须 fsync 后才确认冻结成功、是否允许 group commit、Snapshot 频率、
  日志保留、跨机房备份、RPO/RTO（V2 §29.1 第 2、4 条）。

## 5. 容量约束

### 5.1 Matching

256 个 symbol = 256 个 Matching Raft Group；每组 3 副本 = 768 个逻辑 Raft Node；V1.1 针对
500 币对的「三台/至少 5 台」建议已不适用；具体节点数、故障域/机架/可用区放置、Leader 分布由
每 Group 订单率、日志大小、fsync、快照、CPU/内存压测决定；Leader 均衡、热点币对独立资源/
集群；成员变更/扩容/迁移由控制面编排。

### 5.2 Ledger

V2 已确认固定数量 Ledger JRaft Groups 承载多个 virtual user shard；Group 数（64/128/256/
1024 仅为压测候选）、每 Group virtual shard 数、节点分布、快照并发度、迁移策略必须压测/
演练确定。不把 1 亿用户映射为 1 亿 Group。若同一 Group 单线程 Apply，不同用户可能共享
Apply 瓶颈，需要分片数量/批量策略压测。

## 6. 评审 P0-10 与 V2 新缺口

V1 评审 P0-10 的容量问题在 V2 仍成立，且新增 Ledger/TDengine/NATS/投影：

- Ledger Group 数量、每机 Group 数、CPU/堆/线程/fsync/RocksDB 或存储引擎内存、WAL 策略、
  Snapshot、Leader 分布、故障切换容量；
- Matching 256 Group 的部署容量、Leader 分布、选主风暴；
- Kafka 256 symbols vs 256 partitions 一币对一分区（ADR-0014）与 V2 Topic 划分、Broker 容量、
  retention；
- MySQL 逻辑/物理分片、连接池、主从切换半同步 RPO、Projector backlog；
- TDengine 版本/部署/副本/备份/保留/写入规模；
- NATS 集群是否独立、跨可用区（JetStream 已由 ADR-0019 关闭）；
- MySQL/Redis/TDengine/NATS/Push 的 HA、RTO/RPO、灾备；
- 1 亿注册用户的 DAU/峰值在线/峰值订单/成交/WS 连接/成交分布（V2 §29.6）。

评审结论仍成立：当前是逻辑架构，不能称为已验证的高并发高可用系统；必须补负载模型、SLO、
压测报告和故障演练。

## 7. 必须做的压测/演练（V2 §27.4 + V1 §五）

- Ledger：并发下单抢同一余额、重复 `ledger.user-command`、Apply 中途故障/Leader 切换、部分成交/撤单
  竞争、同用户跨币对 Cross Pool 串行、资金费重复结算、账本平衡、Projection 水位；
- Matching：Trade 重发、Posting 重发、双方一边成功/失败、symbolSequence/userSequence gap、
  Matching Outbox 崩溃恢复；
- Liquidation/ADL：Mark 过期/跳变/来源不足、同用户多币对 Cross Case、旧 fencing epoch、
  梯度减仓、保险基金不足、ADL 候选不足/排名复现；
- Market/TDengine/NATS/WS：Trade 重复/乱序/迟到、Kline 不重复累加、Index/Mark 不伪造成交量、
  TDengine Writer 重启/revision、depth gap 重拉快照、NATS 断线/慢消费者、Push Node 重启、
  WebSocket 重连/私有事件 cursor 补偿；
- 故障注入：Ledger/Matching Leader、Kafka Broker、MySQL 主从、TDengine、NATS、Redis、Push；
- 容量：256 Group、Ledger Group 数、节点数、极端行情、热点币对、1M/5M WS 连接。

## 8. 不变量

- 每个 stream（symbol/user）内严格有序，同 key 只有一个 leader 写；
- 已 commit 状态可在故障切换后恢复；
- 旧 Leader/旧主写入必须被 fencing 拒绝；
- 待发布 Ledger/Matching 事件不能只存在 Leader 内存；
- 缓存/投影/行情存储故障不能改变 Ledger 权威；
- MySQL 投影不能回写 Ledger；
- 半同步/复制策略不宣称未确认的 RPO。

## 9. 待决策

- Ledger Group 数量/拓扑/迁移/节点分布（ADR-0011、V2 §29.1）；
- Ledger WAL fsync/group commit、Snapshot 周期、RPO/RTO、多 AZ/DR；
- Matching 256 Group 部署容量、Leader 分布、选主风暴；
- Kafka Partition/Topic/Broker/Retention；
- MySQL 历史投影/主从/容量；TDengine/NATS/Redis/Push 的 HA 与容量；
- 压测/演练排期与验收阈值。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §1.7、§10 第 28 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §2、§4、§6、§19、§21–§23、§25–§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-10、§五。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §17、§21、§30（历史背景）。
