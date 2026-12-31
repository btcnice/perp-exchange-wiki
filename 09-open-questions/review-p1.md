---
status: draft
owner: TBD
updated: 2026-12-31
---

# 评审意见 V1 · P1 问题清单

> 评审 P1 是「还需要尽快补的设计」。以下逐项登记，不做裁决。
> **V2 更新**：Q17（Position 唯一键）已由 Position B/ADR-0012 关闭；Q18 由 V2 Ledger 账户
> 模型取代；Q21 由 V2 Ledger 唯一写状态解决；Q19/Q20/Q22 等仍 open。V2 §29 另有 30 项待确认
> 见 [v2-open-items.md](v2-open-items.md)。

## 1. 事件 ID 必须可复现

`tradeId` / `eventId` 如果在 `onApply` 里用 UUID/当前时间生成，主备会不一致；应由
`symbol + raftIndex + 子序号` 确定性生成，或由上游确定性分配。

- 相关：Q22；[determinism-and-precision.md](../05-standards/determinism-and-precision.md)。

## 2. `contract_position` 唯一键与 `margin_mode`

当前唯一键是 `(user_id, symbol, position_side)`，但表中有 `margin_mode`；需明确同一用户同一
symbol/side 能否同时存在 Cross 和 Isolated。若不允许，必须在业务规则和状态机里禁止切换冲突，
而不是只靠唯一键。

- 相关：Q17；[accounts-and-settlement.md](../01-domain/accounts-and-settlement.md)。

## 3. `cross_margin_account` 的冗余字段

`cross_balance` / `order_margin_used` / `position_im_used` 若与
`contract_account` / `reservation` 同时维护，必须有强不变量和事务保证，否则会变成第二份资金
真相；建议能推导的字段尽量由 ledger 汇总或定期校验。

- 相关：Q18；[accounts-and-settlement.md](../01-domain/accounts-and-settlement.md)。

## 4. 幂等/去重状态清理

状态机里的 eventId 去重集合、`trade_settlement_record`、outbox 表会无限增长；必须定义保留
窗口、快照后裁剪、按业务水位清理的规则，否则 500 Group / 1 亿用户下会撑爆内存和数据库。

- 相关：Q19；[ledger.md](../01-domain/ledger.md)、
  [data-architecture.md](../02-architecture/data-architecture.md)。

## 5. 用户 200 笔挂单计数

撤单确认、成交、强平、ADL、重复事件都可能改变计数；必须由唯一事件源/幂等键更新并定期对账，
不能让多个 Consumer 各自加减。

- 相关：Q20；[orders-and-matching.md](../01-domain/orders-and-matching.md)。

## 6. OMS 订单结果、结算、风控、强平并发写同一用户库

要么统一成单一写者（推荐按 userId 的用户事件流），要么严格定义锁顺序、版本校验和重试，
不能各自开事务随机更新账户/仓位。

- 相关：Q21；[settlement-service.md](../02-architecture/settlement-service.md)。

## 7. 其他评审 §四 列出的补充项（摘要）

- Kafka：合并 NEW/CANCEL；500 symbol 至少 512/1024 分区或每币对独立路由；明确 Matching
  Gateway vs Leader-only；offset 恢复、Rebalance、fencing、重复消费；`contract-trade` /
  `contract-settlement` key 与 fan-out 顺序；Outbox 多 Publisher aggregate 有序性；幂等表
  留存与清理；Kafka 多 AZ、retention、DR、压测；
- JRaft/撮合：存储引擎选型、500 Group 部署容量、Leader 分布、Snapshot/InstallSnapshot、
  事件 Outbox 原子恢复、Leader 切换发布 fencing、幂等状态清理、BigDecimal/稳定排序/无外部
  时间随机数、撮合性能；
- MySQL/结算：单用户写路径（用户级串行/并行顺序已由 ADR-0009 决议，单一写者仍待）、
  半同步 RPO/GTID/旧主隔离、虚拟分片迁移、
  账户/仓位/ledger/outbox 事务大小/索引/归档、连接池预算/热点用户；
- 风控/清算：风险事件顺序与版本、Mark fan-out、风险计算 SLO、Liquidation Case 去重/
  租约/fencing、ADL 全局候选/执行价格/剩余损失、保险基金账本/跨分片资金流；
- 可观测性与运维：SLO/RTO/RPO、端到端压测报告、故障注入、压测场景、多 AZ/DR/备份恢复/
  数据归档、告警。

## 来源

- 评审意见 V1：`contract_architecture_review_v1.md` §一 P1、§四。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §14–§25、§29（V2 进展）。
