---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / ADL Symbol Scheduler
---

# V1 需求基线 · ADL Symbol FIFO Scheduler

> 需求状态：**Frozen**。基线：2027-01-02。

# 7. ADL Symbol FIFO Scheduler 冻结需求

## 7.1 `ADL-SYMBOL-RECOVERY-SCHEDULING-001` — Symbol FIFO 调度

1. 同一个 Symbol 同时最多一个 ADL Recovery 处于 `ACTIVE`。
2. 同 Symbol 多个 Recovery 按 Bankruptcy 创建顺序 FIFO 排队。
3. 创建顺序相同时，以 `bankruptcyId` 作为确定性排序键。
4. 当前 Recovery 完成或取得合法 ADL 终止结论后，才允许下一个开始。
5. `BLOCKED` 不视为完成，不自动跳过。
6. 当前 Recovery 技术故障暂停时，不得自动释放已有订单预留。
7. V1 不允许 Recovery 优先级插队。
8. 不同 Symbol 可以并行。
9. Symbol 调度不改变 User Ledger Shard 最终仓位校验和预留权威。

## 7.2 `ADL-SYMBOL-SCHEDULER-FENCING-001` — Symbol 级调度执行权

1. 每个 Symbol 独立维护持久化 Lease。
2. 同一 Symbol 同一时刻只有一个有效 Scheduler Worker。
3. 每次成功接管生成更大的单调递增 `fencingToken`。
4. Recovery 启动、推进、完成和队列切换操作均校验 Token。
5. 旧 Worker Token 失效后不能继续推进或启动下一个 Recovery。
6. FIFO 队列持久化，不依赖 Kafka 消息顺序或内存队列。
7. 队列至少持久化：
   - `symbol`
   - `bankruptcyId`
   - `createdAt`
   - `queueSequence`
   - `recoveryStatus`
   - `fencingToken`
8. `queueSequence` 由调度权威分配，保证同一 Symbol 顺序稳定。
9. Worker 故障后，新 Worker 取得更大 Token，加载当前 Recovery 和 FIFO 队列，查询 ADL Engine、Ledger、Matching 真实状态，核对未完成订单和结算，再恢复原 Recovery。
10. 不得因 Worker 故障创建新的 `adlRecoveryId`。
11. Saga Fencing 作用域为 `sagaId`，Scheduler Fencing 作用域为 `symbol`；底层 Lease 实现可以复用，但 Token 独立，不能混用。

## 7.3 `ADL-SYMBOL-SCHEDULER-BLOCKED-HEAD-OF-LINE-001` — 队首阻塞

1. 同一 Symbol 的 Recovery 严格 FIFO。
2. 当前队首 Recovery 进入 `BLOCKED`，仍占据队首位置。
3. `BLOCKED` 不视为完成，不能启动后续 Recovery。
4. 不允许因超时、重试耗尽或服务故障自动跳过队首。
5. 后续 Bankruptcy 可正常创建记录并进入持久化队列，但只能等待。
6. 队首 Recovery 通过已冻结人工运维流程查询、对账、原命令重试和恢复。
7. 人工操作不能直接修改账务事实，也不能绕过 Fencing Token。
8. 队首恢复并取得合法终止结论后，Scheduler 才能启动下一个 Recovery。

## 7.4 `ADL-SYMBOL-QUEUE-ENQUEUE-IDEMPOTENCY-001` — FIFO 入队原子性与幂等

1. 每个 Symbol 独立维护 `queueSequence`，不同 Symbol 序列互不影响。
2. `bankruptcyId` 是队列入队业务幂等唯一键。
3. 同一 Bankruptcy 重复消费事件，只能得到原有队列记录，不能重复入队。
4. `queueSequence` 由 MySQL 持久化序列分配器分配。
5. 入队、序列分配、队列记录创建、Outbox 创建在同一个 MySQL 本地事务完成。
6. 队列顺序只认持久化 `queueSequence`，不依赖 Kafka Offset、消息到达时间、机器时间或线程调度顺序。
7. 重复事件不得重新分配序列，也不得创建新的 `adlRecoveryId`。
8. 入队失败时事务整体回滚。

## 7.5 `ADL-SYMBOL-QUEUE-START-ATOMICITY-001` — 队首启动原子性

1. Worker 必须先取得对应 Symbol 的有效 Lease 和 `fencingToken`，才有资格调度。
2. 启动 Recovery 时，在同一个 MySQL 事务中锁定 Symbol 调度记录。
3. 校验当前 `fencingToken`，并确认队首是最小 `queueSequence` 的未完成 Recovery。
4. 确认该 Symbol 当前没有其他 ACTIVE Recovery。
5. 原子完成 `QUEUED → ACTIVE`、设置 `activeBankruptcyId`、记录启动信息及创建 Outbox 命令。
6. 状态更新使用预期状态条件，防止并发重复启动。
7. Worker 崩溃后，新 Worker 恢复原 `adlRecoveryId`，不能创建新的 Recovery。
8. `ACTIVE` 或 `BLOCKED` 队首都不能被后续 Recovery 越过。

## 7.6 `ADL-SYMBOL-QUEUE-COMPLETION-ADVANCEMENT-001` — 完成与队列释放

1. ADL Engine 必须持久化合法终止结果：
   - `RECOVERY_COMPLETED`
   - `CANDIDATES_EXHAUSTED`
   - `POLICY_LIMIT_REACHED`
2. 所有 ADL Engine Order 必须进入终态。
3. 所有成交必须完成 User Ledger Shard 结算。
4. 所有 ADL Settlement Receipt 必须登记 Insurance Fund Ledger Group。
5. LS 汇总金额必须与 Insurance Fund Ledger Group 登记金额一致。
6. Risk Recovery Saga 确认进入 `ADL_COMPLETED`，才具备释放队列资格。
7. Scheduler 在 MySQL 同一事务中校验 Fencing Token、当前队首和状态，完成队列记录更新、清空 `activeBankruptcyId`、写入 Outbox。
8. 释放后重新执行 FIFO 队首选择和启动事务。
9. Worker 故障恢复时，依据持久化状态判断是否已经释放，不能重复释放。
10. `BLOCKED`、UNKNOWN、对账未完成均不能释放队列。
11. 队列释放不等待 Platform Loss 核销；Saga 可以继续执行平台损失处理。

## 7.7 `ADL-SYMBOL-SCHEDULER-SAGA-CONSISTENCY-001` — Scheduler / Saga 状态一致性

1. Saga 是 ADL 业务状态权威；Scheduler 是 Symbol FIFO 和调度状态权威。
2. 只有 Saga 模块能够确认 `ADL_COMPLETED`。
3. Scheduler 不得自行推断 ADL 已完成。
4. Saga 状态变更与 Outbox 事件创建在同一个 MySQL 事务中完成。
5. Scheduler 通过 Inbox 幂等消费 Saga 的 `ADL_COMPLETED` 事件。
6. 事件携带 `bankruptcyId`、`adlRecoveryId`、`sagaId`、Saga `version` 和 `eventId`。
7. Scheduler 只允许释放与当前 Symbol、当前 ACTIVE Recovery 完全匹配的队列记录。
8. 重复事件幂等处理；乱序事件按 Saga `version` 校验。
9. 事件延迟时保持当前 Recovery ACTIVE，不允许跳过队首。
10. Saga 不直接修改 Scheduler 队列；Scheduler 不直接修改 Saga 状态。
11. 状态异常通过对账恢复，不允许任一模块自行伪造对方业务状态。

## 7.8 `ADL-SYMBOL-SCHEDULER-RECONCILIATION-001` — Scheduler / Saga 对账

1. ADL Scheduler 内部 Reconciliation Worker 负责检查 Saga 与 Scheduler 状态一致性。
2. Saga 是 ADL 业务完成状态唯一权威；Scheduler 是调度状态权威。
3. 支持定时扫描与事件触发扫描。
4. `ADL_COMPLETED + ACTIVE`：核实 Saga 权威状态后，执行受控释放。
5. 非完成状态与 Scheduler `COMPLETED` 不一致：暂停该 Symbol 调度。
6. 多个 ACTIVE、队首不一致、业务 ID 不匹配、Saga 不存在等严重异常，进入 `RECONCILIATION_BLOCKED`。
7. 对账修复必须校验 Lease、Fencing Token 和当前业务状态。
8. 对账不能修改 Saga 状态、重新分配 `queueSequence` 或创建新的 `adlRecoveryId`。
9. 无法确认的状态一律阻塞，不允许推进 FIFO。
10. 对账和修复操作必须幂等并保留审计记录。

## 7.9 `ADL-SYMBOL-LEASE-LIFECYCLE-001` — Lease 生命周期、续租与接管

1. 每个 Symbol 一条独立 Lease 记录。
2. Lease 使用 MySQL 数据库时间判断有效期；不使用 Worker 本地时钟作为时间权威。
3. Lease 至少维护：
   - `symbol`
   - `ownerId`
   - `fencingToken`
   - `leaseExpireAt`
   - `updatedAt`
4. 获取 Lease 时，以数据库时间判断是否过期；未过期且由其他 Worker 持有时获取失败。
5. 成功接管时递增 `fencingToken`，并在同一事务更新 Owner、Token 和到期时间。
6. Worker 定期续租；续租必须同时匹配 `symbol`、`ownerId` 和 `fencingToken`。
7. 续租只延长到期时间，不修改 Token。
8. 续租失败时，Worker 必须立即停止发起新的调度操作。
9. 旧 Worker 即使恢复，也不能凭旧 Token 修改调度状态。
10. 所有调度写操作必须校验当前 Fencing Token；不匹配返回 `STALE_FENCING_TOKEN`。
11. Worker 正常退出可主动释放 Lease，但必须校验 Owner 和 Token。
12. 主动释放 Lease 不代表 Recovery 完成，不改变 FIFO 状态，不清空 `activeBankruptcyId`，不创建新的 Recovery。
13. Lease 是短期调度执行权，不是 Recovery 业务生命周期。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
