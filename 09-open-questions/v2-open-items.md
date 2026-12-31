---
status: draft
owner: lead
updated: 2026-12-31
---

# V2 架构重构稿 · 待确认项

> 来源：V2 §29「待确认需求与关键决策」（30 项）。V2 已由 ADR-0020 冻结为下一阶段开发
> 基线（Q33）；以下按 V2 源文档登记，**未擅自拍板**。
> 已明确确认的子项：Ledger Multi-Raft 路线 A（ADR-0011）、MySQL Projection Checkpoint 进
> 状态机/Snapshot（ADR-0011）、Position B（ADR-0012）、继续支持 Hedge/Cross/Isolated
> （ADR-0013）。
> **2026-12-31 追加**：Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32 决议见 ADR-0014 至 ADR-0018；其中
> 用户命令流/256 币对一币对一分区、Matching Gateway、Matching eventId/Outbox 原则、
> userSequence 由 Ledger Apply 生成已确定方向/原则；Q30 `matching.execution-event` 仍为建议。
> 本页 V2 §29 的其余参数/协议仍 open，不因 V2 冻结自动关闭。

## 0. V2 架构冻结（Q33）— 已 resolved

用户已于 2026-12-31 决定：V2 作为下一阶段开发基线，见
[ADR-0020](../03-decisions/ADR-0020-v2-architecture-freeze.md)；ADR-0010 随之 approved。
V1.1 的 ADR-0002/0003/0004/0006 保持 deprecated。V2 §29 其余未决项仍 open，见下。

## 1. Ledger 核心决策（V2 §29.1）

1. **Ledger Multi-Raft Group 数量与拓扑**：已确认采用固定数量 JRaft Groups 承载多个
   virtual user shard；具体 Group 数、每组虚拟分片数、节点部署和迁移策略仍需压测确定
   （ADR-0011）。
2. **Ledger 持久化介质**：WAL 是否必须 fsync 后才确认冻结成功？是否允许 group commit？
   Snapshot 频率、日志保留、跨机房备份目标（ADR-0011）。
3. **Position 模型**：已确认 B（多独立仓位、positionId，ADR-0012）。
4. **MySQL「历史数据」边界**：只有历史流水/订单/成交，还是也保存当前账户/仓位只读投影？
   用户资产查询是否要求强一致？
5. **Ledger 故障恢复目标**：RPO=0 是否硬要求？RTO 目标？跨可用区还是跨地域复制？
6. **用户内顺序**：同一用户跨币对的订单/成交/资金费/强平事件是否必须全局串行？建议是必须；
   若是，需确定 userSequence 分配和跨 Kafka Topic 合流机制（与 ADR-0009 相关）。

> 源文档 §29.1 存在两个编号「4」，本页按原顺序保留并拆为第 4、5 项。

## 2. 订单和资金业务（V2 §29.2）

7. OMS 是否只做接入，还是保留订单查询投影/活动订单缓存？
8. 订单冻结按「每订单独立保证金 + 手续费预留」，还是 Cross Pool 统一预占？
9. 平仓订单是否锁定可平数量；是否允许多个 reduce-only 平仓订单并存？
10. 手续费预留按 Taker 最大费率，还是按用户可能的 Maker/Taker 费率区间？
11. 充值/提现/钱包划转由独立 Wallet Service 提供吗？Ledger 如何确认外部转账？
12. 订单状态查询需要强一致还是允许 MySQL 投影延迟？最大投影延迟是多少？

## 3. 撮合和结算（V2 §29.3）

12. Matching 仍确定使用 JRaft Multi-Raft、每币对一个 Group 吗？
13. Matching 是否输出完整深度增量和快照 API？深度推送档位/精度如何定义？
14. Trade 双边 Ledger Posting 采用最终一致，是否接受短暂一边完成、一边重试？
15. 成交结算由 Ledger 本身完成，还是独立 Settlement Service 将命令写入 Ledger？建议
    Ledger Apply 是最终结算边界。

## 4. 行情、TDengine、NATS（V2 §29.4）

16. Kline 是否继续用 Flink，还是改为 Java/Rust Market Data 内部聚合器？本稿按 Market Data
    聚合器设计，没有强制 Flink。
17. TDengine 版本、部署形态、replica/备份、数据保留周期和写入规模？
18. Kline 周期有哪些：1s、1m、5m、15m、1h、4h、1d？无成交窗口 sparse 还是 dense？
19. NATS 使用 Core NATS 还是 JetStream？哪些消息必须离线可重放？
    - **已决定：不启用 JetStream（ADR-0019）；持久化/重放由 Kafka/Raft WAL/Snapshot 承担。**
20. NATS 集群是否独立于 Kafka 集群部署？是否跨可用区？
21. WebSocket 目标连接数、每连接平均订阅数、头部币对更新频率、私有事件可靠性？

## 5. 风控与爆仓（V2 §29.5）

22. 当前继续支持 Hedge Mode + Cross/Isolated 吗？（已确认继续支持；并已确认同一
    userId + symbol + positionSide 可有多个独立 positionId。）
23. 全仓爆仓是否按用户级 Case 锁定全部 Cross 仓位？建议是。
24. 强平 IOC 是否有专用撮合优先级？价格保护、最大滑点、订单 TTL？
25. 破产价格、保险基金、ADL 的精确账务口径、排名公式和社会化损失政策？
26. Mark Price 不健康时，自动强平暂停还是使用备用源/保护价格？

## 6. 容量和运维（V2 §29.6）

27. 1 亿注册用户下 DAU、峰值在线、峰值下单 TPS、峰值成交 TPS、峰值 WS 连接数？
28. 256 币对成交分布是否高度倾斜？BTC/ETH 预计占比？（V2 原文写 500；2026-12-31 目标已改为 256，ADR-0014）
29. 交易历史、账本、订单、成交、Kline 的保存年限和合规要求？
30. 目标 RPO/RTO、可用区容灾和跨地域容灾要求？

## 与现有 Q 的关系

- V2 §29.1 的 Position B 关闭 Q17；MySQL Projection Checkpoint 由 ADR-0011 固化。
- V2 §29.2/§29.3 的订单冻结/平仓/手续费/钱包/Trade 双边一致等，扩展了 Q5/Q20 等；
- V2 §29.4 的 Kline/Flink/TDengine/NATS 是新增项，关联 Q6/Q30 与 ADR-0006（deprecated）；
- V2 §29.5 的清算/ADL/保险基金口径扩展 Q15；
- V2 §29.6 的容量/SLO 关联 Q7/Q16；
- V2 §29.1 的用户顺序项（源文档第 5 条、本页第 6 项）：ADR-0017 已明确 `userSequence` 只由
  Ledger Apply 生成；是否要全事件类型全局串行、跨 Topic 业务屏障仍待定义。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §29。
- 相关 ADR：ADR-0009、ADR-0010、ADR-0011、ADR-0012、ADR-0013、ADR-0014、ADR-0015、ADR-0016、ADR-0017、ADR-0018。
