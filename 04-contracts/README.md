---
status: draft
owner: TBD
updated: 2026-12-27
---

# 04 · 契约（Contracts）

接口、事件 schema、错误码的唯一文档。

## 待定义
- HTTP/WS API 列表（下单、撤单、查询、行情）
- 事件 envelope 与 payload schema（含版本）
- 错误码表（含可重试/不可重试）

## 约定
- 所有事件带 `eventId`、`seq`、`schemaVersion`、`timestamp`。
- 字段变更走版本化，不破坏既有消费者（deprecation 流程 TBD）。
- 事件源与账本/撮合状态机的对应关系写清楚。

示例草案见 [event-schema.md](event-schema.md)。
