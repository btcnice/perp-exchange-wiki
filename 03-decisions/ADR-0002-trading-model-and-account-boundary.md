---
status: deprecated
owner: TBD
updated: 2026-12-31
adr: ADR-0002
---

# ADR-0002: 交易品种、持仓模式与账户边界

> **V2 状态：deprecated（2026-12-31）。** 交易品种、Hedge、Cross/Isolated、钱包/合约账户
> 边界由 ADR-0013 保留；MySQL 资金权威、账户/仓位状态归属由 V2 Ledger 模型取代，见
> ADR-0010、ADR-0011、ADR-0012。本页仅保留 V1.1 历史。

## Context

架构基线 V1.1 在 §19.1「已确认的业务选择」与「最终架构基线」中明确了一组已确认的
业务与账户边界。此前 Wiki 只有骨架，需要把「已确认」的部分固化，避免后续开发在
合约类型、持仓模式、保证金模式、钱包/合约账户边界上重复讨论。

## Options

- **方案 A（已确认）**：USDT 本位线性永续；Hedge Mode；Cross + Isolated；保证金币种 USDT；
  钱包与合约账户分离，合约账户只维护 available/frozen；MySQL 是资金权威。
- **方案 B（本基线不覆盖）**：现货、期权、币本位、其他保证金币种等。源文档未将其作为本期目标，
  现有 Charter 草案将其列为非目标；如需引入，应另提 ADR。

## Decision

采用并固化方案 A：

1. 合约类型为 USDT 本位线性永续；
2. 持仓模式为 Hedge Mode 双向持仓；
3. 保证金模式为 Cross + Isolated；
4. 保证金币种为 USDT；
5. 钱包余额由独立 Wallet Service 管理；Contract Service 只维护合约账户的
   `available_balance`、`frozen_balance`；
6. MySQL 是合约账户资金权威；Redis 只做缓存，不作为资金真相；
7. 同一用户的账户、仓位、全仓池、Reservation、Ledger、SettlementRecord 必须同分片；
   跨用户不使用分布式事务。

## Consequences

- 钱包划转采用「合约侧冻结 → 钱包划转 → 成功/失败释放」状态机，不能把一次 HTTP 成功视为
  跨服务划转完成。
- 全仓资金池是汇总/占用视图，不得成为第二权威账本。
- 评审意见 V1 指出仍缺少复式记账平台科目、权益完整口径、舍入规则、资金费率设计；
  这些不在本 ADR 的批准范围内，见 `09-open-questions`。
- 评审 P1 指出 `contract_position` 唯一键
  `(user_id, symbol, position_side)` 与 `margin_mode` 的关系、
  `cross_margin_account` 冗余字段需明确；这些是待决项，不能由本 ADR 推定。
- Maker/Taker 费率、正式 Risk Tier、最大杠杆档位等仍是示例/待确认，本 ADR 不固化其数值。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§10.1、§11.2、§19.1、§21.2、「最终架构基线」已确认第 1–2、7 条。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§二、§三。
