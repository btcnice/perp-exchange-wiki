---
status: deprecated
owner: TBD
updated: 2026-12-31
adr: ADR-0003
---

# ADR-0003: 订单/撮合一致性：Transactional Outbox、symbol 路由与每币对 JRaft

> **V2 状态：deprecated（2026-12-31）。** V2 中 OMS 只发 OrderIntent，由 Ledger 校验/冻结并
> 产生 OrderReady；Matching 只消费 Ledger 已批准命令。每 symbol 一个 Matching Raft Group、
> 事件可靠发布等方向保留，但本 ADR 的 OMS 本地冻结/Outbox 与 Settlement 设计由 V2 取代。
> 见 ADR-0010、ADR-0011；Q8/Q9 的既有决定仍见 ADR-0008（与 V2 Topic 划分存在冲突待确认）。

## Context

架构基线 V1.1 确认了 OMS → Kafka → JRaft 撮合链路的顺序与一致性边界。评审意见 V1
认可「顺序边界拆得对」「四个水位区分清楚」，但指出 Consumer/Leader 关系、下单/撤单
Topic 拆分、撮合事件 Outbox 与 Raft 的原子绑定仍未定义。本 ADR 只固化源文档明确确认的
部分，不替未决项做裁决。

## Options

- **方案 A（已确认）**：OMS 在用户 DB 本地事务中完成冻结/Counter/Reservation/Order/Outbox，
  提交后由 Outbox Publisher 异步发布 Kafka；订单按 symbol 稳定路由；每 symbol 一个 JRaft
  Group；状态机确定性 Apply；Kafka Offset 在业务 Apply 成功后提交。
- **方案 B（源文档明确不采用）**：OMS 在数据库事务里同步调用 Kafka 来冒充原子提交；
  使用 Kafka ACK 代表撮合成交成功；让 Follower/多个副本各自发布成交副作用。

## Decision

采用方案 A，具体包括：

1. OMS 的冻结、Reservation、Order、用户活动订单计数、Outbox 在同一用户 DB 分片的本地事务中
   完成；事务提交后才允许订单事件进入 Kafka。
2. 订单事件按 `symbol` 稳定路由到 Kafka Partition，再进入对应 symbol 的 Raft Group。
3. 每个 symbol 对应一个 JRaft Group，Leader 接收命令、多数派提交、所有副本按日志顺序 Apply；
   状态机结果必须确定性、可重放。
4. Kafka Consumer Offset 只在状态机 Apply 成功且 Business Apply 连续水位推进后提交；
   Settlement Offset 只在 DB 本地事务提交后提交。
5. 系统采用至少一次投递 + 业务幂等，不宣称端到端 exactly-once。
6. Business Apply Offset 按 `(topic, partition)` 维护并进入 Snapshot。

**后续决议**：2026-12-27 已由
[ADR-0008](ADR-0008-command-stream-and-order-partitions.md) 决定下单/撤单合并为同一命令流、
订单入口 256 分区，Q8/Q9 关闭。Matching Consumer 与 Raft Leader 的关系（Q10）、撮合事件
Outbox 的原子恢复（Q11）仍不在本 ADR 的批准范围内。

## Consequences

- 需要显式设计并验证 Matching Consumer 与 Raft Leader 生命周期绑定；
- 需要为 500 symbol 规划稳定的 symbol → partition 映射，不能随意扩分区后继续 hash 路由；
- 需要设计可恢复的撮合事件 Outbox，旧 Leader 发布必须能被 fencing，下游按 tradeId/eventId 幂等；
- 需要持久化业务 eventId/source offset，处理至少一次投递；
- 评审 P0-1/2/3/4、P1 的确定性 eventId/幂等状态清理仍是开发前置项。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.2–§1.3、§4.2–§4.3、§5.3、§6、§7、§13.2、§14、§19.1、「最终架构基线」已确认第 3–5 条。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P0-4、P1、§四。
