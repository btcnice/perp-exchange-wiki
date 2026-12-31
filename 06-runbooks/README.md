---
status: draft
owner: TBD
updated: 2026-12-31
---

# 06 · Runbooks

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：新增 Ledger Leader 故障切换、MySQL 历史投影重建、
> NATS/TDengine 故障等场景；MySQL 不再是资金权威，恢复必须以 Ledger WAL/Snapshot 为准。

| 文档 | 场景 | 状态 |
|---|---|---|
| [ledger-failover.md](ledger-failover.md) | V2 Ledger Leader 故障切换与恢复 | draft |
| [matching-leader-failover.md](matching-leader-failover.md) | 撮合 Leader 故障切换 | draft |
| [kafka-replay-and-offset.md](kafka-replay-and-offset.md) | Kafka 重放与 Offset/水位对齐 | draft |
| [settlement-crash-recovery.md](settlement-crash-recovery.md) | 结算/Posting 与 Projector 崩溃恢复 | draft |
| [mysql-failover.md](mysql-failover.md) | V2 MySQL 历史/投影库主从切换 | draft |
| [mysql-projection-rebuild.md](mysql-projection-rebuild.md) | MySQL 历史投影重建与 Projector 故障 | draft |
| [nats-and-tdengine-outage.md](nats-and-tdengine-outage.md) | NATS/TDengine/行情推送故障 | draft |
| [mark-price-unhealthy.md](mark-price-unhealthy.md) | Mark Price 不健康与强平暂停 | draft |
| [reconciliation.md](reconciliation.md) | 资金对账与差异处理（V2 四类） | draft |
| [redis-and-risk-state-rebuild.md](redis-and-risk-state-rebuild.md) | Redis 缓存与风险状态重建 | draft |
| [fault-injection-drills.md](fault-injection-drills.md) | 故障注入与演练清单 | draft |
| [security-incident.md](security-incident.md) | 安全事件应急与演练（API/账号/签名/提币/账本） | draft |

模板：[`../templates/runbook.md`](../templates/runbook.md)

每个 runbook 要写：症状、影响、止血、根因定位、恢复、验证、事后改进。
源文档只给出恢复原则，具体命令、阈值、审批和排期在演练前必须补齐；故障注入演练清单见
[fault-injection-drills.md](fault-injection-drills.md)。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §5.3、§10 第 13–17/27 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3、§6、§15、§21–§25、§27、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §15、§18.5、§30.2–§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P0-10、§五。
- 现有 Wiki：本文件历史待办。
