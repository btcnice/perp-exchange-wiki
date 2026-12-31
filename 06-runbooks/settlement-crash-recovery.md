---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: 结算/Posting 与 Projector 崩溃恢复（V2）

> 本页按 `templates/runbook.md` 编写。V2 中结算由 Ledger Apply 完成，Trade Posting 由
> Trade Fanout 拆分为双方；MySQL 是投影。源文档只给出原则，具体命令和阈值待补。

## 症状

- Settlement Coordinator 显示 Trade 长期 `PENDING` / 一方 `DONE` 一方未完成；
- Ledger Trade Posting 重试/幂等冲突；
- Ledger 已 Apply、Trade 事件/Outbox 重发；
- 同一 Trade 双方一边成功、一边失败；
- MySQL Projector lag/sequence gap，但 Ledger 正常；
- 用户账单/成交/仓位历史与 Ledger 不一致。

## 影响

- 买卖双方可能短时间不一致，需要最终收敛；
- 重复 Posting 若幂等失效会重复结算；
- Projector 落后会影响历史查询，但不改变 Ledger 权威；
- 若把 MySQL 投影当权威并反向补偿，会造成更大事故。

## 止血

1. 确认 Ledger 是否已 Apply（按 tradeId/postingId/eventId 查询）；
2. 确认是否只是 Projector/查询投影落后；
3. 若存在重复/不一致风险，暂停相关 Ledger 命令消费或 Projector；
4. 保留 Trade Fact、Posting、eventId、tradeId、userId、postingRole、reservationId、
   positionId、orderVersion、ledgerIndex 等证据；
5. 不跳过失败事件推进用户连续水位；不手工改 MySQL 反向影响 Ledger。

## 根因定位

- 检查 Trade Fact → Posting → Ledger Trade Ingest → Ledger Apply 的每一环；
- 检查 tradeId/postingId 幂等、orderId/orderVersion、positionVersion、Reservation；
- 检查 maker/taker 一方成功一方失败的 Coordinator 状态；
- 检查 Ledger Outbox / Kafka / Projector 水位；
- 检查 MySQL Projection Checkpoint、eventId、`ledgerIndex + eventOrdinal`；
- 检查是否跨 Ledger Group/跨用户分片。

## 恢复步骤

1. Matching Trade 重发/Matching Outbox 重发（按 tradeId 幂等）；
2. Trade Fanout 重发 Posting（按 tradeId + userId + postingRole 幂等）；
3. Ledger 对未完成一方重试；已成功一方不重复结算；
4. Coordinator 推动 `PENDING → MAKER_DONE/TAKER_DONE → BOTH_DONE`；
5. Projector 从 Ledger checkpoint 后补写 MySQL；
6. 对账：Matching vs Ledger、Ledger vs MySQL Projection、Trade 双方 Settlement；
7. 逐步恢复消费/查询。

## 验证

- 同一 Trade 重复 Posting 不重复扣款/结算；
- 买卖双方最终一致；
- 同一用户连续水位/ledgerIndex 连续；
- Ledger vs MySQL 投影一致；
- 账户/仓位/Ledger Entry/Reservation 对账一致；
- Projector lag/sequence gap 清零；
- 无跳过失败事件。

## 事后改进

- 记录崩溃点、Outbox/Kafka/Projector/checkpoint 状态、重放范围；
- 补齐故障注入：Ledger 已 Apply 后 Kafka ack 前宕机、Trade 重发、Posting 重发、单边失败、
  Projector 崩溃/checkpoint 失败；
- 检查幂等键、事务边界、Reservation、positionId；
- 评估 Ledger Group/热点用户/Projector 容量；
- 更新 runbook 与测试清单。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5.2、§6.3、§14.3、§15、§22.4、§25.3、§27.4。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9、§14、§15.4（历史原则）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P1、§五。
