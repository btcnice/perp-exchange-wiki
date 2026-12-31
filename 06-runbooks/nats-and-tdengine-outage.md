---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: NATS / TDengine / 行情推送故障（V2）

> 本页按 `templates/runbook.md` 编写。NATS 不替代 Kafka/Ledger，TDengine 不是资金/仓位权威；
> 二者故障不应影响 Ledger 资金结算。具体命令、阈值和保留策略待补。

## 症状

- NATS 断线、慢消费者、dropped messages、重连风暴；
- WebSocket 客户端收不到行情/私有事件、depth sequence gap、Kline UPDATE/CLOSED 缺失；
- TDengine 写入延迟/失败、查询 P99 升高、writer 重启后重复/缺口；
- Kline revision/watermark lag 异常；
- Mark/Index 推送延迟，但风险定价应由 Price Engine 独立保障。

## 影响

- 实时行情/私有事件推送降级，客户端需要 REST/快照补偿；
- Kline/tick 历史写入延迟或需要重放；
- NATS Core 默认不持久，离线消息可能丢失；
- **不影响 Ledger 资金/仓位/订单权威**；Kline 故障不能拖垮风险定价。

## 止血

1. 确认 Ledger/Matching/风险定价未受影响；
2. 客户端通过 REST 拉取快照/历史，重新订阅 WebSocket；
3. 不要用 NATS 作为资金事实/历史真相；交易事实仍走 Kafka/Ledger；
4. 暂停受影响的 Kline/tick writer 或切换为缓冲/重放；
5. 对慢消费者/丢弃消息按 V2 §13.5 策略处理（Depth 重拉快照、CLOSED 补拉、Trade 补历史）；
6. 保留 NATS/TDengine 错误、sequence/gap、revision 证据。

## 根因定位

- NATS：连接/ACL/Subject 权限、慢消费者、queue group 误用、Core NATS 不持久（ADR-0019）、
  集群/跨 AZ；
- WebSocket：Session/Subscription/fan-out/背压、私有 Subject 鉴权/租户隔离；
- TDengine：写入延迟/副本/磁盘/查询负载、Writer 重启、Kline checkpoint、revision；
- Depth：snapshot API/sequence 连续性、Leader 切换后的 depth delta；
- Kline：watermark lag、迟到/乱序、重复 tradeId、空窗口策略、历史修正。

## 恢复步骤

1. NATS：恢复集群/连接；Push Node 重新订阅；客户端重连并拉取快照/历史补偿；
2. TDengine：恢复写入；从 Kafka/Trade spool/checkpoint 重放 tick/Kline；按 revision 修正；
3. 深度：重拉 snapshot，丢弃旧增量，按 sequence 连续应用；
4. Kline：从 checkpoint/事件重放，按 `(symbol,type,interval,openTime,revision)` 幂等；
5. 若 Kline CLOSED 丢失，按 durable record 重建并向客户端补发/提示重拉；
6. 重新评估慢消费者/背压/连接数。

## 验证

- Ledger/Matching 未受影响；
- NATS/WS 恢复，快照校准无缺口/无重复；
- 深度 sequence 连续或已用新快照重置；
- Kline revision/watermark 正常，无重复累加成交量；
- 私有事件 cursor 可补偿；
- 客户端慢消费者/丢弃策略符合规范。

## 事后改进

- 明确 NATS 无 JetStream下哪些消息必须由 Kafka/TDengine 等持久化层重放；
- 明确 TDengine 版本/副本/备份/保留/写入规模；
- 补 NATS/TDengine/Push 故障演练；
- 补 Kline 历史修正/空窗口/Period 规则；
- 更新本 runbook 与 `09-open-questions/v2-open-items.md`。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §9–§13、§20、§24、§25.3、§27.4、§29.4。
- 相关：[market-data-and-push.md](../02-architecture/market-data-and-push.md)。
