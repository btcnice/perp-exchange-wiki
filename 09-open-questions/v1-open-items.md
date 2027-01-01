---
status: draft
owner: lead
updated: 2027-01-01
requirement_status: Open
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Open Items
---

# V1 需求基线 · Open Items

> 需求状态：**Open**。以下为 V1 尚未冻结/后续待讨论的项，**不能当作已确认需求**，也不得实现为 Frozen。
> 关联：[V1 总览](../01-domain/v1/README.md)、[Liquidation Service](../01-domain/v1/liquidation-service.md)。

## 10. 明确暂不纳入 V1 / 不主动重开事项（Frozen negative scope）

## 10. 明确暂不纳入 V1 / 不主动重开事项

以下内容已明确暂不做，或本轮已结束：

-   不做 V1 动态 User Shard 扩容与迁移。
-   不做跨币对用户结算双边 Posting。
-   不把每次 Mark Price 更新写入 Ledger Raft。
-   不增加此前明确暂缓的 Mark Price 质量评估模块。
-   不将 WebSocket 模块重新纳入当前讨论，除非明确提出变更。
-   不将 Kline 模块重新纳入当前讨论，除非明确提出变更。
-   不在 Risk Engine 已冻结后主动重开其模块设计。
-   不将 MySQL 作为 Ledger 资金账务权威。
-   不让 Matching 直接修改 Ledger 资金或仓位。
-   不让 Risk Engine 直接执行强平或修改账户。
-   不把服务本地去重作为跨故障唯一正确性边界。
-   不使用 float/double 处理交易金额、价格和数量。

## 11. 尚未冻结 / 后续待讨论清单

## 11. 尚未冻结 / 后续待讨论清单

以下是当前已知缺口，不能当作已冻结需求。

### 11.1 Liquidation Service --- P0

1.  **强平执行调度策略**
    -   每次强平执行数量和批次；
    -   多仓位/多 Symbol 的执行顺序；
    -   执行优先级和公平性；
    -   部分强平的目标数量算法与停止条件。
2.  **强平订单完整生命周期**
    -   下单确认；
    -   Matching 拒绝；
    -   部分成交；
    -   IOC 未成交；
    -   撤单与撤单确认；
    -   超时与结果未知；
    -   重复执行命令的幂等处理。
3.  **每次成交后的风险复核**
    -   Matching Fill 与 Ledger Settlement 的关联；
    -   何时进入 SETTLING；
    -   Ledger 结算确认后何时 RECHECK；
    -   继续强平、完成、Insurance、ADL 的转换条件。
4.  **执行命令幂等体系**
    -   创建任务之外的 execution commandId；
    -   下单、撤单、重试、结算分别如何幂等；
    -   executionId / clientOrderId / exchangeOrderId 的关联关系。
5.  **多实例并发控制与 Fencing**
    -   多个 LS 实例如何领取任务；
    -   租约或分布式锁是否需要；
    -   旧 Worker 如何被 fencing；
    -   防止双 Worker 对同一任务重复下单。
6.  **失败与重试策略**
    -   重试分层、退避和上限；
    -   不可恢复错误；
    -   长时间未决任务；
    -   任务 FAILED 后如何恢复，不能错误解除强平义务。
7.  **Ledger 与 Matching 事实对账**
    -   Matching 已成交但 Ledger 尚未结算；
    -   Ledger 事件延迟/重复；
    -   LS 本地状态与 Ledger 状态不一致；
    -   Outbox/Kafka 恢复和补偿机制。

### 11.2 Liquidation Service --- P1

1.  LS 启动恢复与任务扫描的详细顺序。
2.  Inbox、Task、Execution 的保留周期和归档策略。
3.  保险基金与 ADL 的详细编排状态机和跨服务 Saga。
4.  长时间卡住任务的人工介入、审计和权限。
5.  监控指标、告警阈值、审计日志和运维操作。
6.  强平事件和命令的最终 Protobuf/Avro/JSON Schema、字段编号与兼容规则。

### 11.3 跨模块工程验收

1.  Raft 故障切换、旧 Leader fencing、Outbox 重放的故障注入测试。
2.  Ledger / Matching / LS 的端到端幂等与恢复测试。
3.  价格快照最大年龄、Cross 最大时间偏差、快照最大有效期的数值配置。
4.  `BufferRatio` 的回测、配置值与验收标准。
5.  TDengine 具体版本下的 schema/upsert 行为测试。
6.  Kafka 分区数、吞吐、保留时间、ISR 等生产配置。
7.  目标
    TPS、延迟和容量必须通过基准测试验证；当前未提供的压测结果不得写成已达成指标。

------------------------------------------------------------------------

## 与现有 V2 冻结基线的差异/冲突（保留原文，不自行裁决）

以下为 V1 需求与当前 Wiki 的 V2 冻结文档之间的不一致，按增量同步规则保留并报告，未合并：

1. **`matching.execution-event` 的状态**：V1 需求将其作为 Frozen 事件 Topic；V2 Q30 仍将
   `matching.execution-event` 列为建议方案，ADR-0018 仍 draft。V2 是否接受 V1 结论需另行拍板。
2. **Liquidation 命令通道**：V1 要求 LS 复用 `ledger.user-command`；V2 的 Topic 清单另有
   `liquidation.user-command`。两者命名/路由边界不一致，需确认是阶段差异还是需统一。
3. **V1 新增/使用的 Topic**：`market.mark-price`、`ledger.liquidation-event`、
   `ledger.position-risk-event`、`market.kline-event` 等在 V2 Topic 清单中未全部列出，需与
   V2 Topic 设计对齐。
4. **Matching 部署规模**：V1 写「3 台 Matching 机器」；V2 架构文档写 256 个 Matching Raft
   Group、每组 3 副本 = 768 个逻辑 Raft Node。需确认是不同阶段/部署口径，还是需要调整。
5. **V1 固定 3 个 User Shard + 1 个 Insurance Fund Group**：V2 文档未写死同一 Group 数；
   需确认 V1 固定分片与 V2 Multi-Raft 拓扑的对应关系。

> 冲突不自动改变 V1 Frozen 原文，也不自动改变 V2 已冻结文档；需用户/架构决策后另建 ADR 或
> 变更记录。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01，sha256 `76dff5d54915c7e0a54d9a01a79398005e8352c9f004cbb85aa136da13b39d8f`）。
- 相关 V2 文档：[02-architecture/kafka-topics.md](../02-architecture/kafka-topics.md)、
  [02-architecture/matching-cluster.md](../02-architecture/matching-cluster.md)、
  [ADR-0018](../03-decisions/ADR-0018-matching-execution-event.md)、
  [ADR-0020](../03-decisions/ADR-0020-v2-architecture-freeze.md)。
