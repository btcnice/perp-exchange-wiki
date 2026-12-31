---
status: draft
owner: TBD
updated: 2026-12-31
---

# 分布式事件与消息规范（P0-2）

> 来源：开发规范与约束汇总 §8A P0-2（工程规范升级建议，2026-12-31，待评审）。
> V2/2026-12-31 决议：目标 256 币对、256 Partition、一币对一分区已由 ADR-0014 确认
> （该建议稿编写时曾写「未确认」，以 ADR-0014 为准）。相关事件字段见
> [../04-contracts/event-schema.md](../04-contracts/event-schema.md)。

## 1. 事件 Envelope

至少包含：`eventId`、`eventType`、`schemaVersion`、`aggregateType`、`aggregateId`、`userId`、
`symbol`、`sequence`、`source`、`occurredAt`、`traceId`、`payload`（与现有 V2 envelope
`eventTime`/`sourceShard`/`sourceIndex` 等字段需对齐）。

## 2. 规则

- 事件全局唯一 `eventId`；
- 必须有 `schemaVersion`；
- 区分业务发生时间与系统接收时间；
- 明确业务主键/幂等键、分区 Key、顺序所属聚合对象；
- 字段只允许兼容性演进；
- 消费者必须支持重复事件；
- 失败有重试/死信/人工恢复；
- 生产者明确可靠性与发布确认语义；
- 事件至少一次 + 业务幂等，不宣称端到端 exactly-once。

## 3. 顺序

- 顺序是业务聚合维度的顺序，不是全局顺序：
  - `ledger.user-command` 按 `userId`；
  - `ledger.matching-command` 按 `symbol`；
  - `matching.execution-event` 按 `symbol`（Q30 建议；ADR-0018 draft）；
  - `ledger.user-event` 按 `userId`；
- 256 币对/256 Partition/一币对一分区（ADR-0014）；
- Kafka Offset、Raft Commit Index、Raft Applied Index、Business Apply Offset 含义不同，不能
  混用；
- 同一 symbol 顺序 ≠ 跨 symbol 顺序；同一 user Ledger 顺序 ≠ 全系统全局顺序。

## 4. 兼容与 Schema

- Schema Registry/兼容性规则、版本升级、废弃流程待定；
- `eventId` 确定性：Matching 已确定 `matchingGroupId+raftIndex+ordinal`（ADR-0016）；其他事件
  待定；
- 生产者/消费者兼容测试。

## 5. 验收

- 重复/乱序/重放/超时；
- 消费者幂等、死信/重试；
- Schema 兼容性测试；
- 水位关系验证；
- 256 分区一一映射与迁移屏障测试。

## 6. 待决策

- Envelope 最终字段与 Schema Registry；
- `schemaVersion` 兼容策略；
- 事件 ID 规则（Ledger/其他）；
- 业务发生时间/接收时间字段；
- 失败重试/死信/人工恢复流程；
- Q30 最终 Topic 决议。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P0-2、§10 第 19/26 条。
- 2026-12-31 架构决策记录（ADR-0014/0016）。
- 现有 Wiki：`04-contracts/event-schema.md`、`02-architecture/kafka-topics.md`。
