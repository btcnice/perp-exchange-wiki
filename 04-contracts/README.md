---
status: draft
owner: TBD
updated: 2026-12-27
---

# 04 · 契约（Contracts）

接口、事件 schema、错误码的唯一文档。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [event-schema.md](event-schema.md) | 订单/成交/K 线事件字段、envelope 草案、幂等与版本 | draft |
| [order-command.md](order-command.md) | 订单请求字段、Hedge Mode 语义、命令类型、撤单流程 | draft |
| [rest-and-websocket.md](rest-and-websocket.md) | 行情 REST、WebSocket 频道、订阅与初始化流程 | draft |
| [error-codes.md](error-codes.md) | 错误码/拒绝原因（尚未定义，整理错误类别） | draft |

## 现有约定

- 所有事件带 `eventId`、`seq`、`schemaVersion`、`timestamp`（现有草案）；
- 字段变更走版本化，不破坏既有消费者（deprecation 流程 TBD）；
- 数值使用字符串序列化十进制数，避免 JSON Number 浮点精度问题；
- 事件源与账本/撮合状态机的对应关系写清楚；
- 交易规则、订单/成交使用配置版本；
- 至少一次投递 + 业务幂等，不依赖 Kafka exactly-once。

## 待定义

- 事件 envelope 最终字段与 `seq`/`schemaVersion` 作用域；
- 事件 ID 确定性生成规则；
- 事件类型全集与 payload schema；
- 订单/账户私有 REST 与 WebSocket API；
- 错误码表（含可重试/不可重试）；
- 字段废弃/兼容流程；
- 下单/撤单命令流是否合并；
- 消息 key 与排序字段（`contract-trade`、`contract-settlement`）。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §4、§8、§9、§14、§25–§28。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-4、P1、§三、§四。
- 现有 Wiki：`04-contracts/event-schema.md`、本文件历史草案。
