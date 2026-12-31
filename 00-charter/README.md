---
status: draft
owner: TBD
updated: 2026-12-31
---

# 00 · Charter（目标、范围、SLO）

> 本文是 exchange 的顶层边界；所有领域/架构设计都不得与之冲突。
> 本目录已按架构基线 V1.1、评审意见 V1 与 V2 重构稿整理；V2 已由
> [ADR-0020](../03-decisions/ADR-0020-v2-architecture-freeze.md) 冻结为下一阶段开发基线（Q33）。
> 未确认或冲突项见 [`../09-open-questions/README.md`](../09-open-questions/README.md) 与
> [`../09-open-questions/v2-open-items.md`](../09-open-questions/v2-open-items.md)。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [product-scope.md](product-scope.md) | 产品定位、已确认业务选择、范围、非目标、产品功能缺口 | draft |
| [capacity-and-slo.md](capacity-and-slo.md) | 目标规模、容量口径、SLO / NFR 待定项 | draft |
| [README.md](README.md) | 本页：顶层边界与全局不变量 | draft |

## 1. 产品定位

构建一个**高性能、高可用的 USDT 本位线性永续（Perpetual Futures）交易所**：

- 合约类型：USDT 本位线性永续（架构基线已确认）；
- 持仓模式：Hedge Mode 双向持仓（已确认）；
- 保证金模式：Cross 全仓 + Isolated 逐仓（已确认）；
- 目标用户：TBD（机构 / 做市商 / 散户）；
- 合规与托管边界：TBD（本文不构成法律意见）。

详见 [product-scope.md](product-scope.md)。

## 2. 范围（In scope）

架构基线 §1.1 的已确认能力范围：

- 订单：LIMIT、MARKET 等订单类型，GTC、IOC、FOK、PostOnly 等策略；
- 撮合：价格优先、时间优先、确定性撮合；
- 保证金：逐仓 / 全仓、初始/维持保证金、多档风险限额；
- 标记价与指数价；
- 资金费率：**源文档没有设计，评审列为 P0 缺口**；
- 强平、梯度减仓、保险基金、ADL；
- 账本：可用/冻结、成交结算、复式记账（**复式记账/平台会计尚未补齐**）；
- 风控：事前限额/价格保护/自成交（STP 尚未定义）等；
- 行情数据（order book / trades / mark price / index price / K-line）；
- 钱包与合约账户分离；网关 / API / 事件契约；
- 高可用与故障恢复；
- 可观测性、对账与 runbook。

## 3. 非目标（Out of scope）

沿用现有草案，未经两份源文档确认，待评审：

- 现货、期权（除非后续 ADR 决定）；
- 法币入金、支付、托管钱包（TBD）；
- 自研交易前端/App（先不做）；
- 推荐返佣等增长功能（先不做）；
- 任何保证收益的承诺。

## 4. 核心不变量（Invariants）

1. **账本守恒**：每笔业务事件前后，Σ可用 + Σ冻结 + Σ持仓权益 符合复式记账规则，不允许凭空增发/消失。
   - 评审指出：当前基线只有单边账户与 `ledger`，缺少平台对手方、手续费收入、保险基金、
     已实现盈亏、资金费率池、舍入残差等科目，无法证明全局守恒；见 `09-open-questions`。
2. **不重复成交**：同一订单/同一撮合事件不会被重复成交、重复结算。
3. **确定性**：同一输入命令序列 + 同一初始状态 → 同一状态机结果；可重放、可审计。
4. **单写者有序**：每个 stream（symbol/account）内的事件严格有序；同 key 只有一个 leader 写。
   - 评审指出：OMS、订单结果、结算、风控、强平可能并发写同一用户库，需明确单一写者；
     见 `09-open-questions`。
5. **风控 fail-closed**：风控/持久化/多数派不可用时拒绝新命令，不允许「先放行」。
6. **幂等**：所有命令带唯一业务键；重试/重放不会重复扣款或重复下单。
7. **已确认状态不回滚**：已 commit 的事件必须可在故障切换后恢复。

## 5. SLO

当前 SLO 数字均为 TBD。容量口径、待定指标和评审给出的示例见
[capacity-and-slo.md](capacity-and-slo.md)。

> 所有性能指标必须在确定硬件、压测场景和测量口径后再定稿。
> 评审意见 V1（评审时目标为 500 币对）：在补齐 P0、负载模型和压测/故障演练前，不能声称已达到
> 1 亿用户 / 500 币对容量；现目标已改为 256 币对（ADR-0014），仍需重新验证。

## 6. 里程碑

现有草案 M0–M5 见 [`../07-roadmap/README.md`](../07-roadmap/README.md)；
架构基线 V1.1 的 V1 实施顺序与评审的修正路线分别见
[`../07-roadmap/v1-implementation.md`](../07-roadmap/v1-implementation.md) 和
[`../07-roadmap/review-remediation.md`](../07-roadmap/review-remediation.md)。

## 7. 待确认

见 [`../09-open-questions/README.md`](../09-open-questions/README.md)。

## 8. 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1、§29、§30。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§1.3、§19.1、§21、§30.2、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§一、§二、§五、§六。
- 现有 Wiki：本文件历史草案。
