---
status: draft
owner: TBD
updated: 2026-12-31
---

# 架构重构稿 V2 · 开发实施顺序

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：V2 §28 给出的实施顺序。本页不是排期
> 承诺；V2 §29 的未决参数/协议仍需在开发前完成设计/ADR。

## 1. 推荐实施顺序（V2 §28）

1. **先冻结权威边界**：Ledger 的资金/订单/仓位状态机，MySQL 投影原则，事件版本和恢复策略；
2. **Ledger 最小闭环**：账户、Reservation、OrderIntent、OrderReady、幂等、WAL/Snapshot、
   查询 API；
3. **Matching 接入**：只消费 OrderReady；实现订单簿、撤单、Trade/Depth/Lifecycle durable
   event outbox；
4. **Trade Settlement**：Trade Fanout、Ledger Posting、双方幂等、部分成交、费用、仓位和
   Cross Pool；
5. **MySQL Projector**：事件归档、订单/成交/账本/仓位投影、checkpoint 和重放工具；
6. **风险输入和风险监控**：Position/Account/Reservation Event + Mark Price，增量计算与全量
   校验；
7. **Liquidation/Insurance/ADL**：先逐仓，再全仓 Case、梯度、保险基金和 ADL；
8. **Market Data**：Trade/Depth、Last/Ticker、Index/Mark/Funding；
9. **TDengine Kline**：Trade/Index/Mark 三类 Kline，迟到修正和历史 REST；
10. **NATS + WebSocket**：行情广播、私有频道、快照/补偿、背压；
11. **容量与故障演练**：先单用户正确性，再多 shard，再 256 symbol 和目标连接数压测。

## 2. 前置条件

- V2 已冻结（Q33，ADR-0020）；V2 §29 的 Ledger 核心决策（Group 数量/持久化/MySQL 投影/
  用户顺序/故障恢复）仍待补齐；
- Position B（ADR-0012）字段与 API 契约；
- Ledger Multi-Raft/Projection Checkpoint（ADR-0011）实现方案；
- Q8/Q9/Q31/Q32 方向已定（ADR-0014/0015）；Q30 `matching.execution-event` 最终 Topic 待定；
- Gateway ACK/Offset/fencing、Outbox 路线 A/B、多 Ledger Group 汇聚顺序、跨 Topic 业务屏障；
- 资金费率、复式记账、舍入、强平/ADL/保险基金参数（Q4/Q13/Q14/Q15）仍需补齐。

## 3. 与 V1.1 实施顺序的关系

- V1.1 的 `v1-implementation.md` 描述的是 MySQL 权威 + OMS 冻结 + 独立 Settlement + Flink
  Kline 的方案，已被 V2 取代；保留为历史。
- 评审意见 V1 的修正路线（`review-remediation.md`）仍有参考价值，但需按 V2 重新映射：
  - Q8/Q9/Q31/Q32 已由 ADR-0014/0015 记录；Q12 由 ADR-0009/0017 记录；
  - Matching 的 Q10、撮合 Outbox Q11 等需在 V2 语境下重新确认；
  - 复式记账/舍入/资金费率/容量等 P0 仍在 V2 §29 中。

## 4. 验收

V2 §27.4 测试清单、V2 §27.5 容量报告、评审意见 V1 的阶段 0/1/2 演练要求；
见 [../05-standards/testing-and-acceptance.md](../05-standards/testing-and-acceptance.md) 与
[../06-runbooks/fault-injection-drills.md](../06-runbooks/fault-injection-drills.md)。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §11、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §27、§28、§29、§30。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §20（历史）。
- 评审意见 V1：`contract_architecture_review_v1.md` §六。
