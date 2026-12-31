---
status: draft
owner: TBD
updated: 2026-12-31
---

# REST API 与 WebSocket 协议（V2）

> **当前 V2 REST/WS 契约**；[rest-api.md](rest-api.md) 已 deprecated（通用 REST 设计历史稿）；
> 通用错误码分段见 [api-and-error-codes.md](api-and-error-codes.md)。
> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：交易类 REST 面向 OMS/Ledger，行情类查询走
> Market Data/TDengine/MySQL 历史；WebSocket 由 Push Node 从 NATS 订阅后向客户端推送。
> 私有频道必须鉴权/租户隔离。最终协议、错误码、分页/限流仍待定。

## 1. REST API（V2 §24.1）

### 1.1 交易类

- `POST /api/v1/orders`：创建订单意图，返回 requestId/orderId 和 `PENDING_LEDGER`；
- `DELETE /api/v1/orders/{orderId}`：提交撤单意图，返回 `CANCEL_PENDING`；
- `GET /api/v1/orders/{orderId}`：订单查询；强一致走 Ledger，普通历史查询可走 MySQL 投影；
- `GET /api/v1/account`：账户查询；响应带 ledgerVersion；
- `GET /api/v1/positions`：仓位查询；响应带 ledgerVersion；
- `GET /api/v1/trades`：历史成交从 MySQL；
- `GET /api/v1/ledger`：历史资金流水从 MySQL。

### 1.2 行情类

- `GET /api/v1/market/ticker`；
- `GET /api/v1/market/depth`；
- `GET /api/v1/market/trades`；
- `GET /api/v1/market/index-price`；
- `GET /api/v1/market/mark-price`；
- `GET /api/v1/market/funding-rate`；
- `GET /api/v1/market/klines`。

Kline 历史查询走 TDengine；REST 返回时间范围、limit、revision、isClosed、cursor。用户订单/
账户/仓位历史走 MySQL 投影。V2 §12.5 的 Kline 示例：
`GET /api/v1/market/klines?symbol=BTCUSDT&type=TRADE&interval=1m&startTime=...&endTime=...&limit=500`。

## 2. WebSocket Channel（V2 §24.2）

```text
trade.BTCUSDT
ticker.BTCUSDT
depth.BTCUSDT.20
indexPrice.BTCUSDT
markPrice.BTCUSDT
fundingRate.BTCUSDT
kline.BTCUSDT.TRADE.1m
kline.BTCUSDT.INDEX.1m
kline.BTCUSDT.MARK.1m
user.order
user.trade
user.position
user.account
user.liquidation
```

V1.1 的 `private.*` NATS Subject 是内部通道，客户端不直接连接 NATS；客户端只连接 WebSocket
Push Node。

## 3. 推送 payload 版本（V2 §24.3）

所有推送消息至少包含：`channel`、`eventType`、`eventTime`、`version/sequence`、`data`。

- 行情状态型事件用 version 覆盖；
- 深度用 sequence 连续校验；
- 私有事件用 userSequence/ledgerIndex；
- 客户端发现 gap 时调用 REST 补偿，不假设 WebSocket 是永久可靠消息队列。

## 4. 初始化与断线重连（V2 §24.4）

1. 客户端建立 WS 并订阅；
2. Push Node 先注册本地订阅，再获取当前快照；
3. 快照带版本；订阅期间到达的实时消息按版本排序；
4. 客户端按版本丢弃旧消息；
5. 断线后重新订阅并拉取快照/历史补偿。

对于私有订单/成交/资金变更，建议提供 `GET /events?after=ledgerIndex` 或按业务 cursor 补偿
接口。

## 5. 内部 NATS Subject（V2 §20）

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
Push Node 使用。NATS 不启用 JetStream（ADR-0019）；需要重放的消息必须由 Kafka/TDengine 等
持久化层承担。

## 6. 消息语义与背压（V2 §13.5）

- Mark/Index/Last/Ticker 可以合并旧状态，只发最新 version；
- Depth 可丢弃旧增量，但必须发新快照/重置标记；
- Kline UPDATE 可合并旧 UPDATE；Kline CLOSED 保留封口状态或要求客户端重拉快照；
- Trade 不可无语义丢弃；可断开慢客户端并通过 REST 补历史；
- 私有订单/成交/强平事件不可静默丢弃；需 sequence/cursor + REST 补偿或 durable push。

## 7. 待决策

- 请求/响应 envelope、错误码、限流、分页；
- WebSocket 频道最终命名、心跳/重连协议；
- 私有事件 cursor 补偿接口；
- 用户订单/账户/仓位查询强一致 vs MySQL 投影延迟（V2 §29.2 第 11 条）；
- NATS Core/无 JetStream 下哪些消息必须由 Kafka/TDengine 等持久化层重放（ADR-0019）；
- WebSocket 连接数/订阅数/头部币对更新频率/私有事件可靠性（V2 §29.4 第 21 条）。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §4、§8A P1-7。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §12.5、§13、§20、§24、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §28（历史协议参考）。
- 评审意见 V1：`contract_architecture_review_v1.md` §三、§五。
