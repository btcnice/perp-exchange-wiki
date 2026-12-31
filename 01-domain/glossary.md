---
status: draft
owner: TBD
updated: 2026-12-31
---

# 业务术语表（Glossary）

> 来源：开发规范与约束汇总 §7（历史术语）+ V1.1/V2 领域文档补充的永续术语。
> 原文含股票/期货例子；本页只保留与加密永续合约相关的内容，待领域评审。

## 1. 通用交易/行情术语

| 术语 | 说明 |
|---|---|
| 限价单 / 市价单 | limit order / market order |
| Open orders / Fills | 未成交订单 / 已成交订单 |
| Depth / Level / Merge depth | 深度、档位、合并深度（5 档、200 档） |
| Maker / Taker / 做市商 | 挂单方 / 吃单方 / market maker |
| Base / Quote currency | 基准货币 / 计价货币 |
| Pair / Trading area | 交易对 / 交易区（BTC、ETH、USDT 等） |
| Ticker | 币价/行情（latest tickers：最新币价） |
| Spot / Futures / Margin | 现货 / 期货 / 杠杆与融资融币 |
| Bid / Ask / Spread | 买价 / 卖价 / 买卖价差 |
| Order Book | 委托账本；按 price-time priority 排序 |
| Limit / Market / IOC / FOK / FAK | 限价/市价；IOC、FOK、FAK |
| Matching | 买卖价相交时撮合，未成交进 Order Book |
| Tick / Trade / Quote / Market Depth | 分笔行情 / 成交数据 / 买卖一档 / 深度行情 |
| Level 1 / Level 2 | Trade+Quote（Level 1）；Depth（Level 2） |
| Market Data | 市场数据（粒度 Granularity、详情 Detail：trades/quotes/depth） |
| Quant / HFT | 量化交易 / 高频交易 |
| Tick size / Tick data | 最小价格变动 / 分笔数据 |
| Adjusted closing price | 调整后的收盘价（盘后成交完成后的价格） |

## 2. 永续合约术语（待领域文档补充/评审）

- Mark Price、Index Price；
- Funding Rate / funding interval；
- Position、positionId、positionSide；
- Margin mode（isolated/cross）、Initial Margin、Maintenance Margin、Maintenance Amount；
- Liquidation、ADL、Insurance Fund；
- reduce-only、STP；
- Reservation/Hold、Ledger、Ledger Entry、MySQL Projection、TDengine、NATS；
- userSequence、symbolSequence、commandId、eventId、schemaVersion。

> 这些术语的精确口径以 `01-domain/` 与 `02-architecture/` 对应文档为准；本页只做索引。

## 3. 待决策

- 是否保留历史股票/期货术语；
- 永续术语的最终定义、中英文对照与对外展示；
- 与 API/文档/客服术语统一。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §7、§10 第 12 条。
- 现有 Wiki：`01-domain/orders-and-matching.md`、`margin-and-liquidation.md`、
  `accounts-and-settlement.md`。
