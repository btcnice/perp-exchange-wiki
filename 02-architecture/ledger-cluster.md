---
status: approved
owner: TBD
updated: 2026-12-31
---

# Ledger 集群与状态机（V2）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Ledger 是唯一交易状态权威。V2 已确认采用固定数量
> Ledger JRaft Groups（Multi-Raft）承载多个 virtual user shard；MySQL Projection Checkpoint
> 必须进入状态机并纳入 Snapshot（ADR-0011）。Group 数量、持久化介质、fsync/group commit、
> Snapshot 周期与备份目标仍待确认。
> 领域账本/复式记账见 [../01-domain/ledger.md](../01-domain/ledger.md)。

## 1. Ledger 与 Matching 是两套不同状态机（V2 §6.1）

| 项目 | Ledger | Matching |
|---|---|---|
| 分片主键 | userId / virtualUserShard | symbol |
| 状态 | Account、Reservation、Order、Position、Ledger | OrderBook、价格队列、撮合订单 |
| 权威 | 资金/仓位/交易订单状态 | 订单簿和成交顺序 |
| 输入 | `ledger.user-command`、Trade、CancelResult、Funding、Liquidation | `ledger.matching-command`、Risk/Config 命令 |
| 输出 | `ledger.matching-command`、Settlement、Position/Account Event | Trade、Depth、OrderLifecycle |
| 持久化 | Ledger WAL/Raft + Snapshot | Matching Raft Log + Snapshot |
| 不负责 | 订单簿撮合 | 账户资金结算 |

## 2. 分片与路由

V2 §6.2、§14.5：

```text
userId -> hash(userId) -> virtualUserShard -> ledgerGroupId
```

- 同一用户的 Account、Equity/Risk State、Order、Position、Reservation、Ledger Entry、Funding
  State 和 Liquidation Case 必须归属同一 Ledger Group；
- 不同用户可分布到不同 virtual user shard/Group 并行；
- 已确认路线 A：固定数量的 Ledger JRaft Groups（Multi-Raft），每个 Group 承载多个 virtual
  user shard；
- 64/128/256/1024 仅作为压测候选，不是已确定的 Group 数；
- 不把 1 亿用户映射为 1 亿 Ledger Group；
- Group 数、每 Group virtual shard 数、节点分布、快照并发度、迁移策略由压测和故障演练确定。

## 3. Ledger 内部对象

V2 §3.2：Account、Reservation、Order、Position、Cross Margin Pool、Ledger Entry、Funding
State、Liquidation State、Idempotency、Outbox。Position 采用多独立仓位（positionId，
ADR-0012）。

## 4. 命令与 Apply

V2 §6.4 建议 V1 命令集合：

```text
DepositCredited
WithdrawHoldCreated
WithdrawCompleted
WithdrawReleased
OrderIntentAccepted
OrderIntentRejected
OrderCancelRequested
OrderCancelConfirmed
OrderCancelRejected
TradePostingApplied
FundingSettlementApplied
PositionMarginAdjusted
LeverageChanged
MarginModeChanged
LiquidationCaseStarted
LiquidationOrderAccepted
LiquidationExecutionApplied
InsuranceTransferApplied
AdlExecutionApplied
ConfigVersionActivated
```

命令是请求/意图；Event 是状态机 Apply 后的结果；命令不可直接当成成功事实。

`OrderIntentAccepted` 的原子 Apply（V2 §6.5）：幂等检查 → 资金可用性检查 → Reservation →
Account 可用/冻结/占用 → Order/版本 → Ledger Entry → Event Outbox → shard/user sequence。
任一步失败，整个 Apply 不得留下部分状态。

## 5. MySQL Projection Checkpoint

V2 §6.3、§29.1（已确认必须进入状态机并纳入 Snapshot，ADR-0011）：

每个 Ledger Group 状态机除业务状态外，还维护：

- `mysqlProjectionCheckpoint`：已确认成功写入 MySQL 的最大连续 Ledger 位点（建议含
  `ledgerIndex + eventOrdinal`）；
- `projectionEpoch`；
- 可选 `projectorLeaseEpoch`；
- `lastSnapshotIndex` 等由 Raft Snapshot 机制维护，不与 MySQL 投影水位混用。

推进协议：

1. Projector 从可靠事件流读取连续事件，记录本批起止 Ledger 位点；
2. 在一个 MySQL 事务内写业务投影 + 幂等记录；
3. MySQL 事务提交成功后，向对应 Ledger Group 提交
   `AdvanceMysqlProjectionCheckpoint`；
4. Ledger 校验 Group、epoch、单调递增和连续性，Raft Commit/Apply 后更新 checkpoint；
5. 步骤 2 成功、步骤 3 失败/崩溃：重启后重放，MySQL 幂等去重，再推进水位；
6. 步骤 2 失败：绝不能执行步骤 3，水位停滞并告警；
7. 该 checkpoint 是 Ledger 已确认 MySQL 投影连续写到的位置，不是 MySQL binlog position，
   也不是 Kafka Consumer Offset；三类水位不能互相赋值；
8. `AdvanceMysqlProjectionCheckpoint` 默认不再作为普通业务历史事件投影回 MySQL，避免反馈环。

## 6. 读接口

V2 §6.7 建议：

- `GetAccount(userId, consistency=STRONG|STALE_OK)`；
- `GetPositions(userId, symbols?, positionSide?, positionId?, consistency=...)`；
- `GetOrder(userId, orderId)`；
- `GetOpenOrders(userId, symbol?)`；
- `GetLedgerCursor(userId)`；
- `GetRiskInputSnapshot(userId)`；
- `GetLiquidationState(userId)`。

查询可从 Leader 做强一致读，或从 Follower 做带 appliedIndex 的弱一致读；返回值带
`ledgerShardId`、`ledgerIndex`、`userVersion`，便于调用方检测版本落后。MySQL 投影只用于
历史/查询，不能默认为实时（V2 §3.3）。

## 7. WAL / Snapshot / 恢复

V2 §22：

- 每条命令必须有确定性序列；Raft Commit 后 Apply；所有状态变更可由 committed log 重放得到
  同样结果；
- WAL/Raft Log 记录 shardId、groupId、term、index、commandId、eventId、userId、commandType、
  schemaVersion/configVersion、payload、checksum、apply result/emitted event IDs；
- Snapshot 至少包含 Account/全部账户占用、Reservation、Order、Position/Cross Pool/风险锁/版本、
  Funding 结算游标、Liquidation Case/fencing、幂等去重状态与连续业务水位、MySQL Projection
  Checkpoint、Outbox 未发布事件/发布游标、Snapshot format/schema version、lastIncludedIndex/
  Term、checksum；
- Snapshot 不能替代 WAL；恢复时先校验 Snapshot，再重放其后的 committed log；
- Snapshot 成功、校验通过并按 JRaft 安装/复制机制安全使用后，才能按规则清理旧日志；
- 必须定期做 Snapshot 恢复演练，并将 Snapshot 与必要 Raft Log 备份到独立故障域；
- 恢复流程：选择有效 Snapshot → 重放 committed WAL/Raft Log → 恢复 Outbox 水位/幂等索引/
  Projection Checkpoint → 确认状态完整后再开放写入 → Projector 从持久化 checkpoint 之后补写；
- Risk Monitor 根据 Ledger 当前快照 + 最新健康 Mark 重建风险内存索引；
- Market/TDengine 独立从 Kafka/Trade archive 恢复，不影响 Ledger 状态。

## 8. 水位

V2 §25.2：

Matching Kafka → Matching Raft 仍需 Kafka Consumer Offset、Raft Commit Index、Raft Applied
Index、Business Apply Offset（按 topic/partition）。

Ledger 还有：Ledger Raft Commit Index、Ledger Applied Index、Ledger Event Sequence/userSequence、
持久化的 MySQL Projection Checkpoint、Projector 的 Kafka Consumer Offset（若投影事件走
Kafka）。这些水位不在同一命名空间，不能直接比较；Kafka Offset 只能在对应事件安全处理后
提交；MySQL 事务提交后才允许向 Ledger 提交 Projection Checkpoint 推进命令；Ledger
checkpoint 只有在该命令 Raft Commit/Apply 后才前进。

## 9. 故障处理

V2 §25.3：

- OMS 已发送但未收到 Ledger 回复：按 requestId 查询 Ledger，不盲目重建订单；
- Ledger 已 Apply、Kafka ack 前宕机：Outbox 重发，下游按 eventId 幂等；
- Ledger Leader 切换：从 committed log/Snapshot 恢复，旧 Leader fencing；
- Matching 已成交、Trade 未发出：Matching durable outbox 重发；
- Trade 只结算一方：Coordinator 重试另一方，对账告警；
- MySQL 不可用：Ledger 继续按自身持久化运行，Projector backlog 增长，恢复后补投影；
- NATS 不可用：实时推送降级/重连，不影响 Ledger 资金结算；
- TDengine 不可用：Kline/tick writer 缓冲或 Kafka 重放；Mark 计算与推送独立于 Kline 写入；
- Mark 源不健康：暂停自动强平或进入明确降级规则；
- Redis 不可用：缓存重建，资金/仓位权威不受影响。

## 10. 监控

V2 §27.1：每 Shard 命令 TPS、Apply P50/P95/P99、Raft commit/apply lag、WAL fsync latency、
snapshot duration/size、用户热点分布、单用户命令率、锁/版本冲突、Reservation 总量/异常负数、
账本不平衡数量、Outbox backlog/最老事件年龄、MySQL Projector lag/sequence gap/重放量。

## 11. 待决策

- Ledger Multi-Raft Group 数量、virtual shard 数量、节点拓扑、迁移（ADR-0011）；
- Ledger 持久化介质：WAL 是否必须 fsync 后才确认冻结、是否允许 group commit、Snapshot 频率、
  日志保留、跨机房备份（V2 §29.1 第 2 条）；
- Ledger RPO/RTO、跨可用区/跨地域复制（V2 §29.1 第 4 条）；
- MySQL Projection 强一致要求（V2 §29.1 第 4 条、§29.2 第 11 条）；
- userSequence 分配与跨 Kafka Topic 合流（V2 §29.1 第 5 条）；
- Rebuild/Projector 切换/epoch/fencing 的最终协议。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3、§6、§7、§15、§21、§22、§25、§27、§29。
- 相关：ADR-0010、ADR-0011、ADR-0012、ADR-0014、ADR-0015、ADR-0016、ADR-0017；
  [../01-domain/ledger.md](../01-domain/ledger.md)。
