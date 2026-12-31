---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: MySQL 历史/投影库主从切换（V2）

> 本页按 `templates/runbook.md` 编写。**V2 中 MySQL 是历史/查询投影，不是资金/仓位
> 权威**；主从切换不得反向改写 Ledger。MySQL 主从/半同步/GTID 的原则仍可参考 V1.1，
> 但 RPO/RTO、物理分片和投影恢复需按 V2 重新设计。半同步不等于严格 RPO=0。

## 症状

- MySQL 主库不可用/复制中断/半同步退化；
- 从库延迟/不一致、旧主仍可写（双主风险）；
- Projector 写入失败、lag 增长、checkpoint 停滞；
- 用户历史查询返回旧版本/缺失；
- Ledger 资金/仓位仍正常，但 MySQL 投影落后。

## 影响

- 历史查询、报表、审计可能受影响；
- 不影响 Ledger 资金/仓位权威；
- 旧主继续写入会造成投影分叉，但不应影响 Ledger；
- Projector 恢复需要从 Ledger checkpoint 重放，不能把 MySQL 当权威恢复 Ledger。

## 止血

1. 确认 Ledger 资金/仓位/订单权威正常；
2. 隔离旧主，阻止双主写入；
3. 暂停受影响 Projector，避免旧水位/旧实例推进；
4. 用户强一致查询切到 Ledger Query API；
5. 保留 GTID、事务日志、Projection Checkpoint、eventId/ledgerIndex 证据；
6. **禁止**用 MySQL 历史数据反向覆盖 Ledger 状态。

## 根因定位

- 检查 MySQL 主从复制/GTID/半同步退化/磁盘/网络/连接池；
- 检查 Projector lag/sequence gap/checkpoint；
- 检查 MySQL 事务是否先于 checkpoint 提交；
- 检查旧主/旧 Projector 是否仍写；
- 检查投影表唯一键/版本单调/幂等；
- 检查 MySQL 分片/容量/主从拓扑。

## 恢复步骤

1. 确认应保留事务与 GTID；
2. 确认新主包含应保留事务（RPO 需业务确认）；
3. 旧主隔离与 fencing；
4. 应用/Projector 连接切换到新主，连接池恢复；
5. Projector 从 Ledger 持久化 checkpoint 之后重放/补写；MySQL 事务先提交，再推进
   `AdvanceMysqlProjectionCheckpoint`；
6. 对 Ledger vs MySQL 投影、订单/账户/仓位版本、四类对账做检查；
7. 恢复历史查询/报表，逐步放量；
8. 若投影丢失，按 [mysql-projection-rebuild.md](mysql-projection-rebuild.md) 重建。

## 验证

- 新主可写、复制正常；旧主不能写；
- Ledger 权威状态未变；
- Projector checkpoint 连续、投影无缺口/重复；
- 强一致性查询走 Ledger 正常；
- 历史查询恢复；
- 记录实际 RTO/RPO 与数据丢失量；
- 旧 Projector/旧 epoch 不能推进。

## 事后改进

- 明确 MySQL 历史/投影的 RTO/RPO、主从/多 AZ/DR；
- 补齐 GTID/旧主隔离/连接池/主从切换演练；
- 补 Projector 重建/切换/checkpoint 演练；
- 评估 MySQL 分片/容量/连接池；
- 更新 runbook 与 V2 §29 待决项。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3、§6.3、§21、§22.4、§25.3、§29.1、§29.6。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §15.5、§30.2（历史原则）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-10、P1、§五。
