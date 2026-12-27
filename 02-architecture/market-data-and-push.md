---
status: draft
owner: TBD
updated: 2026-12-27
---

# 行情服务、K 线、Redis 与 WebSocket 推送

> 本页整理架构基线 V1.1 §25–§28 的行情架构、Flink K 线、Redis 缓存和 Push Service。
> REST/WS 接口字段见 [`../04-contracts/rest-and-websocket.md`](../04-contracts/rest-and-websocket.md)；
> 行情事件字段见 [`../04-contracts/event-schema.md`](../04-contracts/event-schema.md)。

## 1. 行情服务职责（§25.1）

行情系统分为四条不同来源：

1. 外部交易所行情 Adapter：接入多源行情、心跳、时间戳和数据质量；
2. Index Price Engine：过滤异常源、按权重计算指数价格；
3. Mark Price Engine：基于 Index 和合理基差算法计算 Mark Price，供浮盈亏、保证金和强平判断；
4. Trade Market Engine：消费撮合成交事实，更新 Last Price、成交统计和 Trade Kline。

必须区分：

- Last Price：平台最近一笔真实撮合成交价；
- Index Price：多个外部现货/指数来源按配置计算的参考价格；
- Mark Price：用于风险、浮盈亏和强平判断的平滑合理价格；
- Best Bid/Ask：平台订单簿最优买卖报价。

## 2. Index Price 与 Mark Price

### 2.1 Index Price（§25.2）

```text
IndexPrice = Sum(ValidSourcePrice_i * NormalizedWeight_i)
```

实际实现必须包含：来源心跳超时、时间戳新鲜度、偏离过滤、最低有效源数、权重归一化、
异常源剔除、源恢复策略和价格精度。有效来源不足时进入 `DEGRADED/UNAVAILABLE`，
不能把 stale 价格当正常价格继续触发强平。

### 2.2 Mark Price（§25.3）

```text
MarkPrice = IndexPrice + FairBasis
```

FairBasis 可以来自平台合理基差、EMA 或资金费率相关模型；正式算法必须版本化、可回放、
可审计，并配置最大偏离保护。不得直接用 Last Price 代替 Mark Price 做强平。

### 2.3 版本与来源标识

源文档要求 Index/Mark 价格带 `priceVersion`、`eventTime`、`sourceHealth`；算法配置版本化
（§25.3、§29.2）。评审 P0-9 关注 Mark Price 更新到风险快照的延迟与 SLA，见
[../09-open-questions/README.md](../09-open-questions/README.md)。

## 3. 行情 Kafka Topics（§25.4）

| Topic | Key | 生产者 | 消费者 |
|---|---|---|---|
| `external-market-tick` | symbol + source（按固定路由） | Adapter | Index Engine |
| `index-price` | symbol | Index Engine | Mark Engine、Index Kline、API Cache |
| `mark-price` | symbol | Mark Engine | Risk Monitor、Mark Kline、API Cache、Push |
| `trade-event` | symbol | JRaft 事件发布器 | Trade Kline、Last Price、结算 fan-out |
| `orderbook-delta` | symbol | Matching Publisher | Market Depth Cache、Push |
| `market-kline-event` | symbol | Flink Kline Job | Redis、历史库、Push |
| `market-ticker-event` | symbol | Trade/Price Engine | Redis、Push |

行情 Topic 和结算 Topic 分开配置 retention、压缩、复制和 ACL。成交事实 Topic 不得因为行情
缓存消费落后而被提前删除。

## 4. K 线（§26）

### 4.1 类型

- `TRADE`：由平台真实成交事件聚合，含 OHLC、base volume、quote volume、trade count、
  taker buy/sell volume；
- `INDEX`：由 Index Price Tick 聚合，只生成价格 OHLC；没有真实成交量时不伪造 volume；
- `MARK`：由 Mark Price Tick 聚合，主要用于风险回放和价格分析。

Last Price 由最新撮合成交事件更新，不依赖 Flink Kline Job。Index/Mark Price 由 Java Price
Engine 计算，Flink 只消费价格事件并聚合 K 线，避免 K 线 Job 故障拖垮风险定价。

### 4.2 Flink 拓扑

```text
Kafka trade-event -----> Trade Kline DataStream -----> market-kline-event
Kafka index-price -----> Index Kline DataStream -----> market-kline-event
Kafka mark-price ------> Mark Kline DataStream ------> market-kline-event
                                                    |
                           +------------------------+---------------------+
                           |                        |                     |
                       Redis Sink              History Sink          Push Sink
```

建议 V1 使用 Flink DataStream，显式控制事件时间、去重、迟到数据和版本。Flink KeyBy 至少按
`symbol + klineType` 分组；多周期可由原始事件分别聚合，或由封口的 1m Kline 向上聚合；
若采用 1m 向上聚合，历史修正必须向所有受影响的大周期传播。

### 4.3 事件时间与乱序

- Trade Kline 的 Open/Close 必须按 `(eventTime, symbolSequence)` 排序，不能按 Kafka 消费
  到达顺序决定；相同毫秒多笔成交使用撮合引擎单币对递增 `symbolSequence` 做稳定次序；
- Flink 使用 Event Time + Watermark 处理有限乱序；Watermark 延迟和 allowed lateness 根据
  链路延迟分布压测确定，不写死成全局常量；超迟到事件进入 Side Output/修正流程，不应静默丢弃；
- Flink Checkpoint 恢复窗口状态；Kafka Source Offset 与 Flink Checkpoint 协调；
- 下游 Redis/MySQL 仍要按 `(symbol,type,interval,start_time,version)` 幂等更新，不能声称
  Flink Exactly-Once 自动覆盖所有外部 Sink。

### 4.4 多周期与历史表

推荐周期：1m、5m、15m、30m、1h、4h、1d（最终以产品支持周期为准）。V1 可先直接由原始事件
并行聚合主要周期，规模和资源测量后再优化为层级聚合。

`market_kline` 主键 `(symbol, kline_type, interval_code, start_time)`，含 OHLC、base/quote
volume、trade count、taker buy volume、is_closed、version、updated_at。源文档提示：历史数据按
时间分区/分表；若使用 MySQL 分区，需验证唯一键必须包含分区键等限制；高基数、高保留期行情
数据可使用时序数据库或列式 OLAP 存储。

## 5. Redis（§27）

### 5.1 基本原则

- Redis 只做缓存、索引和推送路由，不做资金权威，不做唯一仓位真相；
- 资金余额、reservation 和 Position 的权威更新仍由 MySQL 事务完成；
- Key 统一命名 `{domain}:{entity}:{scope}:{id}:{dimension}`；
- 所有 key 要有 owner、TTL/淘汰策略、重建来源和版本字段；
- 不要把无 TTL 的高基数用户数据随意塞进单一 Redis 集群。

### 5.2 主要 Key

- 行情：`mkt:last:{symbol}`、`mkt:index:{symbol}`、`mkt:mark:{symbol}`、
  `mkt:book:{symbol}:bids/asks`、`mkt:kline:current:{type}:{symbol}:{interval}`、
  `mkt:kline:recent:{type}:{symbol}:{interval}`、`mkt:ticker:{symbol}`；
- 风控（可选缓存）：`risk:user:{userId}:cross`、`risk:user:{userId}:isolated:{symbol}:{side}`、
  `risk:symbol:{symbol}:active-users`、`risk:lock:user:{userId}`；
- 推送：`push:node:{nodeId}`、`push:channel:nodes:{channel}`、`push:user:nodes:{userId}`、
  `push:session:{sessionId}`。

风控 Key 不能替代 DB 的版本、唯一约束和 fencing；锁不能只依赖 Redis TTL；清算执行指令必须有
epoch/version，在权威写路径校验。

### 5.3 更新一致性

行情缓存更新应携带单调递增 `version` 或 `symbolSequence`。Redis Lua 原子比较版本，仅允许
新版本覆盖旧版本。重放旧消息不能覆盖新快照。Redis 丢失后可从行情事件流/历史库重建；
风控内存状态从账户、仓位权威数据和最新价格重建。

## 6. WebSocket Push Service（§28.4）

每个 Push Node：

- WebSocket Session Manager：连接建立、认证、心跳、断线清理；
- Subscription Manager：本地 `Session -> Channels` 和 `Channel -> Sessions` 双向索引；
- Kafka Consumer：消费行情事件；消费模型按 channel/symbol 分区规划；
- Fanout Dispatcher：将同 channel 的一条消息扇出到本节点订阅者；
- Backpressure Manager：队列上限、消息合并、慢客户端降级；
- Cross-node Subscription Registry：Redis 记录节点/频道订阅元信息，不参与每条消息的数据路径。

设计要点（§21.6、§28.4）：

- Gateway 无状态水平扩容；连接只归属一个具体 Push Node；
- 每个节点维护本地 Session 和本地 Channel -> Sessions 索引；
- Redis/订阅控制面用于跨实例协调，不要每条行情消息都访问 Redis 查订阅者；
- 对相同 channel 的多个用户只消费/解码一次，再在本机 fan-out；
- ticker、mark price、Kline UPDATE 做批量合并和频率控制；
- 成交明细、账户成交回报等不能无语义地丢弃；
- 慢客户端限制发送队列；可丢弃旧的状态型 UPDATE，只保留最新版本；必须保留 CLOSED/
  快照校准语义；
- 账户私有频道必须做用户鉴权和租户隔离，不能只凭客户端传入 userId 订阅；
- 监控连接数、每节点订阅数、每 channel fan-out 数、发送队列长度、丢弃数、写失败、
  P99 推送延迟和重连风暴。

## 7. 评审指出的缺口

- P0-10：Redis/Push/Flink 的 HA、RTO/RPO、灾备未落地；
- P0-9：Mark Price 更新到风险快照的延迟与 SLA；
- P1：端到端压测（不要只给 TPS）；故障注入 Redis/Flink/Push；WebSocket 1M/5M 连接与
  重连风暴；多 AZ/DR、备份恢复；
- 评审 §五：同时在线连接、每连接订阅数、消息大小、更新频率、压缩比例、慢客户端比例需定义。

## 8. 待决策

- Index 多源清单、权重、最低有效源数、偏离/超时规则；
- Mark Price 算法、FairBasis 模型、熔断策略；
- 行情 Kline 周期全集与存储选型；
- Redis 集群规模、Key TTL/淘汰/重建；
- Push 连接规模、分区/消费模型、背压阈值；
- REST/WS 私有频道与鉴权；
- 多 AZ/DR、监控 SLO。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §21.6、§25–§28、§29.2、§30.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P0-10、P1、§四、§五。
