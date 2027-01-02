# perp-exchange-wiki

> 高性能、高可用永续合约交易所的技术 Wiki。
> 本仓库是**唯一权威来源**（source of truth）；Agent 开发前先读本文件与 `AGENTS.md`。
> **需求基线：V1 是当前唯一持续维护的需求版本；历史 V2 文档保留为参考，不再作为独立需求版本维护。**

## 权威层级

1. `approved` 状态的 Wiki 文档 / ADR
2. 代码与测试（实现必须符合 Wiki）
3. 聊天记录 / 长期记忆（只是线索，不是事实来源）

## 目录

| 目录 | 内容 |
|---|---|
| `00-charter/` | 目标、范围、非目标、SLO |
| `01-domain/` | 领域规则：订单与撮合、保证金与强平、资金费率、Ledger/账户/结算、风控、配置 |
| `02-architecture/` | 组件边界、Ledger/Kafka/JRaft、MySQL 历史投影、TDengine/NATS、高可用与容量 |
| `03-decisions/` | ADR（架构决策记录） |
| `04-contracts/` | 接口、事件 schema、错误码 |
| `05-standards/` | 工程/安全/金融计算/测试/CI-CD/分支/可观测性等规范 |
| `06-runbooks/` | 故障恢复、回放、对账、演练 |
| `07-roadmap/` | 里程碑、实施顺序与修正路线 |
| `08-research/` | 调研、数据、源文档登记 |
| `09-open-questions/` | 待决策/冲突问题 |
| `10-memory/` | 长期记忆的约定与流程（记忆内容不默认入库） |
| `templates/` | spec / ADR / runbook 模板 |

## 源文档整理

### 2027-01-02：V1 需求基线 1.0 同步

- 源文档：`V1_Frozen_Requirements_Baseline_2027-01-02.md`
- 新增/更新详细页面：Liquidation Execution、Bankruptcy/Insurance/ADL、Risk Recovery Saga、ADL 仓位预留、ADL Symbol FIFO Scheduler
- 新增 37 个显式冻结需求 ID；历史 15 个冻结 ID 保留；Open Items 只保留 OPEN/PARTIALLY_FROZEN
- 同步 Risk Recovery Saga 需求基线：消息协议、命令幂等、错误码治理、Saga Step/Attempt、Retry Policy 共 81 个冻结 ID；错误码治理 40–58 保持关闭
- 更新：[V1 需求基线总览](01-domain/v1/README.md)、[V1 Open Items](09-open-questions/v1-open-items.md)、[需求 ID 索引](01-domain/v1/requirements-index.md)

### 2027-01-01：V1 需求基线同步

- 源文档：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`
- 新增 V1 需求基线页面：[01-domain/v1/README.md](01-domain/v1/README.md)
- 模块页：Matching、Ledger、Risk Engine、Liquidation Service、Market Data/WebSocket/Kline；
  Open Items 在 [09-open-questions/v1-open-items.md](09-open-questions/v1-open-items.md)
- 显式需求 ID：15 个（全部为 Liquidation Service，均 Frozen）；其余按标题/模块定位，未造新 ID
- V2 历史方案归档，不再作为独立需求版本维护；不混入 V1 冻结基线

### 2026-12-31：开发规范与约束汇总同步

- 源文档：`开发规范与约束-汇总.md`（8 份 2018 历史资料摘要 + 2 份 2026-12-31 建议稿）。
- 新增 Java/分支/安全/交易所安全/API/错误码/BOSS 分页/术语/状态机/金融计算/事件/幂等/
  一致性/并发/测试/CI-CD 等规范文档；全部先为 `draft`。
- 安全建议稿拆到 `05-standards/exchange-security.md`、`02-architecture/security-control-plane.md`、
  `06-runbooks/security-incident.md`。
- NATS 不启用 JetStream 已由 [ADR-0019](03-decisions/ADR-0019-nats-no-jetstream.md) 固化。
- 新增规范待拍板项见 [09-open-questions/standards-open-items.md](09-open-questions/standards-open-items.md)
  （S1–S29）；原文示例凭据/明文密码/内部地址未复制。

### 2026-12-31：Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 决议同步

- 源文档：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
- 目标规模改为 **256 个币对**；256 个 Partition，一币对一分区（ADR-0014）。
- OMS→Ledger 统一 `ledger.user-command`；Ledger→Matching 统一 `ledger.matching-command`；
  Matching Gateway；`userSequence` 由 Ledger Apply 生成；Matching eventId/Outbox 原则见
  ADR-0014 至 ADR-0017。
- Q30 建议统一 `matching.execution-event`，仍为建议方案（ADR-0018 draft）。
- 多 OMS 入口排序、Gateway ACK/fencing、Outbox 路线 A/B、跨 Topic 业务屏障、Q30 最终 Topic
  决议等仍是开放项。

### 2026-12-31：同步 V2 架构重构稿

- V2 源文档：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
- 核心变化：Ledger 实时状态机替代 MySQL 成为唯一交易状态权威；MySQL 定位为历史/查询投影；
  TDengine 承担行情时序与 K 线；NATS 承担实时行情/私有事件分发；Kafka 继续作为可重放业务
  事件总线；OMS 发 `ledger.user-command`，Ledger 冻结后经 `ledger.matching-command` 发往
  Matching Gateway；Position 采用多独立仓位（Position B）。
- **V2 已由 ADR-0020 冻结为下一阶段开发基线（Q33）**：ADR-0010 随之 approved；V1.1 中被
  取代的 ADR-0002/0003/0004/0006 已标 `deprecated`；V2 明确确认的 Ledger Multi-Raft、
  Projection Checkpoint、Position B、保留的交易模型分别固化在 ADR-0011/0012/0013；
  V2 §29 未决项仍 open。

### 2026-12-27：整理 V1.1 与评审意见 V1

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
- 评审意见 V1：`contract_architecture_review_v1.md`

入口：

| 主题 | 文档 |
|---|---|
| 产品定位/范围 | [00-charter/product-scope.md](00-charter/product-scope.md) |
| V1 需求基线 | [01-domain/v1/README.md](01-domain/v1/README.md) |
| 容量/SLO | [00-charter/capacity-and-slo.md](00-charter/capacity-and-slo.md) |
| 领域规则 | [01-domain/README.md](01-domain/README.md) |
| 架构 | [02-architecture/README.md](02-architecture/README.md) |
| 已确认决策 | [03-decisions/README.md](03-decisions/README.md) |
| 契约 | [04-contracts/README.md](04-contracts/README.md) |
| 规范 | [05-standards/README.md](05-standards/README.md) |
| Runbook | [06-runbooks/README.md](06-runbooks/README.md) |
| 路线图 | [07-roadmap/README.md](07-roadmap/README.md) |
| 待拍板/冲突 | [09-open-questions/README.md](09-open-questions/README.md) |
| V2 §29 未决项 | [09-open-questions/v2-open-items.md](09-open-questions/v2-open-items.md) |
| 源文档登记 | [08-research/source-documents.md](08-research/source-documents.md) |

**状态说明**：用户已于 2026-12-31 决定 V2 为下一阶段开发基线（Q33），见
[ADR-0020](03-decisions/ADR-0020-v2-architecture-freeze.md)；V2 总体 ADR-0010 为 approved。
已冻结的核心 V2 架构文档为 `02-architecture/` 下 approved 文档；V2 §29 的未决参数/协议
（Q30、Gateway ACK/fencing、Outbox A/B、跨 Topic 屏障、Group/fsync/RPO/RTO、容量 SLO、
S1–S29 规范项等）仍 open，不能把未确认内容当作已批准参数。评审意见 V1 的 P0 在 V2 中部分
被回应、部分仍待拍板。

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
  用户串行/用户间并行，固化到 ADR-0008/ADR-0009；其中 ADR-0008 已由 ADR-0014 取代。
- 2026-12-31：同步 V2 架构重构稿（Ledger 权威、MySQL 历史投影、TDengine、NATS、
  Position B）；旧 ADR-0002/0003/0004/0006 标 deprecated。
- 2026-12-31：用户决定 V2 为下一阶段开发基线（Q33），新增 ADR-0020；ADR-0010 随之 approved，
  核心 V2 架构文档按对齐范围升级；未决项保持 open。
- 2026-12-31：同步 Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 决议：目标 256 币对、256 分区一币对一分区、
  `ledger.user-command`、`ledger.matching-command`、Matching Gateway、userSequence 由 Ledger
  生成；Q30 `matching.execution-event` 仍为建议（ADR-0018 draft）。
- 2026-12-31：同步《开发规范与约束汇总》，新增 Java/分支/安全/API/错误码/术语/状态机/金融
  计算/事件/幂等/一致性/并发/测试/CI-CD 等规范；安全建议拆到安全架构/安全控制平面/安全事件
  runbook；NATS 不启用 JetStream（ADR-0019）；规范项待拍板见 S1–S29。
- 2027-01-01：同步 V1 已冻结需求基线（Matching/Ledger/Risk Engine/Liquidation Service/
  Market Data/WebSocket/Kline）；15 个显式需求 ID 全部 Frozen。
- 2027-01-02：同步 V1 Frozen Requirements 1.0；新增 37 个显式冻结需求 ID（Liquidation
  Execution、Bankruptcy/Insurance/ADL、Risk Recovery Saga、ADL 预留、ADL Symbol Scheduler）；
  Open Items 只保留 OPEN/PARTIALLY_FROZEN；V2 历史方案归档，不再作为独立需求版本维护。
- 2027-01-02：同步 Risk Recovery Saga 81 项冻结需求（消息协议、命令幂等、错误码治理、Saga
  Step/Attempt、Retry Policy）；Open Items 增加 Saga/消息未决项，错误码治理 40–58 不重开。
- 下一步：按 [V1 Open Items](09-open-questions/v1-open-items.md) 逐项讨论/冻结；
  [V1 需求基线总览](01-domain/v1/README.md) 与 [需求 ID 索引](01-domain/v1/requirements-index.md)
  为入口；未确认部分不自动 approved。

## 开发流程（摘要）

1. 需求先写/改 spec 或 ADR（`templates/spec.md`、`templates/adr.md`）
2. 评审后状态改为 `approved`
3. 实现 + 测试
4. 更新文档状态与验收结果，提交变更

## 相关约定

- Agent 开工规则：见 [`AGENTS.md`](AGENTS.md)
- 长期记忆怎么用：见 [`10-memory/README.md`](10-memory/README.md)
