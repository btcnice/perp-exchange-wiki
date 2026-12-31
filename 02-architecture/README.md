---
status: draft
owner: TBD
updated: 2026-12-31
---

# 02 · 架构（Architecture）

> **V2 + 2026-12-31 决议（V2 已冻结，ADR-0020）**：目标 256 币对/256 Partition 一币对一分区（ADR-0014）；
> Ledger 是唯一交易状态权威；OMS 只发 `ledger.user-command`；Ledger→Matching 统一
> `ledger.matching-command`；Matching Gateway 路由；MySQL 是历史/查询投影；TDengine 是行情
> 时序；NATS 是实时分发；Kafka 是可重放业务事件总线。总体见 ADR-0010；Ledger Multi-Raft/
> Projection Checkpoint 见 ADR-0011，Position B 见 ADR-0012。
> V2 §29 的未决参数/协议仍 open，不能把未确认内容当作已批准参数。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [system-overview.md](system-overview.md) | V2 总链路、服务边界、数据权威、部署域 | approved |
| [ledger-cluster.md](ledger-cluster.md) | Ledger 状态机、Multi-Raft、命令、Projection Checkpoint、WAL/Snapshot | approved |
| [matching-cluster.md](matching-cluster.md) | Matching 输入/输出、Matching Gateway、四水位、Outbox | approved |
| [kafka-topics.md](kafka-topics.md) | V2/2026-12-31 Topic、256 分区一币对一分区、顺序、Offset | approved |
| [settlement-service.md](settlement-service.md) | V2 结算职责收敛到 Ledger、Trade Posting、Coordinator | approved |
| [data-architecture.md](data-architecture.md) | MySQL 历史/投影、TDengine、Redis、数据保留 | approved |
| [market-data-and-push.md](market-data-and-push.md) | Market Data、TDengine Kline、NATS、WebSocket Push | approved |
| [deployment-and-ha.md](deployment-and-ha.md) | Ledger/Matching/Kafka/MySQL/TDengine/NATS 部署与故障恢复 | approved |
| [security-control-plane.md](security-control-plane.md) | 安全控制平面建议（五域/六防线/权限/监控） | draft |

## 1. 核心原则（V2 §1.3）

- **Ledger 是唯一交易状态权威**：资金、冻结、Reservation、订单状态、仓位、保证金、资金费、
  账本流水由 Ledger 决定；MySQL/Redis/TDengine/NATS 都不能成为第二套权威；
- **撮合只决定成交事实**：Matching 维护订单簿和成交顺序，不直接改资金/仓位；
- **冻结先于撮合**：Ledger 确认冻结和订单可执行后才发 `ledger.matching-command`；
- **成交后结算由 Ledger 执行**：Trade 可靠进入 Ledger，Ledger Apply 后产生资金/仓位/订单变化；
- **历史投影不反向写权威状态**：MySQL Projector 只消费 Ledger/Matching 事实；
- **事件至少一次 + 幂等**：不承诺跨 Kafka、Raft、Ledger、MySQL、NATS 的端到端 exactly-once；
- **用户内顺序优先**：同一用户跨币对共享 Cross Pool，由同一 Ledger 分片/用户序列串行；
- **市场数据和账务数据分域**：NATS 低延迟 fan-out；Kafka/持久化日志负责可重放业务事实；
  TDengine 保存时序历史；
- **行情不健康不得触发错误强平**：Mark 必须有版本、新鲜度和来源健康状态；
- **所有容量指标必须压测**：1 亿用户、256 币对是目标规模，不可直接换算 TPS/机器数。

## 2. 高可用（V2）

- Ledger：固定数量 JRaft Groups（Multi-Raft），quorum commit + Snapshot；
- Matching：每 symbol 一个 JRaft Group，quorum commit + Snapshot；
- Kafka：高可用分区 + 足够保留时间；
- MySQL：历史/查询投影，需主从/备份/Projector 恢复；
- TDengine：行情时序存储，需 WAL/replica/backup；
- NATS：实时分发；Core NATS，不启用 JetStream（ADR-0019）；
- Redis：可重建缓存；
- WebSocket Push：多节点，连接归属具体节点。

## 3. 可观测性

Ledger/ Matching / Kafka / MySQL Projector / TDengine / NATS / WebSocket 的水位、延迟、队列、
复制、重放、慢消费者、对账差异；全链路 trace + 审计日志（不含凭据）。详见
[../05-standards/observability.md](../05-standards/observability.md)。

## 4. 待决策

- Q30 `matching.execution-event` 最终 Topic 决议；
- 多 OMS 入口排序、Gateway ACK/Offset/fencing、多 Ledger Group 汇聚顺序；
- Ledger Group 数量/拓扑/持久化 fsync/Snapshot/备份/RPO/RTO；
- MySQL 历史投影强一致/Projector 重放；
- TDengine/NATS 的版本/部署/HA/保留；
- Kline 聚合实现（Flink vs Market Data）；
- 容量/SLO/多 AZ/DR；
- V2 §29 其他开放项。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §5.3、§10 第 16/27/28 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1–§6、§9–§13、§19–§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1–§3、§5–§9、§13–§17、§21–§30（历史背景）。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§一、§四、§五。
- 相关 ADR：ADR-0010、ADR-0011、ADR-0012、ADR-0013、ADR-0014、ADR-0015、ADR-0016、ADR-0017、ADR-0018、ADR-0019、ADR-0020。
