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
| `00-charter/` | 目标、范围、非目标、SLO |
| `01-domain/` | 领域规则：订单与撮合、保证金与强平、资金费率、账户与结算、账本、风控、配置 |
| `02-architecture/` | 组件边界、事件流、Kafka/JRaft、数据架构、高可用与容量 |
| `03-decisions/` | ADR（架构决策记录） |
| `04-contracts/` | 接口、事件 schema、错误码 |
| `05-standards/` | 测试、精度/确定性、可观测性等规范 |
| `06-runbooks/` | 故障恢复、回放、对账、演练 |
| `07-roadmap/` | 里程碑、实施顺序与修正路线 |
| `08-research/` | 调研、数据、源文档登记 |
| `09-open-questions/` | 待决策/冲突问题 |
| `10-memory/` | 长期记忆的约定与流程（记忆内容不默认入库） |
| `templates/` | spec / ADR / runbook 模板 |

## 本次整理（2026-12-27）

已将以下两份文档拆分进 Wiki，并在每篇文档保留「源文档 + 章节」引用：

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
- 评审意见 V1：`contract_architecture_review_v1.md`

入口：

| 主题 | 文档 |
|---|---|
| 产品定位/范围 | [00-charter/product-scope.md](00-charter/product-scope.md) |
| 容量/SLO | [00-charter/capacity-and-slo.md](00-charter/capacity-and-slo.md) |
| 领域规则 | [01-domain/README.md](01-domain/README.md) |
| 架构 | [02-architecture/README.md](02-architecture/README.md) |
| 已确认决策 | [03-decisions/README.md](03-decisions/README.md) |
| 契约 | [04-contracts/README.md](04-contracts/README.md) |
| 规范 | [05-standards/README.md](05-standards/README.md) |
| Runbook | [06-runbooks/README.md](06-runbooks/README.md) |
| 路线图 | [07-roadmap/README.md](07-roadmap/README.md) |
| 待拍板/冲突 | [09-open-questions/README.md](09-open-questions/README.md) |
| 源文档登记 | [08-research/source-documents.md](08-research/source-documents.md) |

**状态说明**：ADR-0002 至 ADR-0007 只固化源文档明确标注「已确认」的高层决策；
其余拆分文档为 `draft`。评审意见 V1 指出尚有多项 P0 正确性/会计/资金费率/容量问题，
**在这些问题拍板前，不能把当前逻辑架构当作可上线/可压测通过的实现基线**。

## 文档状态

每篇文档使用 frontmatter 标注：`status`（draft / approved / deprecated）、`owner`、`updated`。
- `draft`：还在讨论，不能作为开发依据
- `approved`：已评审，Agent 可按其开发
- `deprecated`：已废弃，保留历史

## 当前状态

- 2026-12-27：初始化 Wiki 骨架与模板；核心领域文档为 draft，待逐篇评审。
- 2026-12-27：整理架构基线 V1.1 与评审意见 V1；新增/更新 Charter、领域、架构、ADR、
  契约、规范、Runbook、路线图与开放问题文档。
- 2026-12-27：用户决议 Q8/Q9/Q12：下单/撤单合并命令流、订单入口 256 分区、用户结算按
  用户串行/用户间并行，固化到 ADR-0008/ADR-0009；Q10/Q11 等仍待拍板。
- 下一步：先按 `09-open-questions` 与 `07-roadmap/review-remediation.md` 阶段 0 拍板 P0，
  再逐篇评审 → 状态改 approved → 实现。

## 开发流程（摘要）

1. 需求先写/改 spec 或 ADR（`templates/spec.md`、`templates/adr.md`）
2. 评审后状态改为 `approved`
3. 实现 + 测试
4. 更新文档状态与验收结果，提交变更

## 相关约定

- Agent 开工规则：见 [`AGENTS.md`](AGENTS.md)
- 长期记忆怎么用：见 [`10-memory/README.md`](10-memory/README.md)
