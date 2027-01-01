---
status: approved
owner: lead
updated: 2027-01-01
requirement_status: Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Market Data / WebSocket / Kline
---

# V1 需求基线 · Market Data / WebSocket / Kline

> 需求状态：**Frozen**。V1 需求基线；WebSocket 与 Kline 需求已讨论并冻结。

## 9. Market Data、WebSocket 与 Kline

### 9.1 Market Data

-   Trade 数据来源只使用 Matching 真正成交事件
    `matching.execution-event`。
-   Market Data 从执行事件提取
    `symbol`、`price`、`qty`、`tradeTime`、`tradeId`、`symbolSequence`
    等字段。
-   行情历史时序数据使用 TDengine。
-   实时分发使用 NATS。
-   Core NATS 不为离线客户端持久化消息；客户端通过 REST 快照与 cursor
    补偿恢复。
-   Mark Price
    质量评估模块此前明确暂不增加，不主动扩展为新的质量评分体系。

### 9.2 WebSocket（需求已讨论并冻结）

-   每个 WebSocket Session 拥有独立的有界发送队列。
-   禁止慢消费者导致无限积压。
-   一个用户/连接的慢消费不得拖累其他用户/连接。
-   Trade 慢连接允许丢弃历史数据、保留最新数据。
-   Kline 也通过需求订阅进行推送。
-   WebSocket 模块本轮讨论已结束；后续如需修改，应单独发起需求变更。

### 9.3 Kline（需求已讨论并冻结）

**数据来源与窗口：**

-   Trade 只来自 `matching.execution-event`。
-   Kline 字段包括
    price、qty、tradeTime、tradeId、symbol、symbolSequence。
-   时间使用 UTC。
-   窗口为左闭右开 `[T, T+Δ)`。
-   Open / Close 按 `symbolSequence` 确定。
-   High / Low 使用真实成交价。
-   Volume 使用真实成交数量；保留 `tradeCount`。

**去重与顺序：**

-   按 eventId / tradeId 去重。
-   每个 Symbol 按 symbolSequence 串行处理。
-   重复或旧事件忽略。
-   出现 sequence gap 时暂停对应 Symbol 聚合，恢复缺失事件后再继续。
-   Kafka EOS 需要原子提交 Offset、聚合状态与 Kline event。

**空 Kline 与迟到成交：**

-   有历史价格但窗口无成交时，生成合成空 Kline：OHLC 均等于 previous
    Close，volume=0、tradeCount=0、hasTrades=false。
-   没有历史价格时不造假 Kline。
-   迟到 Trade 在补齐 sequence 后重算对应窗口，revision++，发送
    `KLINE_CORRECTION`。
-   FINAL 并非永久不可变。

**收盘规则：**

-   Kline 按 Market Data Service 当前 UTC 机器时间到达窗口边界立即
    FINAL，不等待 watermark 或 Trade。
-   到达边界后立即开启新窗口。
-   例如 01:59:59 到 02:00:00，上一根 Kline 立即收盘，新一根开始。
-   时间基准必须同步 UTC。

**周期：**

-   V1 周期：`1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w`。
-   使用 UTC 自然对齐。
-   V1 不支持 3m、2h、12h、monthly。
-   8 个周期直接消费同一 Trade stream；每笔 Trade 更新全部 8
    个周期的独立状态，不由 1m 合成高周期。
-   同 Symbol sequence 是各周期共同的正确性边界。

**事件与存储：**

-   Kline event 为完整快照，包含：
    -   symbol / interval / openTime / closeTime
    -   open / high / low / close
    -   volume / quoteVolume / tradeCount
    -   hasTrades / isFinal / revision / lastSymbolSequence
-   `quoteVolume = sum(price × qty)`。
-   事件类型：`KLINE_UPDATE`、`KLINE_FINAL`、`KLINE_CORRECTION`。
-   业务主键：`symbol + interval + openTime`。
-   消费者只接受更高 revision。
-   TDengine 保存全部 8 个周期。
-   查询只读已存储数据，不在查询时聚合。
-   `market.kline-event` Key 为 symbol；同一 Symbol 所有周期共用一个
    Kafka Partition，由单一有序 writer 处理。
-   TDengine 写入成功后才提交 Kafka Offset。
-   V1 暂不做 Revision Guard，依赖 Kafka
    顺序；未来出现多写入路径、回填或并发写入时再评估。

**Retention 与 API：**

-   1m：90 天。
-   5m：180 天。
-   15m / 30m：365 天。
-   1h / 4h / 1d / 1w：长期保留。
-   通过后台清理超期数据；超期不承诺在线 correction，使用历史修复流程。
-   API：`GET /api/v1/market/klines`。
-   `symbol`、`interval` 必填；`start`、`end`、`limit` 可选。
-   默认 limit=500，最大 1000。
-   时间戳使用 UTC 毫秒。
-   查询区间 `[start, end)`。
-   按 `openTime` 升序返回。
-   默认返回最新 500 根。
-   limit 规则明确；只返回存储行，不在查询时补造合成 Kline。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
