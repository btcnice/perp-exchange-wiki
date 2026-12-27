---
status: draft
owner: TBD
updated: 2026-12-27
---

# REST API 与 WebSocket 协议（行情/推送）

> 本页整理架构基线 V1.1 §28 的行情 REST、WebSocket 频道和初始化流程。
> 订单/账户私有 API 在源文档中没有完整定义，见
> [`../09-open-questions/product-gaps.md`](../09-open-questions/product-gaps.md)。

## 1. REST API

架构基线 §28.1 建议统一前缀 `/api/v1/market`：

| API | 说明 | 数据源 |
|---|---|---|
| `GET /symbols` | 币对和交易规则 | Config Cache |
| `GET /ticker?symbol=BTCUSDT` | 单币对最新行情 | Redis |
| `GET /tickers` | 全币对/指定币对批量行情 | Redis |
| `GET /klines` | 历史 K 线 | History Store，必要时 Redis 补最近数据 |
| `GET /klines/current` | 当前 K 线 | Redis |
| `GET /depth?symbol=...&limit=...` | 盘口快照 | OrderBook/Redis Depth Cache |
| `GET /trades` | 最近成交列表 | 成交归档/缓存 |
| `GET /mark-price` | Mark Price | Redis/Price Engine Snapshot |
| `GET /index-price` | Index Price | Redis/Price Engine Snapshot |

Kline 查询参数：`symbol`、`type=TRADE|INDEX|MARK`、`interval`、`startTime`、`endTime`、`limit`。
需要限制最大 `limit`、时间范围和调用频率，避免 1 亿用户规模下历史大范围扫描拖垮数据库。

> 这些是源文档建议路径与参数，最终网关前缀、鉴权、分页、错误响应格式仍需定稿。

## 2. WebSocket 频道

客户端只连接 WebSocket Gateway，不直接连接 Kafka。架构基线 §28.2 的频道示例：

```text
trade.BTCUSDT
ticker.BTCUSDT
markPrice.BTCUSDT
indexPrice.BTCUSDT
depth.BTCUSDT.20
kline.BTCUSDT.1m
kline.BTCUSDT.5m
```

实际协议去掉示例中的前导空格，频道命名要在 API 文档中固定。

订阅示例：

```json
{"method":"SUBSCRIBE","params":["kline.BTCUSDT.1m","ticker.BTCUSDT"],"id":1001}
```

推送 Kline 示例：

```json
{
  "channel":"kline.BTCUSDT.1m",
  "type":"UPDATE",
  "data":{
    "symbol":"BTCUSDT","interval":"1m","startTime":1798280000000,
    "open":"90000","high":"90200","low":"89950","close":"90100",
    "volume":"0.7","quoteVolume":"63000","tradeCount":4,
    "isClosed":false,"version":100
  }
}
```

- `UPDATE` 表示未封口 Kline 的状态更新；
- `CLOSED` 表示该 Kline 已封口；
- 客户端按 `(symbol,type,interval,startTime,version)` 去重和更新。

## 3. REST + WebSocket 初始化流程

架构基线 §28.3：

1. 客户端先 REST 获取最近 N 根历史 Kline；
2. 建立 WebSocket 并订阅目标频道；
3. 服务端注册订阅后推送当前快照（带 version/eventTime）；
4. 客户端用快照校准 REST 与实时数据之间的缺口；
5. 后续接收 UPDATE/CLOSED；
6. 断线重连后重新取快照并恢复订阅，不要求服务端为每个客户端长期保存所有行情历史消息。

若快照与实时消息存在竞态，客户端按版本号丢弃旧消息；服务端可在注册订阅时先建立订阅关系，
再读取快照并发送，确保不会因「先快照后订阅」漏掉更新。

## 4. 消息语义与背压

- 行情 Kline UPDATE、Ticker、Mark/Index 等状态型数据可以合并，只推最新版本；
- Trade 明细和用户订单/成交回报属于事件型消息，不得无条件丢弃；
- 账户私有频道必须做用户鉴权和租户隔离，不能只凭客户端传入 userId 订阅；
- 慢客户端限制发送队列；可丢弃旧的状态型 UPDATE，只保留最新版本；必须保留 CLOSED/快照
  校准语义；
- 监控连接数、每节点订阅数、每 channel fan-out 数、发送队列长度、丢弃数、写失败、
  P99 推送延迟和重连风暴。

Push Service 内部结构见
[`../02-architecture/market-data-and-push.md`](../02-architecture/market-data-and-push.md) 第 6 节。

## 5. 鉴权与私有 API

源文档只明确行情 REST/WS 与「账户私有频道必须鉴权/租户隔离」，产品评审还列出账户 API
（下单、撤单、查订单、持仓、成交、资金流水）和私有 WebSocket（订单、成交、仓位、账户、
强平、ADL 通知）是缺口。具体路径、字段、限流和错误码尚未定义。

## 6. 待决策

- REST 前缀、鉴权、分页、错误响应格式；
- WebSocket 频道命名、订阅/退订、心跳、重连协议；
- 私有 WebSocket 频道与账户 API；
- Kline `limit`/时间范围限制与限流；
- 错误码与业务错误语义。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §28.1–§28.4、§21.6。
- 评审意见 V1：`contract_architecture_review_v1.md` §三、§五。
