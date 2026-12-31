---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0013
---

# ADR-0013: V2 保留的交易模型（USDT 本位线性永续、Hedge、Cross + Isolated）

## Context

V2 重构稿在调整权威边界的同时，明确保留 V1.1 的交易模型：USDT 本位线性永续、LIMIT/MARKET、
GTC/IOC/FOK/PostOnly、Hedge Mode、Cross + Isolated。§29.5 明确：「当前继续支持 Hedge Mode +
Cross/Isolated 吗？（已确认继续支持；另已确认同一 userId + symbol + positionSide 可有多个独立
positionId。）」

ADR-0002 的 MySQL 资金权威部分被 V2 取代，但其交易品种、持仓模式、保证金模式等选择仍然
有效。本 ADR 单独固化这些保留项。

## Options

- **方案 A（保留）**：USDT 本位线性永续、Hedge Mode、Cross + Isolated、钱包与合约账户分离；
- **方案 B（不采用）**：改为其他品种/持仓模式/保证金模式。V2 未提出此类变更。

## Decision

1. 继续支持 USDT 本位线性永续；
2. 继续支持 LIMIT / MARKET 与 GTC / IOC / FOK / PostOnly；
3. 继续支持 Hedge Mode 双向持仓；
4. 继续支持 Cross + Isolated；
5. 钱包资产仍由 Wallet Service 管理；Ledger 管理用户已划入合约账户的 USDT 及内部
   account/hold；
6. 同一用户、同一 symbol、同一 positionSide 的多独立仓位按 ADR-0012 执行。

## Consequences

- V2 的 Account 模型从简单 available/frozen 扩展为可用、订单保证金、手续费、逐仓保证金、
  Cross Pool 等内部账户/占用；对外可汇总展示；
- 交易模型保留不代表 V1.1 的 MySQL 权威/OMS 冻结/独立 Settlement/Flink Kline 继续有效，那些
  由 ADR-0010 取代；
- 正式风险参数、费率、持仓上限、强平/ADL 参数仍待 V2 §29 和业务确认。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1.1、§5.4、§14.1、§29.5 第 22 条。
- 相关：ADR-0002（deprecated）、ADR-0010、ADR-0012。
