---
status: approved
owner: lead
updated: 2027-01-01
requirement_status: Partially Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Requirements Index
---

# V1 需求 ID 索引

> 说明：V1 源文档只有 Liquidation Service 使用显式需求 ID；其余模块按 Markdown 标题和模块
> 定位，**未自行生成新需求 ID**。本页列出显式 ID 与章节定位，便于增量更新时去重。

## 1. 显式需求 ID（Liquidation Service，全部 Frozen）

| 需求 ID | 章节/主题 | 页面 |
|---|---|---|
| `LIQUIDATION-WORKFLOW-STATE-MACHINE-001` | 职责边界与工作流 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-TASK-UNIQUENESS-001` | 强平任务唯一性 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-CANDIDATE-INBOX-001` | 候选 Inbox | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-STATE-OWNERSHIP-001` | 状态归属 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-PERSISTENCE-MODEL-001` | LS 持久化模型 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-ID-GENERATION-001` | ID 体系 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-REQUEST-IDEMPOTENCY-001` | requestId 幂等 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-COMMAND-CHANNEL-001` | Ledger 命令通道 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-RESULT-CATEGORY-001` | Ledger 命令结果类别 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-AUTHORITATIVE-RECHECK-001` | Ledger 权威风险复核 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-MARK-PRICE-INGRESS-001` | Ledger Mark Price Ingress | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-CROSS-PRICE-SNAPSHOT-001` | Cross 多币对价格快照 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-CROSS-SNAPSHOT-VERSION-BINDING-001` | Cross 账户/仓位版本绑定 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-MARK-PRICE-FRESHNESS-VALIDATION-001` | Mark Price Freshness Validation | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-EXECUTION-PRICE-REVALIDATION-001` | Mark Price Admission 与执行前重新校验 | [liquidation-service.md](liquidation-service.md) |

> §7.16「强平创建消息协议」在源文档中无显式 ID，按章节定位；未自行补 ID。

## 2. 按标题定位的模块/章节

| 模块 | 章节 | 页面 |
|---|---|---|
| V1 系统范围与总体架构 | §1.1–§1.3 | [README.md](README.md) |
| 固定集群与分片 | §2.1 Matching / §2.2 Ledger / §2.3 风险服务分片 | [matching.md](matching.md)、[ledger.md](ledger.md)、[risk-engine.md](risk-engine.md) |
| Kafka Topic 与消息路由 | §3 | [README.md](README.md) |
| Matching | §4.1–§4.4 | [matching.md](matching.md) |
| Ledger | §5.1–§5.5 | [ledger.md](ledger.md) |
| Risk Engine | §6.1–§6.5 | [risk-engine.md](risk-engine.md) |
| Liquidation Service | §7.1–§7.16、§8.1–§8.3 | [liquidation-service.md](liquidation-service.md) |
| Market Data / WebSocket / Kline | §9.1–§9.3 | [market-data.md](market-data.md) |
| 明确不纳入 V1 | §10 | [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md) |
| 尚未冻结/待讨论 | §11.1–§11.3 | [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md) |
| 关键实现不变量 | §12 | [invariants.md](invariants.md) |
| 需求变更记录 | §13 | [version-history.md](version-history.md) |
| 文档维护规则 | §14 | [version-history.md](version-history.md) |

## 3. 状态

- 显式 ID：15 个，全部 Frozen。
- 无 ID 章节：按标题/模块定位；未新增 ID。
- Open Items：见 [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md)。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
