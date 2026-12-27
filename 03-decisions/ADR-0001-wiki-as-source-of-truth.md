---
status: approved
owner: lead
updated: 2026-12-27
adr: ADR-0001
---

# ADR-0001: Wiki 作为唯一开发依据，长期记忆仅作检索

## Context
我们通过 Agent 持续讨论永续合约交易所的设计，需要防止结论散落在聊天记录里、后续 Agent 反复问同样问题或按不同理解开发。

## Options
- 方案 A：Wiki 作为唯一权威，聊天/长期记忆仅作线索（采用）；
- 方案 B：聊天/长期记忆作为权威（不采用，结论不可检索、不可评审、不可版本化）；
- 方案 C：Wiki 与记忆并行、无明确权威（不采用，冲突时无法裁决）。

## Decision
1. 本仓库 `perp-exchange-wiki` 是技术决策的唯一权威来源。
2. 所有需求/设计变更先写 spec 或 ADR，评审后状态改 `approved` 才能进入实现。
3. 长期记忆（聊天摘要/向量检索）只作为线索，不得覆盖 approved 文档。
4. 后台记忆内容不默认提交到公开仓库（见 `.gitignore` 与 `10-memory/README.md`）。

## Consequences
- 文档与代码同步维护；变更需评审。
- 开发前需要先读文档，前期速度略慢，但减少返工和歧义。
- 记忆层可独立演进（MemSearch 等），Wiki 不受工具变化影响。
