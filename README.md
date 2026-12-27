# perp-exchange-wiki

> 高性能、高可用永续合约交易所的技术 Wiki。
> 本仓库是**唯一权威来源**（source of truth）；Agent 开发前先读本文件与 `AGENTS.md`。

## 权威层级

1. `approved` 状态的 Wiki 文档 / ADR
2. 代码与测试（实现必须符合 Wiki）
3. 聊天记录 / 长期记忆（只是线索，不是事实来源）

## 目录

| 目录 | 内容 |
|---|---|
| `00-charter/` | 目标、范围、非目标、SLO、里程碑 |
| `01-domain/` | 领域规则：订单与撮合、保证金与强平、资金费率、账本 |
| `02-architecture/` | 组件边界、事件流、高可用与容量设计 |
| `03-decisions/` | ADR（架构决策记录） |
| `04-contracts/` | 接口、事件 schema、错误码 |
| `05-standards/` | 编码、测试、安全、可观测性规范 |
| `06-runbooks/` | 故障恢复、回放、对账、演练 |
| `07-roadmap/` | 里程碑与 backlog |
| `08-research/` | 调研、数据、竞品 |
| `09-open-questions/` | 待决策问题 |
| `10-memory/` | 长期记忆的约定与流程（记忆内容不默认入库） |
| `templates/` | spec / ADR / runbook 模板 |

## 文档状态

每篇文档使用 frontmatter 标注：`status`（draft / approved / deprecated）、`owner`、`updated`。
- `draft`：还在讨论，不能作为开发依据
- `approved`：已评审，Agent 可按其开发
- `deprecated`：已废弃，保留历史

## 当前状态

- 2026-12-27：初始化 Wiki 骨架与模板；核心领域文档为 draft，待逐篇评审。
- 下一步：确定目标市场、范围与 SLO → 评审 `00-charter` → 评审 `01-domain` → 定接口契约。

## 开发流程（摘要）

1. 需求先写/改 spec 或 ADR（`templates/spec.md`、`templates/adr.md`）
2. 评审后状态改为 `approved`
3. 实现 + 测试
4. 更新文档状态与验收结果，提交变更

## 相关约定

- Agent 开工规则：见 [`AGENTS.md`](AGENTS.md)
- 长期记忆怎么用：见 [`10-memory/README.md`](10-memory/README.md)
