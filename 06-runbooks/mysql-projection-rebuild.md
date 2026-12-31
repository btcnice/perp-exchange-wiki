---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: MySQL 历史投影重建与 Projector 故障（V2）

> 本页按 `templates/runbook.md` 编写。V2 中 MySQL 是历史/查询投影，不是交易状态权威；
> 重建投影必须从 Ledger 已提交事件/Snapshot 开始，不能反向覆盖 Ledger。具体命令、阈值和
> 校验工具待补。

## 症状

- MySQL Projector lag 增长、sequence gap、重放量上升；
- `projection_checkpoint` 停滞或与 Ledger 持久化 checkpoint 不一致；
- MySQL 历史表/投影表丢失、版本落后、重复写入；
- Projector 重启后旧实例仍在推进水位（epoch/fencing 问题）；
- 账户/订单/仓位查询返回旧版本，强一致查询与 Ledger 不一致。

## 影响

- 历史查询/报表/审计可能落后或缺失；
- 用户订单/账户/仓位查询可能读到旧投影（需判断是否强一致）；
- **不影响 Ledger 资金/仓位权威**；
- 若误把 MySQL 投影当权威，可能反向覆盖 Ledger/错误补偿，造成更大事故。

## 止血

1. 确认 Ledger 状态与持久化 checkpoint 正常；
2. 暂停受影响 Group 的 Projector/下游消费，避免旧水位/旧实例继续推进；
3. 标记 projectionEpoch/Projector 实例，禁止旧 Projector 推进 checkpoint；
4. 用户强一致查询切到 Ledger Query API；
5. 保留 failure 时的 eventId、ledgerShard/Group、ledgerIndex、eventOrdinal、checkpoint 证据；
6. **禁止**用 MySQL 投影回写 Ledger 或作为 Ledger 恢复来源。

## 根因定位

- 检查 Kafka Offset / MySQL 事务 / Ledger Projection Checkpoint 三类水位；
- 检查 eventId/`(ledgerGroupId, ledgerIndex, eventOrdinal)` 幂等；
- 检查 MySQL 事务是否先于 checkpoint 提交（协议要求先 MySQL 后 checkpoint）；
- 检查 sequence gap、epoch/fencing、Projector 重放；
- 检查 MySQL 表结构/唯一键/版本单调性；
- 检查是否有旧 Projector 在切换后继续推进水位。

## 恢复步骤

1. 选择 Ledger Group 的有效 Snapshot/Index 与连续事件范围；
2. 从指定 Ledger Snapshot/Index 重建投影（或按确认的连续事件补写）；
3. 在一个 MySQL 事务内写业务投影 + 幂等记录；
4. MySQL 提交成功后，向 Ledger Group 提交 `AdvanceMysqlProjectionCheckpoint`；
5. Ledger 校验 Group/epoch/单调/连续后才更新 checkpoint；
6. 若 step 2 成功、checkpoint 失败/崩溃，重启后重放，靠 MySQL 幂等去重；
7. 若 MySQL 写失败，绝不推进 checkpoint；停止并告警；
8. 恢复后校验 Ledger vs MySQL 投影（事件缺口、账户/订单/仓位版本差异）。

## 验证

- Projector checkpoint 连续、与 Ledger 持久化 checkpoint 一致；
- MySQL 投影无重复、无缺口、版本单调；
- 强一致查询与 Ledger 一致；
- 四类对账：Ledger 内部、Ledger vs MySQL、Matching vs Ledger、Ledger vs Wallet；
- 旧 Projector/旧 epoch 不能推进水位；
- 重放旧事件不覆盖新版本。

## 事后改进

- 明确投影重建、epoch/fencing、切换、回滚流程；
- 补齐 Projector lag/gap/重放/checkpoint 告警；
- 演练 MySQL 丢失、Projector 崩溃、checkpoint 推进失败、旧实例继续写；
- 评估 MySQL 分片/容量/主从/备份；
- 更新本 runbook 与 ADR-0011。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3.3–§3.4、§6.3、§21、§22.4、§25.2、§25.3、§29.1。
- 相关：ADR-0011；[data-architecture.md](../02-architecture/data-architecture.md)。
