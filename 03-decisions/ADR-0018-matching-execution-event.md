---
status: draft
owner: lead
updated: 2026-12-31
adr: ADR-0018
---

# ADR-0018: Q30 建议：Trade 与 OrderLifecycle 合并为 `matching.execution-event`

## Context

Q30：如果 `matching.trade` 与 `matching.order-lifecycle` 分属两个 Topic，即使 Key 都是
symbol，Kafka 也不能保证两个 Topic 间的先后顺序；同一次撮合可能产生 Trade、Maker 部分成交、
Taker 完全成交，消费者可能先收到订单终态再收到 Trade。

2026-12-31 架构决策记录建议：将需要保持同一撮合顺序的成交和订单生命周期事实合并到
`matching.execution-event`（Key=`symbol`，eventType=TRADE/ORDER_LIFECYCLE）；`matching.depth`
保持独立，仅服务行情，不进入 Ledger 结算。该记录同时标注 Q30 为「建议方案；需纳入最终 Topic
决议」。

## Options

- **方案 A（建议）**：统一 `matching.execution-event`，Key=symbol；Trade/OrderLifecycle 同一
  有序流；Depth 独立。
- **方案 B（现状）**：Trade 与 OrderLifecycle 分 Topic，依赖下游顺序/补偿。

## Decision

本 ADR 记录建议，保持 **draft**：建议采用方案 A 的 `matching.execution-event`；最终是否
合并、Topic 名称和字段需在 Topic 设计评审中确认。无论采用哪种方案，Ledger 结算都不得根据
Depth 推断成交。

消息建议包含：eventId、symbol、symbolSequence、eventType、raftIndex、ordinal、tradeId/
orderId、订单版本/成交数量等业务字段；Depth 独立 `matching.depth`。

## Consequences

- 若 Q30 确认，`matching.trade` / `matching.order-lifecycle` 的职责迁移到统一执行事实流；
- Ledger Fanout/Ingest 与 Market Data 消费同一有序执行事件流；
- 下游需要 eventId/symbolSequence/ordinal 幂等；
- Q11 的 eventId 规则（ADR-0016）和 Q10 的 Gateway 输入（ADR-0015）需与 Q30 一起冻结；
- 需要更新 Kafka Topic、事件 Schema、Market Data、Ledger Ingest 和测试。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §7、§9、§11.5、§12、§14。
- 用户更新：2026-12-31。
- 相关：ADR-0015、ADR-0016。
