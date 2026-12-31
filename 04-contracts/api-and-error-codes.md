---
status: draft
owner: TBD
updated: 2026-12-31
---

# API 版本、统一响应与业务错误码

> **当前 API/错误码标准**；[error-codes.md](error-codes.md) 已 deprecated（保留错误类别/历史）。
> 来源：开发规范与约束汇总 §4.4、§5、§10 第 4/5 条。原文各业务域都使用 `1000~9999`
> 会冲突；需重新划分并记录 ADR。

## 1. API 版本

- REST API 版本前缀格式：`/{version}/path/`（如 `/v1/...`、`/v2/...`）；
- 资源版本用 ETag/If-Match，不把资源版本放进 URI；
- 需区分「API 版本（路径）」与「资源版本（ETag）」；不能因原文冲突而混用。

## 2. API 类别

- 前后端交互 API；
- 开放 API（Open API）+ 多语言 SDK；
- 内部 API / BOSS 后台 API / 行情 API（按实际制定）。

## 3. 统一响应（历史规范）

```json
{ "code": 0, "msg": "", "data": {} }
```

- `0` 正常，其他异常；`msg` 为异常提示；
- 错误码：`0` 成功，`1` 系统错误，`1000` 以内保留/HTTP 状态码占用；业务域历史写
  `1000~9999`。

## 4. 历史业务域（冲突）

历史列出：Spot、Futures、Users、Asset、Market、Margin、Support、Matching、Scheduler、Inner、
BOSS、C2C、Other；**所有域都用同一段 `1000~9999` 会冲突**。新项目需按域重新划分并记录 ADR。

## 5. 升级建议（待评审）

- 统一响应体 `{code,msg,data}` 不强制用于文件下载/流式/WebSocket；它们各自有 Envelope；
- HTTP 状态码必须正确表达认证失败、权限不足、冲突；
- 业务错误码提供稳定定义（域、分类、可重试性、版本）；
- 所有写接口补充幂等键；
- 错误响应不得暴露 SQL、堆栈或内部服务；
- 错误码分段方案需 ADR：按域分配唯一区间，或采用错误码分类体系；
- 与 [event-schema.md](event-schema.md) 的事件/错误事件对齐。

## 6. 待决策

- 错误码分段（按域唯一区间 vs 分类）与是否保留 1000~9999；
- `{code,msg,data}` 的适用范围；
- 错误响应格式（`id/description/elements` vs `{code,msg,data}`）的统一；
- 开放 API/内部 API/BOSS 的错误码策略；
- 可重试/不可重试分类；
- 错误码版本兼容/废弃。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §4.4、§5、§10 第 4/5 条。
- 现有 Wiki：`04-contracts/error-codes.md`、`04-contracts/event-schema.md`。
