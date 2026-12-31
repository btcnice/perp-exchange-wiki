---
status: draft
owner: TBD
updated: 2026-12-31
---

# 可观测性、监控与对账规范

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：新增 Ledger 指标、MySQL Projector 水位/重放、
> TDengine 写入/查询、NATS 发布/慢消费者/断线、WebSocket 重连等监控。V2 §27 给出了指标
> 清单。本页整理 V1.1 §18 与 V2 §27 的监控项，以及评审意见 V1 的可观测性要求。
> 具体阈值、告警级别、看板/日志留存等仍待定。

## 1. 监控维度

### 1.1 OMS

- 下单成功/拒绝率；
- 参数校验拒绝原因；
- 资金不足拒绝数；
- 用户订单计数器异常；
- Outbox NEW/IN_FLIGHT 数量和最老事件年龄；
- Outbox 重试次数、发布延迟。

### 1.2 Kafka

- Consumer Lag；
- Partition 分布；
- UnderReplicatedPartitions；
- ISR 变化；
- Produce/Fetch 延迟；
- Broker 磁盘、网络、请求队列；
- Rebalance 频率和耗时。

### 1.3 JRaft / Matching

- 每个 Group Leader 所在节点；
- Leader 变更次数；
- Raft Commit Index / Applied Index 差值；
- Apply 延迟；
- Snapshot 时间、大小和失败次数；
- 日志复制延迟；
- 各 Group 队列深度；
- 订单簿深度、订单数、撮合延迟；
- 待发布撮合事件数量；
- Group 健康状态和磁盘空间。

### 1.4 Settlement

- 每个 Partition Consumer Lag；
- 用户级事件积压；
- DB 事务耗时；
- 账户行锁等待；
- 幂等冲突次数；
- 结算失败/重试次数；
- 用户连续 Apply 水位落后量；
- Trade 两边结算不一致持续时间；
- Ledger 与余额对账差异。

### 1.5 V2 Ledger / Projector

- 每 Shard 命令 TPS、Apply P50/P95/P99；
- Raft commit/apply lag、WAL fsync latency、snapshot duration/size；
- 用户热点分布、单用户命令率、锁冲突/版本冲突；
- Reservation 总量、异常负数、账本不平衡数量；
- Ledger Outbox backlog、最老事件年龄；
- MySQL Projector lag、sequence gap、重放量；
- Projection Checkpoint 推进、epoch/fencing；
- Ledger vs MySQL / Matching vs Ledger / Ledger vs Wallet 对账差异。

### 1.6 V2 Market / TDengine / NATS / WS

- 外部行情源延迟/新鲜度/异常率；
- Index/Mark 计算延迟、版本推进、sourceHealth；
- Trade 到 Last/Kline 延迟；
- Kline watermark lag、迟到率、revision 次数；
- TDengine 写入延迟、查询 P99、存储增长、replica health；
- NATS publish/subscribe latency、slow consumer、dropped messages、reconnect；
- WebSocket 在线连接数、订阅数、fan-out/s、带宽、P99 推送延迟、慢客户端比例。

### 1.7 行情 / Push（V1.1 指标）

- 外部源到 Index/Mark 延迟、价格更新频率；
- Kline watermark lag、迟到率；
- 连接数、每节点订阅数、每 channel fan-out 数；
- 发送队列长度、丢弃数、写失败；
- P99 推送延迟、重连风暴；
- 慢客户端比例。

## 2. 资金对账（§18.5）

至少建立：

- Account balance 与 Ledger 累计变更对账；
- Reservation 原始金额与剩余/消耗/释放金额对账；
- Position 与 Position Ledger 对账；
- Trade 与双方 SettlementRecord 对账；
- OMS 活动订单计数器与实际活动订单数对账；
- Cross Pool 占用与 Reservation/Position 汇总对账。

运行手册见 [`../06-runbooks/reconciliation.md`](../06-runbooks/reconciliation.md)。

## 3. 全链路追踪与审计

- 现有 Wiki 约定：全链路 trace + 审计日志（不含凭据）；
- 源文档要求事件/风控决策携带版本、输入快照、来源位点；
- 交易、强平、ADL、保险基金、配置变更应可追溯；
- 审计日志不得包含密钥/凭据/真实资金数据。

## 4. 评审补充的建议

评审意见 V1「可观测性与运维」：

- SLO/RTO/RPO 定义；
- 端到端压测报告（不要只给 TPS）；
- 故障注入：Raft Leader、Kafka Broker、MySQL 主从、Redis、Flink、Push；
- 压测场景：256 币对、头部币对倾斜、极端行情、强平风暴、WebSocket 重连风暴；
- 多 AZ/DR、备份恢复、数据归档；
- 告警：水位、lag、fsync、快照、leader 变更、资金不平、风险延迟。

## 4.1 工程规范升级建议（P1-8）

来源：开发规范与约束汇总 §8A P1-8。

- TraceId/SpanId/CorrelationId；
- 结构化 JSON 日志；
- 指标命名规范；
- 业务事件与技术日志区分；
- 敏感字段脱敏；
- 日志保留期限；
- 审计日志不可篡改；
- 告警分级/通知渠道；
- 业务监控：OMS 下单成功率/拒单率/延迟；Matching 撮合延迟/排队/订单簿异常；Ledger apply lag/
  账务不平/重复率；Settlement 结算延迟/未完成 Posting；Liquidation 积压/执行失败/风险延迟；
  Market 行情计算延迟/数据缺口；WebSocket 活跃连接/慢消费者/丢消息；Withdrawal 审批积压/
  异常提币/签名失败。

强制监控至少包括（名称最终可统一，但语义必须存在）：

- `ledger_apply_lag`
- `ledger_projection_lag`
- `matching_outbox_pending`
- `matching_event_publish_lag`
- `settlement_unmatched_postings`
- `websocket_slow_consumer_count`
- `withdrawal_pending_review`

## 5. 阈值与处置（待定）

- 各指标告警阈值、等级、值班路由；
- 资金不平/对账差异的自动暂停范围；
- Outbox 积压/Consumer Lag 的自动降级策略；
- 水位落后、fsync 延迟、快照失败的告警；
- 风险计算延迟与 Mark 不健康告警；
- 审计日志/指标/追踪数据的保留期。

## 6. 不变量

- 所有资金相关事件与审计记录可关联（eventId、tradeId、businessId、版本）；
- 日志/监控不泄露密钥、凭据、真实资金数据；
- 资金/仓位权威在 MySQL，监控指标不能替代权威状态；
- 对账差异必须可定位到具体账户、流水和业务事件。

## 7. 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §10、§11、§12。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P1-8、§10 第 12/25 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §22.4、§27、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §11.3、§14.4、§18、§30.4。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-7、P0-10、P1、§四、§五。
- 现有 Wiki：`02-architecture/README.md`、`05-standards/README.md`。
