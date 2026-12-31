---
status: draft
owner: TBD
updated: 2026-12-31
---

# BOSS 后台分页查询规范

> 来源：开发规范与约束汇总 §6、§10 第 10 条。原文使用旧 `DataGridPager` 等类型；升级建议
> 只保留分页语义，新项目重新定义统一 DTO/分页协议。所有内容 draft。

## 1. 适用范围

各微服务应用提供给 BOSS 后台的分页查询接口。

## 2. 历史做法

1. 在各微服务应用的 `admin/controller` 实现分页方法；
2. 方法注解 `@RequestMapping` 或 `@PostMapping`；
3. 入参 `@RequestBody DataGridPager pager`（必传）；可按需加 `@RequestParam(required=false)`
   查询条件；带查询对象时用 `DataGridPager<T>`；
4. 取 `PageInfo pageInfo = pager.toPageInfo()`；查询后返回
   `ResponseResult<DataGridPagerResult<T>>`，使用
   `ResultUtils.success(new DataGridPagerResult<>(...))`；
5. 同时在 Admin Feign Client 定义对应接口（消费端不要自己写 Client）。

> 原文使用旧框架类型 `cc.newex.commons.support.model.DataGridPager` /
> `DataGridPagerResult` / `PageInfo`；不得直接照搬到新项目。

## 3. 升级建议（待评审）

- 只保留分页语义，不绑定旧框架类型；新项目定义统一 DTO/分页协议；
- 统一分页参数（pageSize/pageStartIndex 或 cursor/limit）与排序、过滤规则；
- 统一响应结构（与 `api-and-error-codes.md` 协调）；
- 生成/维护 Admin Feign Client；消费端不重复实现 Client；
- 分页查询的索引、最大 pageSize、超时、审计与权限校验。

## 4. 待决策

- 新分页 DTO 与响应结构；
- 是否沿用 `DataGridPager`；
- BOSS 后台查询权限/审计/敏感字段脱敏；
- 与 [rest-api.md](rest-api.md)、[api-and-error-codes.md](api-and-error-codes.md) 的衔接。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §6、§10 第 10 条。
