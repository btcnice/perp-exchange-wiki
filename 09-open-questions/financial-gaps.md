---
status: draft
owner: TBD
updated: 2026-12-31
---

# 金融/会计视角缺口（评审意见 V1 §二）

> 评审从金融专家视角列出的缺失项。部分已在 [review-p0.md](review-p0.md) 中列为 P0；
> **V2 进展**：V2 Ledger Entry/复式账本、Position B、Funding Engine 架构、强平/ADL/保险基金
> 走 Ledger 等部分回应；完整会计科目、舍入、资金费参数、清算参数等仍待拍板。
> 本页保留完整视角，便于拍板。

## 1. 资金费率（P0）

见 [funding.md](../01-domain/funding.md) 与评审 P0-6。V2 有 Funding Rate Engine 架构，
但公式/周期/上下限/账务口径仍待确认。

## 2. 复式记账与平台会计（P0）

见 [ledger.md](../01-domain/ledger.md) 与评审 P0-7。V2 引入 Ledger Entry/Account/debit-credit，
但平台对手方、手续费收入、保险基金、已实现盈亏、资金费率池、返佣、舍入残差等完整科目与
全局试算平衡仍待确认。

## 3. 保证金/权益口径

文档 §10/§22 有基础公式，但需要明确：

- `EntryPrice` 加权平均还是 FIFO；
- 平仓、反手、部分成交的已实现盈亏；
- 手续费、资金费计入权益还是计入 PnL；
- Cross Equity 是否扣除未成交订单预占；
- 逐仓 `isolated_margin` 与订单预占、持仓保证金的关系；
- 维持保证金 `notional*MMR - MaintenanceAmount` 的档位边界连续性；
- 风险率在高杠杆、负权益、空仓、多空对冲下的定义。

相关：Q23；[margin-and-liquidation.md](../01-domain/margin-and-liquidation.md)。

## 4. 强平价格/破产价格

源文档只给强平触发和风险率，未给完整推导、清算费、资金费应计、ADL 执行价与保险基金的
完整公式。

相关：Q15；[margin-and-liquidation.md](../01-domain/margin-and-liquidation.md)。

## 5. 风险档位和最大持仓

源文档 §19.3 只是示例，§19.4 列为未决；必须定 256 个币对的正式参数（原 500 目标已过时，
ADR-0014）。

相关：§19.4 第 3–4 条。

## 6. 多空对冲、Hedge Mode 风险

架构基线 §10.7 说不默认对冲抵扣；需要明确何时允许净额、组合保证金规则，避免互相矛盾。

相关：Q24。

## 7. USDT 稳定币风险

USDT 脱锚、链上转账风险、资金池风险；如果合约账户只记 USDT，需定义极端情况下的估值和风控。

相关：Q25。

## 8. 合约生命周期

上线/暂停/下架/到期结算，未平仓用户如何处理，最后结算价怎么算。

相关：Q26。

## 9. 财务/审计

不可变流水、对账、财务口径、手续费/返佣/保险基金/ADL 的凭证、审计追踪。

相关：Q27；[ledger.md](../01-domain/ledger.md)。

## 来源

- 评审意见 V1：`contract_architecture_review_v1.md` §二。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §11、§14–§18、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §10、§19.3、§19.4、§22–§24。
