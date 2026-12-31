---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: 撮合 Leader 故障切换

> 本页按 `templates/runbook.md` 编写。V2 中 Matching 只消费 Ledger 已批准的 ORDER_READY/
> CANCEL_READY/LIQUIDATION_ORDER_READY 并输出 Trade/OrderLifecycle/Depth；匹配状态恢复仍
> 以 Matching Raft Log/Snapshot 为准。源文档只给出恢复原则，未给出具体命令和阈值；
> 标注「待补/待演练」的地方必须在生产前补齐。

## 症状

- 某 symbol 的 Raft Group 无 Leader、Leader 不可达或 `Raft Commit/Applied` 停滞；
- 撮合 Apply 延迟升高、待发布撮合事件积压；
- Leader 变更次数异常；
- 旧 Leader 仍试图接受命令/发布事件（fencing 失效风险）。

## 影响

- 受影响 symbol 的撮合停止/延迟；
- 已提交日志可通过新 Leader 恢复，未提交日志可能被覆盖；
- 若事件 Outbox 与 Raft 状态未原子绑定，可能丢失/重复发布成交事件（评审 P0-4）；
- 其他 symbol 的 Group 可能正常。

## 止血

1. 确认多数派是否存活；不要手工修改生产 peer 配置（架构基线 §21.5）；
2. 通过控制面/运维手册隔离故障节点；
3. 确认旧 Leader 被 term/fencing 拒绝，禁止其继续接受命令或向新下游发布有效结果；
4. 评估是否需要暂停该 symbol 新命令或进入降级；
5. 若撮合事件发布状态不明，暂停下游消费/发布并按事件水位核对，避免重复结算。

## 根因定位

- 查看 Group 的 Leader 状态、term、Commit Index、Applied Index；
- 查看 Raft 日志复制延迟、磁盘 fsync、Snapshot 时间/大小/失败；
- 查看 Consumer 与 Raft Leader 的关系（评审 P0-2）；
- 查看待发布撮合事件数量与 `publishedRaftIndex`/Outbox 状态；
- 检查是否发生分区/多数派丢失、旧 Leader 被网络隔离等。

## 恢复步骤

1. 由剩余多数派选举新 Leader；
2. 新 Leader 从已提交日志 + Snapshot 恢复，不使用旧 Leader 本地内存状态接管；
3. 确认 Business Apply Offset 从 Snapshot/状态恢复；
4. 从可恢复的事件 Outbox/日志重建待发布事件；
5. 旧 Leader 隔离并 fencing；
6. 确认 Kafka 路由、Consumer 绑定与配置版本正常；
7. 逐步恢复该 Group 命令处理与下游发布。

## 验证

- Commit Index / Applied Index / Business Apply Offset 连续推进；
- 新 Leader 的订单簿/成交结果与回放一致；
- 旧 Leader 不能继续发布；
- 成交事件不丢、不重；下游按 tradeId/eventId 幂等；
- Snapshot 恢复成功，待发布事件可重建；
- 上游 Kafka Offset 规则仍满足「Apply 后提交」。

## 事后改进

- 记录触发原因、恢复时间、RPO/RTO、重复/丢失检查结果；
- 补齐/演练故障注入：Kill Leader、Kill 整机、旧 Leader fencing、Apply 后崩溃、
  Snapshot 恢复后重发；
- 评估 Group 容量、Leader 分布、fsync/快照瓶颈；
- 更新本 runbook 与 `09-open-questions` 中相关项。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5.1、§8、§9、§25.3、§27.4。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §6.6、§7、§15.3、§16、§21.5、§30.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-2、P0-4、§五。
