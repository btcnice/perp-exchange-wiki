---
status: draft
owner: TBD
updated: 2026-12-27
---

# 产品定位、范围与非目标（Product Scope）

> 本页整理架构基线 V1.1 中「已确认」的业务选择与范围；未确认的产品功能缺口见
> [`../09-open-questions/product-gaps.md`](../09-open-questions/product-gaps.md)。

## 1. 目标

建设一套支持 **USDT 本位线性永续合约** 的交易系统。架构基线给出的目标规模是：

| 项 | 数值 | 说明 |
|---|---|---|
| 注册用户 | 100,000,000 | 目标容量，不等于在线/活跃用户，也未压测证明 |
| 合约币对 | 256 | 2026-12-31 决议更新；原 500 币对目标已过时（ADR-0014） |
| 撮合模型 | 每币对一个 JRaft Group | 256 币对对应 256 个 Group；每 Group 3 副本（现有规划） |

> 源文档明确标注：这些是目标容量，「不代表已压测通过」，任何容量数字必须经过压测验证，不构成生产性能承诺。

## 2. 已确认的业务选择

来源：架构基线 §19.1「已确认的业务选择」与「最终架构基线」中的已确认架构决策。
以下项目才可视为「已确认」；源文档中的示例值、建议值和未决项不在此列。

| 项目 | 已确认选择 | 备注 |
|---|---|---|
| 合约类型 | USDT 本位线性永续 | 见 ADR-0002 |
| 持仓模式 | Hedge Mode，双向持仓 | 同一用户、同一币对可同时持有 LONG / SHORT |
| 保证金模式 | Cross + Isolated | 见 ADR-0002 |
| 保证金币种 | USDT | 见 ADR-0002 |
| 钱包账户 | 独立 Wallet Service 管理 | 合约账户与钱包账户分离，见 ADR-0002 |
| 合约账户字段 | `available_balance`、`frozen_balance` | 不在合约账户表重复维护钱包余额 |
| 结算扩展 | 多实例横向扩展 | 按 userId 分片，见 ADR-0004 |
| 结算分片 | 按 userId | 同一用户内串行，不同用户并行 |
| 用户内并发 | 同用户串行 | 覆盖共享账户、全仓池、跨币对仓位 |
| 用户间并发 | 不同用户并行 | 不同 userId 可由不同 Worker/DB Shard 处理 |
| 仓位模型 | 多独立仓位（positionId） | V2 已确认 B，见 ADR-0012；同一分组维度可有多条 Position |
| Risk Limit | 多档风险限额 | 正式档位参数仍待确认 |
| 最大杠杆 | 系统上限 100x，实际受 Risk Tier 限制 | 正式档位仍待确认 |
| 数量步长 | 暂时等于最小下单数量，后续核实 | 仍待核实 |
| Maker 费率 | 0.02% **示例** | 不是最终费率，见架构基线 §11.2 |
| Taker 费率 | 0.05% **示例** | 不是最终费率，见架构基线 §11.2 |
| 最大挂单数 | 每用户所有币对合计 200 笔 | user-level global limit，不是每币对 200 笔 |
| OMS 事件 | Transactional Outbox | 冻结、Order、Reservation、Outbox 同一本地事务 |
| Kafka Offset | 业务 Apply 成功后提交 | Settlement Offset 在 DB 事务提交后提交 |
| 撮合架构 | 每币对一个 JRaft Group 的 Multi-Raft 设计 | 见 ADR-0003 |
| 初始拓扑讨论 | 3 台撮合机器，每 Group 1 主 2 从 | 源文档标注为「初始拓扑讨论」，不是容量证明 |
| 新增币对 | 动态创建 Group，不重启撮合机器 | 见 ADR-0007 |

> 「Maker/Taker 费率」「3 台撮合机器」在源文档中分别明确标注为示例/初始拓扑讨论；
> 上表保留其原文语境，不应作为正式参数或生产部署结论。

## 3. 范围（In scope）

架构基线 §1.1 列出的系统能力：

- LIMIT、MARKET 等订单类型，以及 GTC、IOC、FOK、PostOnly 等有效期/撮合策略；
- Hedge Mode 双向持仓：同一用户、同一币对可以同时持有 LONG 和 SHORT；
- Cross 全仓与 Isolated 逐仓；
- 多币对、多撮合集群分片；
- Kafka 解耦订单入口、撮合和结算；
- JRaft Multi-Raft 保证单个币对撮合状态的复制与一致性；
- 结算服务多实例横向扩展，按 userId 分片，同一用户串行、不同用户并行；
- **V2 架构方向（2026-12-31 冻结，ADR-0020）**：Ledger 实时状态机作为唯一交易状态权威；
  MySQL 作为历史记录/查询投影；TDengine 承担行情时序与 K 线；NATS 承担实时行情/私有事件
  分发；Redis 只做可重建缓存；Kafka 继续作为可重放业务事件总线；
- 钱包余额由独立 Wallet Service 管理；Contract Service 只管理合约账户的
  `available_balance`、`frozen_balance`。

## 4. 非目标（Out of scope）

以下条目沿用现有 Wiki Charter 草案；两份源文档没有进一步确认或展开，仍为 draft，需评审：

- 现货、期权（除非后续 ADR 决定）；
- 法币入金、支付、托管钱包（TBD）；
- 自研交易前端/App（先不做）；
- 推荐返佣等增长功能（先不做）；
- 任何保证收益的承诺。

## 5. 产品完整度缺口（不由本页裁决）

评审意见 V1 指出，核心交易链路之外仍缺少交易、账户、合规、运营等大量产品功能，
例如条件单、reduce-only、STP、批量撤单、改单、持仓模式切换、KYC/AML、API Key、
子账户、提现白名单、VIP/返佣、管理后台、紧急开关等。完整清单见
[`../09-open-questions/product-gaps.md`](../09-open-questions/product-gaps.md)。

这些是否进入 V1、V2 或明确列为非目标，均待产品拍板；本页不擅自扩大或缩小范围。

## 6. 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§10.1、§11.2、§16、§19.1–§19.3、§21.1、§21.5、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§二、§三、§五、§六。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1.1、§1.3、§14、§29.5、§30。
- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0（256 币对目标）。
- 现有 Wiki：`00-charter/README.md`（非目标草案）。
