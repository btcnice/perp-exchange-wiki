---
status: draft
owner: lead
updated: 2026-12-31
---

# 07 · Roadmap

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：V2 §28 的实施顺序见
> [v2-implementation.md](v2-implementation.md)。V1.1 的 `v1-implementation.md` 保留为历史；
> V2 已由 ADR-0020 冻结，可进入开发准备；§29 未决项仍需先完成设计/ADR。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [v2-implementation.md](v2-implementation.md) | V2 重构稿的 11 步实施顺序与前置条件 | draft |
| [v1-implementation.md](v1-implementation.md) | 架构基线 V1.1 的 V1 实施顺序（历史） | draft |
| [review-remediation.md](review-remediation.md) | 评审意见 V1 的修正路线（阶段 0/1/2） | draft |
| [README.md](README.md) | 里程碑草案 | draft |

## Milestones（草案）

以下 M0–M5 沿用现有 Wiki 草案，尚未由两份源文档确认；架构基线 V1.1 的 V1 实施顺序与
评审的修正路线已在上面两份文档中整理。

| 里程碑 | 目标 | 验收 |
|---|---|---|
| M0 文档 | Charter + 领域文档 + 架构 + ADR | 文档 approved，关键问题已拍板 |
| M1 单市场 vertical slice | 下单→撮合→结算→查询（单机） | 端到端测试通过，状态可回放 |
| M2 持久化与回放 | WAL/快照/崩溃恢复/幂等 | 杀进程/撕裂尾部测试通过 |
| M3 高可用 | 多副本 + leader 切换 + 输入重放 | 故障注入：切换不丢不重 |
| M4 风控与强平 | 保证金、标记价、强平、保险基金 | 规则回放与极端行情用例通过 |
| M5 性能与稳定性 | 压测、容量、监控、对账 | 达到 SLO 且有演练报告 |

> 评审意见 V1 指出：在上述里程碑之前，阶段 0 的正确性与记账前置项必须先完成；
> 否则 M1/M2 可能建立在冲突的命令顺序、缺失的资金费率/复式记账等假设上。

## Backlog（待补）

- TBD

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §27、§28、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md` §20。
- 评审意见 V1：`contract_architecture_review_v1.md` §六。
- 现有 Wiki：本文件历史草案（M0–M5 为 V1.1 时期草案）。
