---
status: draft
owner: TBD
updated: 2026-12-31
---

# 数据库与账务一致性规范（P0-5）

> 来源：开发规范与约束汇总 §8A P0-5（工程规范升级建议，2026-12-31，待评审）。
> 权威边界以 V2/ADR-0010/0011 为准；现有数据架构见
> `02-architecture/data-architecture.md`。

## 1. 权威边界

- Ledger Raft 状态机 = 活跃账户/订单/仓位/资金状态（权威）；
- Ledger WAL/Snapshot = 权威持久化；
- MySQL = 历史/查询投影/审计（非权威）；
- Redis = 缓存/实时查询辅助（非权威）；
- TDengine = 时序行情（非权威）；
- Kafka = 可靠事件传递/重放（事件事实按领域定义）；
- NATS = 实时分发（非权威；不启用 JetStream，ADR-0019）。

## 2. 一致性与恢复

- 明确哪些查询可走缓存、哪些必须访问 Ledger；
- Projection 延迟处理与断点恢复；
- Snapshot 完整性验证；
- WAL 保留/清理；
- 数据修复审批；
- 对账失败处置；
- 强一致读取 Ledger Query API 或带版本判断的投影。

## 3. 禁止项

- **严禁直接修改生产 Ledger 投影表来修复资金**；资金修复只能通过受审计、受授权的补偿业务
  事件完成；
- MySQL 投影不能回写 Ledger；
- Redis/TDengine/NATS 不能成为资金/仓位第二权威。

## 4. 验收

- Ledger vs MySQL / Matching vs Ledger / Ledger vs Wallet 对账；
- Projection 重放/重建/checkpoint；
- WAL/Snapshot 恢复演练；
- 缓存故障重建；
- 直接改投影的流程/权限阻断。

## 5. 待决策

- Projection 延迟 SLA、强一致查询边界；
- Snapshot/WAL 保留/清理/备份；
- 数据修复审批/补偿流程；
- 缓存/投影故障降级；
- 与 `06-runbooks/mysql-projection-rebuild.md` 对齐。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P0-5、§10 第 22 条。
- 相关：V2 §3/§21/§22、ADR-0011、`02-architecture/data-architecture.md`。
