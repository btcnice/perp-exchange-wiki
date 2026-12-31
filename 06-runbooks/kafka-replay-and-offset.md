---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: Kafka 重放与 Offset 对齐（V2）

> 本页按 `templates/runbook.md` 编写。V2 中 Kafka 是业务事件总线；Offset、Matching Raft
> 水位、Ledger Raft/Event Sequence、MySQL Projection Checkpoint 是不同命名空间，不能互相
> 赋值。源文档只给出原则，具体命令和阈值待补。

## 症状

- Consumer Lag 增长/持续不降；
- Consumer 重启后重放、重复消费；
- Offset 回退、Rebalance 频繁；
- Business Apply Offset 与 Kafka Offset 不一致；
- Ledger Raft/Event Sequence、UserSequence、MySQL Projection Checkpoint 与 Kafka Offset
  不一致；
- 撮合/结算出现重复处理或陈旧事件覆盖；
- Projector 重放/sequence gap。

## 影响

- 至少一次投递下可能重复处理；幂等失效会导致重复撮合/重复结算；
- 若跳过未完成 offset，用户连续水位可能错误前进；
- 旧消息可能覆盖新行情/新状态（Redis 需版本保护）；
- 不影响已提交资金事实，但会带来对账差异和延迟。

## 止血

1. 停止自动提交/自动重置（Consumer 关闭自动提交是源文档要求）；
2. 确认当前 Consumer 的 offset 与状态机 Business Apply Offset / Ledger 位点 / MySQL 事务/
   Projection Checkpoint 的关系；
3. 若出现重复成交/重复结算风险，先暂停相关下游发布与消费；
4. 不要直接重置 offset 到未知位置；先确认幂等状态与业务水位；
5. 确认 Rebalance 期间旧 Consumer 的在途任务，使用 DB 幂等/锁/fencing。

## 根因定位

- 检查 `(topic, partition)` 的 Consumer Offset、Business Apply Offset 和连续前沿；
- 检查 eventId/source offset 幂等状态；
- 检查 Consumer 与 Raft Leader 关系（评审 P0-2）；
- 检查 Kafka Broker/副本/ISR、Rebalance 耗时；
- 检查是否存在未提交 Raft 日志、Snapshot 恢复或配置变更。

## 恢复步骤

1. 撮合 Consumer：只在对应 Raft 命令已 Apply 且 Business Apply 连续水位推进后提交 offset；
2. Ledger Consumer：只在 Ledger Apply 成功且连续后提交 Kafka Offset；
3. MySQL Projector：MySQL 业务数据+幂等记录事务提交后，才向 Ledger 提交
   `AdvanceMysqlProjectionCheckpoint`；不能先推进 Ledger checkpoint 再写 MySQL；
3. 使用 Kafka 重放/重启消费，让至少一次投递重新处理；
4. 通过 eventId、source topic/partition/offset、tradeId、用户结算幂等键防重；
5. 用户连续水位不跨过失败/未完成事件；
6. 恢复后观察 Consumer Lag 与对账结果。

## 验证

- Consumer Offset 与 Business Apply Offset 对齐且连续；
- 重复消费不产生重复成交/重复结算；
- 用户连续水位无跳跃；
- Kafka Lag 回落到预期；
- 对账无新增差异；
- 重放旧消息不覆盖更高版本缓存。

## 事后改进

- 记录重放范围、重复量、耗时、对账结果；
- 补齐「重复消费、Offset 回退、Rebalance、Consumer 重启」测试；
- 检查 Kafka retention 是否覆盖可恢复窗口；
- 评估 Consumer/Partition/Leader 绑定方案；
- 完善幂等状态保留/清理规则。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3.4、§6.3、§19、§22、§25、§27.4。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5.1、§5.5、§7、§15.2、§15.4、§21.4、§27.5、§30.2。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P1、§五。
