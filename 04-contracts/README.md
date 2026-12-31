---
status: draft
owner: TBD
updated: 2026-12-31
---

# 04 · 契约（Contracts）

接口、事件 schema、错误码的唯一文档。

> **2026-12-31 决议**：V2 已由 ADR-0020 冻结；目标 256 币对/256 Partition 一币对一分区；
> OMS→Ledger 统一 `ledger.user-command`；Ledger→Matching 统一 `ledger.matching-command`；
> Matching Gateway；Q30 建议 `matching.execution-event`（ADR-0018 draft）。合同、字段、错误码
> 仍按各自状态评审/冻结。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [event-schema.md](event-schema.md) | V2 envelope、`ledger.user-command`、`ledger.matching-command`、执行事件/Posting、Depth、Kline、幂等键 | draft |
| [order-command.md](order-command.md) | 订单请求字段、Hedge 语义、命令流、API 路径 | draft |
| [rest-and-websocket.md](rest-and-websocket.md) | V2 交易/行情 REST、WS 频道、NATS Subject、重连/cursor | draft |
| [rest-api.md](rest-api.md) | REST 设计：URI/资源/HTTP 状态码/Header/条件请求（历史） | deprecated |
| [api-and-error-codes.md](api-and-error-codes.md) | API 版本、统一响应、错误码分段冲突 | draft |
| [boss-admin-pagination.md](boss-admin-pagination.md) | BOSS 后台分页查询规范（历史+新 DTO 建议） | draft |
| [error-codes.md](error-codes.md) | 错误码/拒绝原因（尚未定义，整理错误类别；历史） | deprecated |

> 去重决定（2026-12-31）：`rest-api.md`、`error-codes.md` 标 deprecated（保留历史）；当前分别
> 以 `rest-and-websocket.md`、`api-and-error-codes.md` 为准。

## 现有约定

- 统一事件 envelope 带 eventId、eventType、schemaVersion、aggregate、source/sourceShard/
  sourceIndex、eventTime、traceId、payload（V2 §19.2）；
- 价格/数量/费率/金额使用十进制字符串；时间戳标明单位；
- 字段变更走版本化，不破坏既有消费者（deprecation 流程 TBD）；
- 交易规则/订单/成交使用配置版本；
- 至少一次投递 + 业务幂等，不依赖 Kafka exactly-once；
- Ledger 事件需要 ledgerShardId/ledgerGroupId、ledgerIndex、aggregateVersion 等版本/位点字段；
- NATS Subject 与 Kafka Topic 是不同语义层，不能互相替代。

## 待定义

- Q30 `matching.execution-event` 最终 Topic 决议；
- 多 OMS 入口排序、Gateway ACK/Offset/fencing、多 Ledger Group 汇聚顺序；
- 事件 envelope 最终字段与版本兼容；
- Ledger/其他事件 ID 的最终规则（Matching 已确定 eventId 公式）；
- 事件类型全集与 payload schema；
- 订单/账户私有 REST 与 WebSocket API；
- 错误码表（含可重试/不可重试）；
- 字段废弃/兼容流程；
- NATS 无 JetStream 下的私有事件重放由 Kafka/TDengine 等持久化层承担（ADR-0019）。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §4、§5、§10 第 4/5/6 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§7、§8、§9、§12、§15、§19、§20、§24、§25。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §4、§8、§9、§14、§25–§28（历史参考）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§三、§四。
