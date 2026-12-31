---
status: deprecated
owner: TBD
updated: 2026-12-31
adr: ADR-0006
---

# ADR-0006: 行情与 K 线：Java Price Engine + Flink Kline + Redis + Push

> **V2 状态：deprecated（2026-12-31）。** V2 将行情改为 Market Data 服务 + TDengine 时序 +
> NATS 实时分发 + WebSocket Push Node；Kline 不再强制 Flink（聚合实现仍待确认）。Price
> Engine、Last Price 来自成交、Redis 缓存、Push 服务等方向部分保留，但本 ADR 的 Flink/Redis/
> Push 具体组合被 V2 取代，见 ADR-0010。

## Context

架构基线 V1.1 确认了行情链路的分工：Last Price 来自撮合成交，Index/Mark Price 由 Java
Price Engine 计算，Flink 只负责 K 线聚合，Redis 保存实时行情/当前 K 线/最近 K 线/推送路由，
历史 K 线持久化，WebSocket Push Service 独立负责连接、订阅和 fan-out。评审意见 V1
指出行情/推送的容量、多 AZ/DR、Mark 到风险快照的延迟仍需补齐。

## Options

- **方案 A（已确认）**：Index/Mark Price 由 Java Price Engine 计算；Flink 消费价格事件和
  成交事件计算 Trade/Index/Mark K 线；Redis 做缓存；Push Service 独立。
- **方案 B（源文档说明的风险）**：让 K 线 Job 同时承担风险定价。源文档明确：Index/Mark Price
  由 Java Price Engine 计算，Flink 只消费价格事件并聚合 K 线，避免 K 线 Job 故障拖垮风险定价。

## Decision

采用方案 A：

1. Market Price Engine 计算 Index/Mark；Last Price 由最新撮合成交事件更新，不依赖 Flink；
2. Flink 计算 Trade / Index / Mark K 线；KeyBy 至少按 `symbol + klineType`；
3. Redis 保存实时行情、当前 K 线、最近 K 线和推送路由缓存；历史 K 线持久化；
4. WebSocket Push Service 独立负责连接、订阅和 fan-out；REST 负责历史查询与快照；
5. 行情缓存更新携带单调递增 `version` / `symbolSequence`；下游按
   `(symbol,type,interval,start_time,version)` 幂等；
6. K 线事件时间用 `(eventTime, symbolSequence)` 排序，不用 Kafka 到达顺序。

## Consequences

- 需要明确 Index 多源清单、权重、最低有效源数、偏离/超时规则；
- 需要明确 Mark Price 算法、FairBasis、最大偏离保护与熔断策略；
- 需要明确行情 K 线周期全集、存储选型、Watermark/lateness；
- 需要明确 Redis/Push/Flink 的 HA、容量、多 AZ/DR、RTO/RPO；
- 需要定义 Mark Price 更新到风险快照的延迟 SLA；
- 需要私有频道鉴权与租户隔离。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §21.6、§25、§26、§27、§28、§30.2、「最终架构基线」已确认第 11–13 条。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P0-10、P1、§四、§五。
