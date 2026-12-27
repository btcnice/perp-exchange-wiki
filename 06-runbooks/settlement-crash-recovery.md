---
status: draft
owner: TBD
updated: 2026-12-27
---

# Runbook: 结算崩溃与 Offset 提交失败恢复

> 本页按 `templates/runbook.md` 编写。源文档只给出原则，未给出具体命令和阈值。

## 症状

- Settlement 进程崩溃/重启；
- DB 事务提交后、Kafka Offset 提交前宕机；
- 同一 Trade 的买卖双方一边已结算、一边待重试；
- 用户级结算 Lag 升高、连续水位落后；
- 幂等冲突/重试次数升高。

## 影响

- 重复消费由幂等记录识别；若幂等失效可能重复扣款/重复结算；
- 买卖双方可能短时间不一致，需最终收敛；
- 若跳过失败事件推进水位，会破坏用户内顺序；
- 资金/仓位以 MySQL 事务为准，JVM 内存不可作为完成状态。

## 止血

1. 确认 DB 本地事务是否已提交；
2. 确认 Settlement Offset 是否已提交；
3. 若存在重复/不一致风险，先暂停对应 Partition 消费；
4. 不跳过失败事件；不手工推进用户连续水位；
5. 保留失败事件的 eventId、tradeId、userId、settlementId 与版本信息。

## 根因定位

- 检查 `trade_settlement_record` 唯一键/状态；
- 检查 DB 事务日志、锁等待、连接池、错误码；
- 检查 Kafka Offset 与 DB 提交的先后关系；
- 检查买卖双方 SettlementRecord；
- 检查批次中是否有失败事件卡住后续事件；
- 检查账户/仓位/ledger/outbox 是否同事务写入。

## 恢复步骤

1. DB 事务提交前崩溃：事务回滚，等待 Kafka 重试；
2. DB 事务提交后、Offset 未提交：允许重投，由唯一幂等记录识别已结算；
3. 买卖双方一边成功：重试/重放另一方，直到双方 SettlementRecord 完成；
4. 用户批次中间失败：保留顺序，不跳过；修复后重试；
5. 对账检查：账户余额、Ledger、Reservation、Position、Cross Pool、SettlementRecord；
6. 恢复消费并观察。

## 验证

- 同一 Trade 重复消费不重复扣款/结算；
- 同一用户连续水位连续推进；
- 买卖双方最终一致；
- 账户/仓位/Ledger/Reservation/Cross Pool 对账一致；
- 无跳过失败事件；
- 失败重试次数/延迟回落。

## 事后改进

- 记录崩溃点、事务/Offset 状态、重放范围；
- 补齐故障注入：DB 提交后 Offset 提交前宕机、批次中间失败、一边成功一边失败；
- 检查幂等键、唯一键、锁顺序、事务边界；
- 评估连接池、热点 DB shard、单用户热点；
- 更新 runbook 与测试清单。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9.3、§14.3、§15.2、§15.4、§18.5、§30.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P1、§五。
