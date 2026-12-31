---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0010
---

# ADR-0010: V2 权威与数据平面：Ledger 实时权威、MySQL 历史投影、TDengine 行情时序、NATS 实时分发

> **状态说明**：V2 已由 ADR-0020 于 2026-12-31 冻结为下一阶段开发基线（Q33）；本 ADR 作为
> V2 权威/数据平面总方向随之 approved。V2 中已确认的子项另见 ADR-0011/0012/0013；
> Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 见 ADR-0014 至 ADR-0018（其中 ADR-0018 为 Q30 建议，仍
> draft）；NATS 不启用 JetStream 见 ADR-0019。目标规模已从 500 币对改为 256 币对
> （ADR-0014）。文中 open 项不因 V2 冻结而自动关闭。

## Context

架构基线 V1.1 以 MySQL 为资金权威、OMS 本地事务冻结、Kafka 连接 OMS/撮合/结算、Flink 计算
K 线、Redis 缓存、WebSocket Push 独立。评审意见 V1 与后续讨论指出：资金与仓位状态散落在
OMS/Settlement/MySQL 之间，历史查询与实时状态混用，行情链路的存储/分发表述也不完整。

V2.0 重构稿提出新的权威边界：

- Ledger 实时状态机统一管理资金、冻结/占用、订单状态、仓位、保证金、资金费结算和账本流水；
- OMS 只接收请求、生成 OrderIntent，不做最终资金冻结；Ledger 校验并冻结后才产生
  `ORDER_READY`，Matching 只消费已冻结订单；
- Matching 只决定成交事实；成交可靠进入 Ledger，由 Ledger 完成资金/仓位/订单结算；
- MySQL 定位为历史记录/查询投影；TDengine 承担行情 tick、K 线、资金费历史；NATS 承担实时
  行情与私有事件分发，WebSocket Push Node 从 NATS 订阅；
- Kafka 继续作为可持久化、可重放的业务事件总线；NATS 不替代 Kafka，也不成为资金权威。

## Options

- **方案 A（V2 重构方向）**：Ledger 实时状态机为唯一交易状态权威；MySQL 历史/查询投影；
  TDengine 行情时序；NATS 实时分发；Kafka 业务事实总线。
- **方案 B（V1.1）**：MySQL 作为资金权威；OMS/Settlement 分别写 MySQL；MySQL 同时承担当前
  状态与历史。该方案已被 V2 重构稿取代（见 ADR-0002/0003/0004/0006 的 deprecated 说明）。

## Decision

采用方案 A 的 V2 重构方向：

1. Ledger 是唯一交易状态权威，内部包含 Account、Reservation、Order、Position、Cross Pool、
   Ledger Entry、Funding State、Liquidation State、Idempotency 和 Outbox；
2. OMS 只做接入与请求编排，发送 `ledger.user-command`；Ledger 校验、冻结并通过
   `ledger.matching-command` 发往 Matching Gateway；Matching 只接受 Ledger 已批准的命令；
3. Matching 只产生 Trade/OrderLifecycle/Depth 事实；Trade 可靠进入 Ledger，由 Ledger 完成
   结算；Q30 的 `matching.execution-event` 仍为建议（ADR-0018 draft）；深度事件不进入 Ledger
   做资金结算；
4. MySQL 保存可查询、可审计的历史与投影；Projector 只消费 Ledger 已提交事件，不能反向
   覆盖 Ledger；强一致读走 Ledger Query API 或带版本判断的投影；
5. TDengine 保存行情 tick、K 线、资金费历史；NATS 负责实时行情/私有事件分发；Redis 只做
   可重建缓存；WebSocket Push Node 不直接访问撮合/Ledger 内存；
6. 事件至少一次 + 幂等；不承诺跨 Kafka、Raft、Ledger、MySQL、NATS 的端到端 exactly-once；
7. 成交结算的用户内顺序和跨用户原子性继续保持：同一用户事件在同一 Ledger 分片串行，不同
   用户可并行；买卖双方不做跨用户强原子事务，由 Posting/Coordinator/对账最终收敛；
8. V2 已由 ADR-0020 冻结；仍 open 的范围包括 Topic/Q30 最终决议、Ledger Group 数量与拓扑、
   持久化 fsync/group commit、Snapshot/RPO/RTO、MySQL 投影强一致要求、Kline 实现、容量
   SLO 等；NATS 不启用 JetStream 已由 ADR-0019 决定。

## Consequences

- V2 已冻结；仍需完成 P0 设计（Ledger WAL/Snapshot、投影 checkpoint、订单/资金流、Position
  多仓位、跨分片结算、行情/NATS/TDengine 协议）；
- 现有 ADR-0002/0003/0004/0006 的 MySQL 权威、OMS 冻结、Settlement 直写、Flink Kline 等
  设计标记为 deprecated，仅保留历史；
- V2 旧 `order.intent` / `order.cancel-intent` 与 `ledger.order-ready` /
  `ledger.cancel-ready` 分 Topic 设计，已由 ADR-0014/0015 的 `ledger.user-command` /
  `ledger.matching-command` 统一；ADR-0008 已 deprecated；
- 需要新增 Ledger 集群、MySQL Projector、TDengine、NATS、WebSocket Push 的监控、压测、故障
  演练和 Runbook；
- V2 §29 的 Ledger 持久化、Group 数量、MySQL 强一致、Kline 聚合、深度快照、清算参数、
  容量 SLO 等仍需在开发前确认（NATS JetStream 已由 ADR-0019 关闭；V2 冻结见 ADR-0020）。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1–§5、§6、§9–§13、§19–§23、§25、§30。
- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- 用户更新：2026-12-31（要求同步 V2 架构设计；V2 冻结为下一阶段开发基线，见 ADR-0020）。
- 相关：ADR-0002/0003/0004/0006/0008（deprecated）、ADR-0005、ADR-0007、ADR-0009、ADR-0014 至 ADR-0018。
