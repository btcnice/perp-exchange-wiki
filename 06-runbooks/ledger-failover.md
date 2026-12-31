---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: Ledger Leader 故障切换与恢复（V2）

> 本页按 `templates/runbook.md` 编写。V2 中 Ledger 是唯一交易状态权威，恢复必须以
> Ledger WAL/Raft Log + Snapshot 为准，不能从 MySQL 历史投影恢复状态。具体命令、阈值和
> 审批流程待补。

## 症状

- 某 Ledger Group 无 Leader、Leader 不可达或 Raft Commit/Applied 停滞；
- OMS 的 OrderIntent/CancelIntent 超时或无法得到结果；
- Matching 收不到对应的 ORDER_READY/CANCEL_READY；
- Ledger Outbox 积压、Projection Checkpoint 停滞、MySQL Projector lag/sequence gap；
- Risk Monitor 风险状态落后；
- 旧 Leader 仍可能接受写命令/发布事件（fencing 失效风险）。

## 影响

- 受影响用户的订单、资金、仓位、风险/强平命令无法推进；
- 已 commit 状态可由新 Leader 从 Snapshot + committed log 恢复；
- 未 commit 日志可能被覆盖，不能向外当作已完成业务；
- MySQL 投影可能落后，但 MySQL 不是权威，不能反向覆盖 Ledger；
- 其他 Ledger Group 可能正常。

## 止血

1. 确认多数派是否存活；不要手工修改生产 peer 配置（V2 §6.2/§26）；
2. 通过控制面/运维手册隔离故障节点；
3. 确认旧 Leader 被 term/epoch/fencing 拒绝，禁止继续接受写命令或发布有效事件；
4. 评估是否暂停受影响用户的写命令/下游消费；
5. 若 Projector 水位/Outbox 状态不明，暂停相关 Projector/发布，按 checkpoint 核对；
6. 不把 MySQL 投影当作恢复来源；不手工推进 Ledger checkpoint。

## 根因定位

- 查看 Group 的 Leader 状态、term、Commit Index、Applied Index；
- 查看 Raft 日志复制延迟、WAL fsync、Snapshot 时间/大小/失败；
- 查看 Ledger Outbox backlog、待发布事件、MySQL Projection Checkpoint；
- 查看 Projector lag/sequence gap、epoch/fencing；
- 查看磁盘/网络/快照/选主风暴；
- 检查是否发生多数派丢失或旧 Leader 网络隔离。

## 恢复步骤

1. 由剩余多数派选举新 Leader；
2. 新 Leader 从 Snapshot + committed Raft Log 恢复，不使用旧 Leader 本地内存接管；
3. 校验 Snapshot checksum/lastIncludedIndex/Term，重放 snapshotIndex+1 之后的 committed log；
4. 恢复 Outbox 发布水位、幂等索引、user sequence、MySQL Projection Checkpoint；
5. 旧 Leader 隔离并 fencing；
6. Projector 读取 Ledger Group 当前持久化 checkpoint，从其后连续事件位点补写 MySQL，
   允许重复消费，靠 MySQL 幂等去重；
7. Risk Monitor 根据 Ledger 当前快照 + 最新健康 Mark 重建风险内存索引；
8. 确认状态完整后逐步开放写入与消费。

## 验证

- Commit/Applied Index 连续推进，Ledger 快照/日志可重放；
- 订单/资金/仓位状态与恢复前已提交状态一致；
- 无重复冻结、无重复订单、无重复结算；
- Outbox 不丢、不重；Projector 从 checkpoint 补齐；
- Ledger vs MySQL / Matching vs Ledger / Ledger vs Wallet 对账无新增差异；
- 旧 Leader 不能继续写/发布；
- 消费水位/Projection Checkpoint 连续，不越过 gap。

## 事后改进

- 记录故障原因、恢复时间、RPO/RTO、重复/丢失检查结果；
- 补齐/演练：Kill Leader、Kill 整机、Snapshot 恢复、WAL 截断、Projector 重放、
  Projection Checkpoint 失败；
- 评估 Ledger Group 数/Leader 分布/WAL fsync/Snapshot/容量；
- 更新本 runbook 与 `09-open-questions/v2-open-items.md` 中相关项。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §6.2–§6.5、§22、§25.3、§27.4、§29.1。
- 相关：ADR-0011；[ledger-cluster.md](../02-architecture/ledger-cluster.md)。
