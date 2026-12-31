---
status: draft
owner: TBD
updated: 2026-12-31
---

# 04 · 契约（Contracts）

接口、事件 schema、错误码的唯一文档。

> **V2 架构（2026-12-31 同步，待冻结）**：V2 的 Kafka Topic（`order.intent`、
> `ledger.order-ready`、`matching.trade` 等）、NATS Subject、REST/WS 协议已进入本目录。
> Topic 划分与 Q8 决议冲突见 Q31/Q32；合同、字段、错误码仍需冻结。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [event-schema.md](event-schema.md) | V2 envelope、OrderIntent/OrderReady、Trade/Posting、Depth、Kline、幂等键 | draft |
| [order-command.md](order-command.md) | 订单请求字段、Hedge 语义、OrderIntent/CancelIntent、API 路径 | draft |
| [rest-and-websocket.md](rest-and-websocket.md) | V2 交易/行情 REST、WS 频道、NATS Subject、重连/cursor | draft |
| [error-codes.md](error-codes.md) | 错误码/拒绝原因（尚未定义，整理错误类别） | draft |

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

- V2 是否冻结（Q33）；
- Kafka Topic 划分与 Q8/Q31/Q32；
- 事件 envelope 最终字段与版本兼容；
- 事件 ID 确定性生成；
- 事件类型全集与 payload schema；
- 订单/账户私有 REST 与 WebSocket API；
- 错误码表（含可重试/不可重试）；
- 字段废弃/兼容流程；
- `matching.trade` / `contract-settlement` 的 key 与 fan-out；
- NATS Core/JetStream 与私有事件重放。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§7、§8、§9、§12、§15、§19、§20、§24、§25。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §4、§8、§9、§14、§25–§28（历史参考）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§三、§四。
