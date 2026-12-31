---
status: approved
owner: TBD
updated: 2026-12-31
---

# Market Data、TDengine 与 NATS/WebSocket 推送（V2）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Market Data 服务统一处理 Trade/Depth、Last/Ticker、
> Index/Mark/Funding、Kline 聚合；时序数据写 TDengine；实时行情通过 NATS 分发，WebSocket
> Push Node 从 NATS 订阅。V2 不再强制 Flink（Kline 聚合实现仍待确认，V2 §29.4 第 16 条）。
> REST/WS 字段见 [../04-contracts/rest-and-websocket.md](../04-contracts/rest-and-websocket.md)；
> 行情事件字段见 [../04-contracts/event-schema.md](../04-contracts/event-schema.md)。

## 1. Market Data 服务职责（V2 §10.1）

逻辑模块：

1. Trade Consumer：消费 `matching.execution-event`（Trade/OrderLifecycle；Q30 建议，
   ADR-0018 draft）；Depth 单独消费 `matching.depth`；
2. Last Price Engine：更新最新成交价、成交量、时间、symbolSequence；
3. Ticker Aggregator：24h 统计、涨跌幅、成交额等；
4. Depth Assembler：应用深度快照和增量；
5. Index Price Engine：外部行情接入、异常源过滤、加权指数；
6. Mark Price Engine：基于 Index 和 Fair Basis 计算 Mark；
7. Funding Rate Engine：计算当前预测资金费和结算周期值；
8. Kline Aggregator：Trade/Index/Mark 三种 Kline；
9. TDengine Writer：写 tick、kline、funding history；
10. NATS Publisher：发布实时行情事件。

## 2. 成交、Last、Ticker 与深度

### 2.1 Trade

Trade 是业务事实，同时被 Ledger 和 Market 消费（V2 §9.2）：

- Ledger：结算双方资金、仓位、手续费和订单；
- Market：Last Price、24h Ticker、Trade Kline、最新成交列表。

同一个 Trade Event 的消费者独立；Market 故障不能阻塞 Ledger 结算。Trade Event 的持久化保留
和重放策略必须覆盖 Ledger/MySQL/TDengine 的恢复窗口。

### 2.2 Depth（V2 §9.1）

- 深度事件来自撮合订单簿变化，不是资金结算事件；
- 建议字段：eventType=DEPTH_DELTA、symbol、symbolSequence、prevSequence、bids、asks、
  eventTime、raftTerm、raftIndex；
- Market Data 维护每 symbol 的 depth book：获取权威快照并记录 lastUpdateId → 只应用
  `U/u/prevSequence` 连续的增量 → 发现 sequence gap 丢弃本地深度并重拉快照 → 按 5/10/20 档
  或指定精度输出 → 发布 `market.depth.{symbol}`；
- 关键问题：Matching 是否提供可恢复的完整 depth snapshot API、depth delta sequence 在 Leader
  切换后是否连续可恢复，必须在实现阶段确认（V2 §9.1、§29.3 第 13 条）。

### 2.3 事件分类（V2 §9.3）

| 事件 | 生产者 | 主要消费者 | 是否可合并丢弃旧值 |
|---|---|---|---|
| Trade | Matching | Ledger、Market | 不可随意丢弃 |
| Depth Delta | Matching | Market | 不可跨 sequence 丢弃；可重新快照 |
| Last Price | Market | NATS、缓存、Push | 可按版本合并，Trade 历史仍保留 |
| Index Price | Index Engine | Mark、TDengine、NATS、Risk | 状态型，可合并；风险端需版本/新鲜度 |
| Mark Price | Mark Engine | Risk、Liquidation、TDengine、NATS | 状态型，可合并；不能丢失风控触发边界事件 |
| Funding Rate | Funding Engine | Ledger、TDengine、NATS、Push | 当前值可合并；结算周期事件不可丢 |
| Kline UPDATE | Kline Aggregator | TDengine、NATS、Push | 可合并旧 UPDATE |
| Kline CLOSED | Kline Aggregator | TDengine、NATS、Push | 保留封口状态和版本 |

## 3. Index Price / Mark Price / Funding（V2 §11）

### 3.1 Index

```text
IndexPrice = Σ(ValidSourcePrice_i × NormalizedWeight_i)
```

必须实现：多交易所/多数据源 Adapter；source heartbeat/eventTime/接收时间/新鲜度；异常价格
剔除、偏离过滤、权重归一化；最低有效源数量和权重覆盖率；数据源熔断、恢复观察期和降级状态；
算法版本、sourceConfigVersion、priceVersion。状态：`HEALTHY / DEGRADED / UNAVAILABLE`。
来源不足或过期时，不能把 stale Index 当正常价格。

### 3.2 Mark

```text
MarkPrice = IndexPrice + FairBasis
```

FairBasis 可基于合理基差、EMA、资金费率相关模型；必须版本化、可回放、有最大偏离保护。
Mark 用于浮盈亏、保证金和强平，不得直接用 Last Price 替代。每个 Mark Tick 至少携带：
symbol、markPrice、indexPrice、fairBasis、priceVersion、indexVersion、algorithmVersion、
sourceHealth、eventTime。

### 3.3 Funding

V2 §11.3：Funding Rate Engine 计算 Premium Index、预测资金费率、上下限 clamp、利率项和结算
周期；生成 `FundingRateUpdated`（行情展示）与 `FundingSettlementDue`（账务执行）；
funding rate history 写 TDengine；到点向 Ledger 发送 Funding Settlement Command。展示事件
可走 NATS；资金费实际扣/收必须走 Ledger Command/Event。公式/参数见
[../01-domain/funding.md](../01-domain/funding.md)。

## 4. TDengine（V2 §10.2–§10.4）

V2 建议存储：trade_tick、index_tick、mark_tick、funding_rate_tick、kline_trade_{interval}、
kline_index_{interval}、kline_mark_{interval}、可选 depth_snapshot。TDengine 不是用户资金/
仓位库。

Kline 至少字段：ts/open_time、OHLC、base/quote volume、trade_count（仅 Trade Kline）、
taker_buy_base/quote（仅 Trade Kline）、is_closed、bar_version、source_sequence、
first/last_event_id、interval/kline_type。数值必须 decimal/定点，不用 double；具体数据类型
按部署版本验证。

写入与重放：按 `(symbol, klineType, interval, openTime)` 幂等 upsert/版本更新；迟到/重放/
修正必须提升 revision，不得重复累加成交量；可选 Kline checkpoint、原始 Trade spool/Kafka
retention、Bar revision 表、Writer fencing；先可靠写入/持久化，再异步 NATS，NATS 断开不
阻止历史落库。TDengine 版本/部署/副本/备份/保留周期仍待确认（V2 §29.4）。

## 5. Kline（V2 §12）

### 5.1 三种 Kline

- `TRADE`：真实成交聚合，含 OHLC、base/quote volume、tradeCount、taker buy/sell volume；
- `INDEX`：Index Price Tick 聚合，只生成价格 OHLC，不伪造成交量；
- `MARK`：Mark Price Tick 聚合，只生成价格 OHLC，供风险回放和价格分析。

Last Price 从 Trade Event 更新，不依赖 Kline Job；Index/Mark 由 Price Engine 计算；Kline
Aggregator 只聚合，不参与风控定价。

### 5.2 Trade Kline 算法（§12.2）

事件时间使用 Trade Event 的撮合时间/撮合序列时间，不能用 TDengine Writer 收到消息的本地
时间。

```text
windowStart = floor(eventTime / interval) * interval

if first trade in window:
    open = high = low = close = trade.price
else:
    high = max(high, trade.price)
    low  = min(low, trade.price)
    close = trade.price

baseVolume  += trade.quantity
quoteVolume += trade.price * trade.quantity
tradeCount  += 1
if takerSide == BUY:
    takerBuyBase  += trade.quantity
    takerBuyQuote += trade.price * trade.quantity
```

同一时间窗口内 Trade 必须按 symbolSequence 或确定性事件序列排序，成交量按 tradeId 去重。

### 5.3 Index/Mark Kline（§12.3）

按事件时间落入窗口；open=第一个 tick、high/low=max/min、close=最后一个 tick；不填充 volume/
tradeCount；需要显示采样次数时单列字段，不伪装成成交笔数。

### 5.4 窗口封口、空窗口、迟到修正（§12.4）

- Kline Aggregator 按 watermark/定时器封口；
- 当前窗口有新事件时 UPDATE，窗口结束发 CLOSED；
- 无成交窗口是否补空 Kline 需产品规则：推荐历史查询按需 dense fill、底层 sparse-at-rest；
- 迟到事件在 allowed lateness 内修正；超过窗口进入历史修正流程，revision 递增。

### 5.5 REST 与 NATS（§12.5–§12.6）

REST：`GET /api/v1/market/klines?...`；历史从 TDengine，当前未封口 Kline 可从 Market Data
当前状态/Redis 取，按 version 合并；返回 revision、isClosed、eventTime、nextCursor。

NATS：`market.kline.update.{symbol}.{type}.{interval}`（可合并）、
`market.kline.closed.{symbol}.{type}.{interval}`（需可靠保留/可重放）；payload 带 barVersion、
startTime、isClosed、sourceSequence。

**Kline 聚合实现**：V2 按 Market Data 聚合器设计，没有强制 Flink；是否继续用 Flink 是
V2 §29.4 第 16 条的 open 项。NATS 不启用 JetStream（ADR-0019），消费者离线可能丢消息；
CLOSED 不丢必须由 Kafka/TDengine durable record 等持久化层保证。

## 6. NATS 定位与 Subject（V2 §13、§20）

- NATS 负责实时事件分发、跨 Push Node fan-out 和服务间低延迟通知；
- NATS 不替代 Kafka 的事务事实总线，不替代 Ledger WAL，也不替代 TDengine 历史存储；
- Core NATS：实时状态广播（Last、Ticker、Depth、Index、Mark、Funding、Kline UPDATE）；
- **NATS 不启用 JetStream 持久化（ADR-0019）**；持久化/重放由 Kafka、Raft WAL/Snapshot、
  TDengine 等承担；私有推送事件不能依赖 NATS 离线可靠投递；
- Trade/Settlement/资金/仓位事实仍以 Kafka + Ledger 事件机制为准。

Subject：

```text
market.trade.{symbol}
market.ticker.{symbol}
market.depth.{symbol}
market.index.{symbol}
market.mark.{symbol}
market.funding.{symbol}
market.kline.update.{symbol}.{type}.{interval}
market.kline.closed.{symbol}.{type}.{interval}

private.order.{userId}
private.trade.{userId}
private.position.{userId}
private.account.{userId}
private.liquidation.{userId}
```

客户端不能直连 NATS；NATS ACL、服务端身份、Subject 权限必须配置；私有 Subject 只能由已认证
Push Node 使用。

## 7. WebSocket Push Node（V2 §13、§24）

每个 Push Node：

- Session Manager：连接、认证、心跳、断线清理；
- Subscription Manager：本地 `Session → Channels` 和 `Channel → Sessions` 双向索引；
- NATS Subscriber：按本节点实际订阅 channel 建立订阅或共享订阅；
- Fanout Dispatcher：一次解码、多连接 fan-out；
- Snapshot Provider：REST/Market Cache 获取当前快照；
- Backpressure Manager：发送队列上限、丢弃策略、限速；
- Private Channel Auth：账户私有频道鉴权和用户隔离。

Redis 可保存 Push Node 心跳、频道节点分布和控制面元数据，但不要每条行情消息都访问 Redis
查订阅者。

**NATS 订阅策略**：不要每个 Push Node 订阅全部 256 币对所有行情；本地维护 active channel
集合，通过控制面动态建立/释放 Subject；热门频道可用 queue group 但注意 queue group 是
「某条消息交给组内一个成员」，不是自动广播给所有有订阅客户端的 Node；跨 Node fan-out 不能
误用 queue group 导致只有一台 Node 收到。

**慢客户端**：Mark/Index/Last/Ticker 可合并且发最新 version；Depth 可丢弃旧增量但必须发新
快照/重置标记；Kline UPDATE 可合并；Kline CLOSED 保留封口状态或要求客户端重拉；Trade 不可
无语义丢弃，可断开慢客户端并通过 REST 补历史；私有订单/成交/强平事件不可静默丢弃，需
sequence/cursor + REST 补偿或 durable push。

**初始化/重连**（§24.4）：先注册本地订阅，再获取带版本快照，客户端按版本丢弃旧消息；断线
后重新订阅并拉取快照/历史补偿；私有事件建议提供 `GET /events?after=ledgerIndex` 或业务
cursor 补偿。

## 8. 监控

V2 §27.3：外部源延迟/新鲜度/异常率；Index/Mark 延迟/版本/sourceHealth；Trade 到 Last/Kline
延迟；Kline watermark lag/迟到率/revision 次数；TDengine 写入延迟/查询 P99/存储增长/
replica health；NATS publish/subscribe latency/slow consumer/dropped/reconnect；WebSocket
在线连接/订阅/fan-out/带宽/P99/慢客户端。

## 9. 开放项

- Kline 是否继续 Flink 还是 Market Data 内部聚合（V2 §29.4 第 16 条）；
- TDengine 版本/部署/副本/备份/保留/写入规模（V2 §29.4 第 17 条）；
- Kline 周期全集（1s、1m、5m、15m、1h、4h、1d？）与空窗口稀疏/密集策略（第 18 条）；
- NATS 已决定不启用 JetStream（ADR-0019）；哪些消息必须由 Kafka/TDengine 等持久化层重放
  仍待定义；
- NATS 是否独立于 Kafka 集群、是否跨可用区（第 20 条）；
- WebSocket 连接数/订阅数/头部币对更新频率/私有事件可靠性（第 21 条）；
- Depth snapshot API/sequence 连续性（V2 §9.1、§29.3 第 13 条）；
- Index 多源清单/权重/最低有效源/偏离超时、Mark 算法/熔断；
- Kline 历史修正与 revision 协议。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §1.7、§10 第 28 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §9–§13、§20、§23–§24、§27、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P0-10、P1、§四、§五。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §25–§28（历史背景）。
