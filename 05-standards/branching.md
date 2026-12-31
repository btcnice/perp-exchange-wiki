---
status: draft
owner: TBD
updated: 2026-12-31
---

# 分支与版本管理

> 来源：开发规范与约束汇总 §3、§10 第 2 条。原文为历史约定；当前仓库只有 `main` 分支，
> 两者存在冲突，需 ADR 决定。所有内容 draft。

## 1. 历史约定

- 保留 `master` 与 `test` 两个主要分支；
- 新功能/bug/patch 从 `master` 拉分支：
  - 新功能：`features/xxxx`；
  - 紧急 bug：`fix/xxxx`；
  - 紧急补丁：`patch/xxx`；
- 新功能完成 → 合并到 `test` 交测试 → 测试通过 → 把功能分支合并到 `master`（不要把 `test`
  直接合并到 `master`）→ 发布生产；
- 多人开发同一期功能共用一条 feature 分支。

## 2. 与当前仓库冲突

- 当前 `perp-exchange-wiki` 使用 `main` 单分支（GitHub 默认）；原文要求 `master` + `test`；
- 需 ADR 决定采用哪种模型，不能默认继承历史流程。

## 3. 升级建议（待评审）

- 以 `main` 为受保护主分支；
- 每个功能/修复使用独立分支（`feature/*`、`fix/*`、`hotfix/*`），通过 PR 合并；
- 保护分支禁止直推；PR 必须通过编译、测试、静态扫描、Code Review；
- 发布用标签（tag）和部署审批；
- 是否需要 `release` 分支按发布节奏再定。

## 4. 待决策

- 分支模型：历史 `master + test` vs `main` + PR/trunk-based；
- 分支命名、保护规则、合并策略；
- 发布分支/tag/部署审批；
- 与 CI/CD 规范（`ci-cd-security.md`）的衔接。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §3、§10 第 2 条。
- 当前仓库事实：`.git` 当前分支为 `main`。
