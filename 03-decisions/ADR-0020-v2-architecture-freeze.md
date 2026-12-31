---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0020
---

# ADR-0020: V2 架构冻结为下一阶段开发基线

## Context

V2 重构稿及 2026-12-31 的 Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 决议已明确核心架构方向，但 V2 源文档
自身标注「待业务决策冻结」。用户于 2026-12-31 决定将 V2 冻结为下一阶段开发基线（Q33）。
本 ADR 只冻结架构/权威边界与已决议事项；V2 §29、Q30 及 S1–S29 中未确认的参数、协议仍保持
open，不因本 ADR 自动变为 approved。

## Options

- **方案 A（采用）**：以 V2 作为下一阶段开发基线，同时保留 open 项清单；新开发必须符合已冻结
  的架构和 ADR。
- **方案 B（不采用）**：继续停留在 V1.1，或等待所有参数/协议拍板后再冻结。

## Decision

采用方案 A，V2 冻结为 next-stage 开发基线：

1. **Ledger**：唯一交易状态权威；账户、冻结/Reservation、订单、仓位、保证金、资金费、强平、
   Ledger Entry、幂等与 Outbox 由 Ledger 状态机管理；Ledger Multi-Raft/Projection Checkpoint
   按 ADR-0011；
2. **MySQL**：历史/查询投影/审计，非资金权威；Projector 只消费 Ledger 已提交事件；
3. **TDengine**：行情 tick/K 线/资金费历史等时序存储，非资金权威；
4. **NATS**：实时行情/事件分发，不启用 JetStream（ADR-0019）；持久化/重放由 Kafka/Raft
   WAL/Snapshot/TDengine 承担；
5. **Kafka**：可重放业务事件总线；顺序按业务聚合维度，不承诺全局顺序/端到端 exactly-once；
6. **Position B**：多独立仓位、positionId（ADR-0012）；
7. **交易模型**：保留 USDT 本位线性永续、Hedge Mode、Cross/Isolated（ADR-0013）；
8. **目标规模**：256 币对、256 个 Kafka Partition、一币对一分区（ADR-0014）；
9. **用户命令流**：下单/撤单统一 `ledger.user-command`，Key=`userId`（ADR-0014）；
10. **Matching Gateway**：Matching 输入统一 `ledger.matching-command`，Key=`symbol`
    （ADR-0015）；Consumer 不直接承担 JRaft Leader 角色；
11. **Matching 事件 Outbox**：Raft committed log 为撮合事实权威；事件 ID 与至少一次/幂等
    原则按 ADR-0016；
12. **用户顺序**：`userSequence` 只由 Ledger Apply 生成（ADR-0017）；
13. **旧 V1.1 设计**：ADR-0002/0003/0004/0006 保持 deprecated；ADR-0008 由 ADR-0014 取代并
    deprecated；
14. **开发依据**：已冻结的 ADR-0010 至 ADR-0020 与内容已对齐且状态为 approved 的架构文档可
    作为开发依据；状态为 draft 的文档/章节仍需评审。

### 保持 open 的事项

以下事项不在冻结范围内，仍按原 Q 编号/状态登记：

- Q30 `matching.execution-event` 最终 Topic；[ADR-0018](../03-decisions/ADR-0018-matching-execution-event.md)
  保持 draft；
- Matching Gateway 的 ACK 精确语义、Offset 提交时刻、租约/Fencing；
- Matching Outbox 路线 A 或 B、Snapshot/发布水位/故障注入协议；
- 跨 Topic 业务优先级/业务屏障/version fence；
- Ledger Multi-Raft Group 数量/拓扑、持久化 fsync/group commit、快照、RPO/RTO；
- 订单冻结、手续费预留、Wallet Service 边界；
- 撮合/结算双边一致性；
- Kline 实现（Flink vs Market Data 聚合）、TDengine/NATS 参数；
- 容量/SLO/可用区/跨地域 RPO/RTO；
- S1–S29 规范待拍板项（见 `09-open-questions/standards-open-items.md`）。

## Consequences

- Q33 由本 ADR 关闭；V2 总体 ADR-0010 更新为 approved，但 V2 §29 的未决项继续 open；
- `02-architecture/` 的核心 V2 文档（system-overview、ledger-cluster、matching-cluster、
  kafka-topics、settlement-service、data-architecture、market-data-and-push、
  deployment-and-ha）升级为 approved，可作为下一阶段开发基线；含未决内容的文档在文内保留
  open 标记，不将未确认参数写成已确认；
- `01-domain/`、`04-contracts/`、`05-standards/`、`06-runbooks/` 等仍按各自状态逐篇评审，
  不因 V2 冻结而自动 approved；
- V1.1 的 MySQL 权威/OMS 冻结/独立 Settlement/Flink Kline 等设计只作历史参考；
- 仍需为 open 项补 ADR/评审；任何新决定应更新对应 Q 状态并同步本文或新 ADR。

## 来源

- 用户决定：2026-12-31（Q33，V2 作为下一阶段开发基线）。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1–§5、§6、§9–§13、§19–§23、§25、§29–§30。
- 2026-12-31 决议：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §10（S1–S29）。
- ADR-0010 至 ADR-0019。
