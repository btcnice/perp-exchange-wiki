---
status: deprecated
owner: TBD
updated: 2026-12-31
---

# 错误码与拒绝原因（尚未定义）

> **deprecated（2026-12-31）**：当前 API/错误码标准见
> [api-and-error-codes.md](api-and-error-codes.md)；本页保留错误类别与历史背景，未定义最终
> 数字错误码。
> **架构基线 V1.1 与 V2 都没有给出错误码表。** 现有 Wiki 草案也把「错误码表（含可重试/
> 不可重试）」列为待定义；评审意见 V1 指出产品/API 功能缺口较多，但未提供具体错误码。
> V2 增加了 Ledger OrderIntent/OrderReady、Trade Posting、Funding/Liquidation/ADL 命令等错误
> 场景，但同样没有给出编码规范。本页只整理需要覆盖的错误类别与来源，**不编造数字错误码**。

## 1. 当前状态

- 源文档在 `contract_order` 表中保留 `reject_reason` 字段，但没有定义原因枚举；
- 源文档的订单状态、风险状态、行情健康状态有字符串示例/建议，但不是 API 错误码；
- 现有合约事件 Schema 草案把「错误事件与拒绝原因码」列为待定；
- 评审意见 V1 的「技术架构改进清单」要求定义错误码，但没有给出规范；
- V2 中 Ledger 会返回 OrderIntentRejected/OrderCancelRejected、Projector checkpoint 失败、
  Funding/Liquidation/ADL/Insurance 命令拒绝等场景，错误码仍需统一设计。

## 2. 需要覆盖的错误类别（来自源文档校验步骤）

以下类别来自架构基线 §12 的下单校验顺序、§4.4 撤单流程和 §19.4 未决项；
仅作为错误码设计的输入，不是最终错误码。

| 类别 | 触发/说明 | 源文档 |
|---|---|---|
| 参数非法 | symbol、side、orderType、positionSide、positionAction、marginMode 等 | §12 第 1 步 |
| 币对不可交易 | 币对状态不是 ACTIVE | §12 第 2 步 |
| 价格精度/Tick 错误 | `price` 不是 tickSize 整数倍 | §12 第 3 步 |
| 数量精度/Qty Step 错误 | `quantity` 不是 qtyStep 整数倍 | §12 第 4 步 |
| 数量超限 | 小于最小数量或大于单笔最大数量 | §12 第 5 步 |
| 最小名义价值不足 | `Notional < minNotional` | §12 第 6 步 |
| 价格保护/价差保护触发 | 限价/市价保护、价差保护 | §12 第 7 步 |
| 活动挂单数超限 | 用户全币对活动挂单达到 200 笔 | §12 第 8 步 |
| 可平数量不足 | 平仓数量超过对应 LONG/SHORT 可平数量 | §12 第 9 步 |
| 超过 Risk Tier | 当前仓位 + 未成交开仓订单潜在敞口超过 Risk Tier | §12 第 10 步 |
| 杠杆超限 | 用户杠杆大于 min(symbol max leverage, tier max leverage) | §12 第 11 步 |
| 保证金/手续费预留不足 | 可用余额/预留不足 | §12 第 12 步 |
| 重复 `clientOrderId` | OMS 幂等冲突 | §14.1 |
| 撤单/成交竞争 | 撤单时订单已成交或不存在 | §4.4、§20.2 |
| 风控不可用/拒绝 | fail-closed 或风控规则命中 | 现有 Charter 不变量、评审 P0-9 |
| 行情/Mark Price 不健康 | 有效来源不足、价格过期/异常 | §25.2、§30.2 |

## 3. 已有状态枚举（非错误码）

源文档中出现过的状态/字段：

- 订单状态示例：`NEW`、`ACCEPTED`、`PARTIALLY_FILLED`、`FILLED`、`CANCELED`、`REJECTED`；
- Liquidation Case：`DETECTED`、`LOCKING`、`CANCELING_ORDERS`、`REFRESHING_STATE`、
  `PARTIAL_LIQUIDATING`、`FULL_LIQUIDATING`、`BANKRUPTCY_PROCESSING`、
  `INSURANCE_FUND_PROCESSING`、`ADL_CHECK`、`COMPLETED`，以及 `RETRY_WAIT`、
  `PAUSED_MARKET_UNHEALTHY`、`FAILED_REQUIRES_REVIEW`；
- 行情健康：`DEGRADED/UNAVAILABLE`；
- 资金划转：`INIT`、`FROZEN`、`PROCESSING`、`SUCCESS`、`FAILED`、`RELEASED`。

这些是状态机/健康度字符串，不等同于 API 错误码。

## 4. 错误响应应包含（现有规范 + 评审）

现有 Wiki `01-domain/risk.md` 要求：每笔风控决策有原因码、规则版本、输入快照。
建议最终错误响应至少包含（待评审）：

- 稳定错误码；
- 人类可读消息；
- 触发规则版本/配置版本；
- 可重试 / 不可重试标识；
- 客户端的 `clientOrderId`、请求 ID、必要的输入快照。

以上为设计建议，尚未批准。

## 5. 待决策

- 错误码编号体系与分段；
- 可重试/不可重试分类；
- 错误响应 envelope；
- 订单拒绝原因枚举与状态机映射；
- 风控/强平/ADL 指令拒绝原因；
- 撤单失败/订单不存在的语义；
- 行情与行情订阅错误；
- 版本兼容与错误码废弃流程。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §4.4、§5、§10 第 4/5 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§6、§7、§15、§17、§18、§24、§25。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §4.4、§12、§13.1、§14.1、§19.4、§23.2、§25.2、§30.2。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P1、§三、§四。
- 现有 Wiki：`04-contracts/event-schema.md`、`01-domain/risk.md`。
