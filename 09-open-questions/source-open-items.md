---
status: draft
owner: TBD
updated: 2026-12-31
---

# 架构基线 V1.1 · 源文档未决项

> 本页逐条保留架构基线 V1.1 自己列出的未决/必须确认项；不增删、不替团队拍板。
> **V2 更新（2026-12-31）**：V2 §29 新增 30 项待确认、Position B/MySQL Projection Checkpoint
> 等已确认子项，见 [v2-open-items.md](v2-open-items.md)。V1.1 的部分条目已被 V2 回应或取代，
> 本页保留历史；以 V2 当前文档为准。
> 相关补充见 [review-p0.md](review-p0.md)、[review-p1.md](review-p1.md)、
> [financial-gaps.md](financial-gaps.md)、[product-gaps.md](product-gaps.md)。

## 1. 架构基线 §19.4「仍需确定的事项」

1. 每个币对的 `qty_step` 是否确实等于 `min_order_qty`；
2. ADA 的 `price_precision=0.00001` 与 `tick_size=0.00010` 是否为原始规则本意；
3. 各币对正式 Risk Tier 的档位边界、最大杠杆、IMR、MMR、Maintenance Amount；
4. 各币对最大持仓量/风险限额；
5. 合约乘数是否全部为 1；
6. Mark Price、Index Price 的计算与异常保护规则；
7. 市价保护参考价采用 Mark、Index、Mid 或盘口报价中的哪一种；
8. 资金费率、结算周期、资金费率上下限和结算时点；
9. 清算费率是强平手续费、清算费用预留，还是保险基金相关费用；三者不能混为一谈；
10. 普通挂单 200 笔是否包括条件单、止盈止损单；当前设计建议条件单单独计数；
11. 用户跨币对结算顺序的统一序号分配机制；
    - 2026-12-27 已决定：用户串行、用户间并行，不额外引入跨币对全局排序（ADR-0009）；
      是否需要显式 `userSettlementSeq` 由实现决定；
12. 撮合成交事件 Outbox 的具体持久化实现，以及 Snapshot/日志恢复时如何确保待发布事件不丢；
13. Kafka Partition 数、Broker 规格、Retention、压测目标；
    - 2026-12-27 已决定订单入口 256 Partition；2026-12-31 目标改为 256 币对/256 分区
      一币对一分区（ADR-0014）；
      Broker 规格、Retention、压测目标仍待定；
14. MySQL 分片数量、用户路由表、连接池预算和扩容迁移方案。

## 2. 架构基线「必须在正式开发前确认」

1. 500 币对完整 Symbol Config、Qty Step、价格精度、最小名义价值、最大数量和保护参考价；
   - 2026-12-31 目标改为 256 币对（ADR-0014）；本条历史原文保留；
2. 正式 Risk Tier：每档名义价值、最大杠杆、IMR、MMR、Maintenance Amount、最大持仓量；
3. Cross/Isolated Equity 的完整资金口径，包括费用、资金费、冻结用途、未成交订单预占；
4. Index Price 多源清单、权重、最低有效源数、偏离/超时规则；Mark Price 算法和熔断策略；
5. 预警、限制新增风险、强平触发、梯度目标、最大滑点、强平手续费和保险基金规则；
6. ADL 排名公式、候选人资格、执行价格规则、剩余穿仓损失处置政策；
7. 用户结算跨币对事件的统一排序/协调策略；userSettlementSeq 的生成位置和失败阻塞处理；
   - 2026-12-27 已决定：用户串行、用户间并行，不额外引入跨币对全局排序（ADR-0009）；
     失败阻塞处理仍待设计；
8. Kafka Partition 路由表、Topic retention、Broker 容量、头部币对隔离方案；
   - 2026-12-27 已决定订单入口 256 Partition；2026-12-31 目标改为 256 币对/256 分区
     一币对一分区（ADR-0014）；路由表、retention、Broker 容量、头部币对隔离仍待定；
9. JRaft GroupManager 的具体实现、事件 Outbox 与 Raft 日志/Snapshot 的原子恢复方案、
   成员变更流程；
10. 1 亿注册用户的 DAU、峰值在线、峰值下单率、峰值成交率、消息大小、历史数据保留和
    RTO/RPO 目标；
11. 数据库分片数量、虚拟分片迁移、订单/流水归档和全局查询索引方案；
12. 法规/合规要求的数据保留、审计和用户通知规则。

## 3. 说明

- §19.4 与「必须在正式开发前确认」存在重叠（如 Risk Tier、Kafka/MySQL 容量、用户结算顺序、
  Outbox 实现等），保留两处原文以便追溯。
- 以下事项已被 V1.1 架构基线明确标注为「已确认」，不属于本页未决项：合约类型、持仓模式、
  保证金模式、钱包/合约账户边界、MySQL 资金权威、按 userId 分片结算、每 symbol 一个 JRaft
  Group、风控模式 A、梯度减仓 A、ADL A、行情/K 线分工等；见 ADR-0002 至 ADR-0007。
  **其中 MySQL 资金权威/独立 Settlement/Flink Kline 已被 V2 取代（ADR-0002/0003/0004/0006
  deprecated）；V2 已确认项见 ADR-0011/0012/0013。**
- 资金费率在源文档中没有设计，只出现在未决清单；评审将其列为 P0-6。见
  [funding.md](../01-domain/funding.md)。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §19.4、「最终架构基线」的「必须在正式开发前确认」、§30.5。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §29、§30（V2 open items 的完整清单）。
