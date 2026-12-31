---
status: deprecated
owner: TBD
updated: 2026-12-31
---

# REST API 设计规范

> **deprecated（2026-12-31）**：通用 REST 设计规范；当前 V2 REST/WS 契约以
> [rest-and-websocket.md](rest-and-websocket.md) 为准，本页保留历史。
> 来源：开发规范与约束汇总 §4.1–§4.3、§4.4（API 版本部分）。原文为历史规范，部分建议
> 已更新；历史内容非当前接口基线。

## 1. URI 与资源模型

- URI 层级用 `/`；URL 末尾不要 `/`（历史要求 301 到无 `/`；升级建议统一路由格式即可，不强制
  301，避免非幂等 POST 重定向丢失方法/请求体）；
- 字符串分隔优先 `-`，避免 `_`；URI 统一小写；不带文件扩展名（如 `.json`），格式用
  `Content-Type` 表达；
- 资源模型：Document（单对象，单数名词）、Collection（集合，复数）、Store（客户端管理的
  集合，复数）、Controller（动作，动词短语，放在末尾且不嵌套子资源）；
- CRUD 用 HTTP 方法（GET/PUT/POST/DELETE），不要把 `delete` 放进 URI；软删除用 Controller
  资源表达；
- Query 用于过滤/分页；复杂查询可用 `POST /resource/search`；
- 分页示例：`GET /users?pageSize=25&pageStartIndex=50`。

## 2. HTTP 方法、状态码与语义

- CRUD 使用 GET/PUT/POST/DELETE；动作型 Controller 放末尾且不嵌套子资源。
- 常用状态码：200 成功、201 创建、202 异步接受、204 无内容、301/303/304/307 重定向/缓存
  语义、302 不推荐、400 客户端一般错误、401 未认证、403 无权限、404 不存在、405 方法不支持
  （须返回 Allow）、406 媒体类型不可接受、409 冲突、412 前置条件失败、415 媒体类型不支持、
  500 服务端错误；
- 资源删除后 GET/HEAD 返回 404；
- 异步 Controller 用 202 + 状态查询地址（Location）；
- 升级建议：HTTP 状态码必须正确表达认证失败、权限不足、冲突；错误响应不得暴露 SQL、堆栈或
  内部服务信息。
- 部分域名/路径使用 API 版本前缀（`/v1/...`），资源版本用 ETag，不把资源版本放进 URI
  （见 [api-and-error-codes.md](api-and-error-codes.md)）。

## 3. Header、媒体类型与条件请求

- 常用 Header：Content-Type、Content-Length、Last-Modified、ETag、Location、Cache-Control/
  Expires/Date；
- Store 条件 PUT：用 If-Match/If-Unmodified-Since 防覆盖；版本不一致返回 412；第一次创建
  返回 201，冲突 409；
- GET 且 200 可缓存（Cache-Control: max-age）；必要时禁用缓存；
- JSON 作为主要 body 格式；body 只放资源信息，不混入传输状态；
- 错误响应统一格式，例如 `{"id":"...","description":"..."}`，多错误用 `elements` 数组
  （与统一响应体 `{code,msg,data}` 的协调见 [api-and-error-codes.md](api-and-error-codes.md)）；
- 客户端：支持字段选择/嵌入（`fields=...`、`embed=...`）、资源链接；OAuth 认证；CORS 优先
  于 JSONP；资源版本用 ETag，不把资源版本放进 URI。

## 4. 升级建议（待评审）

- 不强制尾斜杠 301，统一路由格式；
- 条件 PUT/ETag/If-Match 并发控制；
- 统一错误格式与状态码；
- 写接口补充幂等键（Idempotency-Key）；
- 认证/授权/API Key/签名/限流/敏感信息/CORS 见
  [../05-standards/rest-api-security.md](../05-standards/rest-api-security.md)；
- 现行 V2 交易/行情 REST 路径需与本文规范对齐。

## 5. 待决策

- 是否采用 `{code,msg,data}` 统一响应体；文件下载/流式/WebSocket 的 Envelope；
- API 版本前缀与资源版本（ETag）的边界；
- 尾斜杠与 POST 重定向策略；
- 分页协议（pageSize/pageStartIndex vs cursor/limit）；
- Controller 资源、软删除表达；
- 与 V2 REST（`/api/v1/...`）统一。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §4.1–§4.3、§4.4、§10 第 4 条。
- 现有 Wiki：`04-contracts/rest-and-websocket.md`、`04-contracts/api-and-error-codes.md`。
