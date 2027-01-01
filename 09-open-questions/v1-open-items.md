---
status: draft
owner: lead
updated: 2027-01-01
requirement_status: Open
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Open Items
---

# V1 需求基线 · Open Items

> 需求状态：**Open**。本文件只保留 V1 尚未冻结或部分冻结的事项；不得当作已确认需求，也不得实现为 Frozen。
> 已冻结内容见 [V1 总览](../01-domain/v1/README.md)、[Liquidation Service](../01-domain/v1/liquidation-service.md)。
> 本项目只维护 V1 需求基线；本文件不保留其他版本的需求对照。

## Open Items

### [V1-LS-OPEN-P0-001] 强平执行调度策略

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已确定部分强平优先、受保护 IOC 和风险/价格复查原则，但如何分批、排序和停止尚待讨论。
- **当前已确定内容**：
  - 部分强平优先于直接全仓清算；
  - 强平采用受保护 IOC，正常价格优先规则仍适用；
  - 风险参考使用 Mark Price，实际执行参考最新有效盘口，滑点保护必须生效；
  - Mark Price 或盘口 stale 时停止提交新的强平 IOC；
  - Ledger 是权威复核和账务/仓位结算边界，Risk Engine 只产生候选。
- **尚未确定的问题**：
  - 每次强平执行数量和批次；
  - 多仓位/多 Symbol 的执行顺序；
  - 执行优先级和公平性；
  - 部分强平的目标数量算法与停止条件。
- **依赖模块**：Risk Engine、Ledger、Matching、Market Data
- **验收标准**：待讨论（需形成可量化验收标准）

### [V1-LS-OPEN-P0-002] 强平订单完整生命周期

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结强平订单的执行来源和价格保护原则，但下单确认到撤单/超时的完整生命周期尚未讨论完。
- **当前已确定内容**：
  - 强平订单标记 `orderSource=LIQUIDATION`，进入对应 Symbol 的正常订单簿/撮合链路；
  - 强平采用受保护 IOC；每次提交强平订单前重新校验 Mark Price、盘口和价格保护；
  - Mark Price 或盘口不合格时暂停提交新的强平 IOC；
  - `LIQUIDATION_FILL_SETTLED` 表示 Ledger 已完成对应成交的资金和仓位结算，不等于 Matching 刚产生 Trade。
- **尚未确定的问题**：
  - 下单确认；
  - Matching 拒绝；
  - 部分成交；
  - IOC 未成交；
  - 撤单与撤单确认；
  - 超时与结果未知；
  - 重复执行命令的幂等处理。
- **依赖模块**：Matching、Ledger、Risk Engine
- **验收标准**：待讨论（需覆盖各状态的幂等/恢复验收）

### [V1-LS-OPEN-P0-003] 每次成交后的风险复核

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已有 SETTLING/RECHECKING/INSURANCE/ADL 流程节点，但成交结算与风险复核之间的转换条件尚未冻结。
- **当前已确定内容**：
  - LS 拥有独立持久化工作流状态机，主线包含 SETTLING、RECHECKING、INSURANCE、ADL；
  - Ledger 业务状态是强平业务状态唯一权威；LS 只维护本地编排状态；
  - 强平订单必须走正常撮合事实链路，Matching 不直接修改资金/仓位；
  - `LIQUIDATION_FILL_SETTLED` 表示 Ledger 结算完成。
- **尚未确定的问题**：
  - Matching Fill 与 Ledger Settlement 的关联；
  - 何时进入 SETTLING；
  - Ledger 结算确认后何时 RECHECK；
  - 继续强平、完成、Insurance、ADL 的转换条件。
- **依赖模块**：Matching、Ledger、Risk Engine、Insurance Fund
- **验收标准**：待讨论（需覆盖部分成交/失败/重试场景）

### [V1-LS-OPEN-P0-004] 执行命令幂等体系

- **状态**：OPEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结创建任务的 requestId/commandId 幂等，但强平执行、撤单、重试、结算等命令的幂等体系尚未讨论。
- **当前已确定内容**：
  - 创建任务使用 `requestId = "LIQ-CREATE:" + candidateEventId`；
  - 相同 requestId 返回第一次成功结果；同一活动强平 scope 返回同一 `liquidationId`；
  - 创建任务、强平保护、幂等记录和 Outbox 在同一次 Ledger Apply 完成；
  - 后续执行、撤单、结算命令需要独立 commandId 幂等体系，尚未冻结。
- **尚未确定的问题**：
  - 创建任务之外的 execution commandId；
  - 下单、撤单、重试、结算分别如何幂等；
  - executionId / clientOrderId / exchangeOrderId 的关联关系。
- **依赖模块**：Ledger、Matching、Risk Engine
- **验收标准**：待讨论（需定义稳定幂等键与重复处理规则）

### [V1-LS-OPEN-P0-005] 多实例并发控制与 Fencing

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已确定 Ledger 活动任务唯一性和服务重启恢复，但多 LS 实例如何领取任务、旧 Worker 如何被 fencing 尚未冻结。
- **当前已确定内容**：
  - Ledger StateMachine 保证同一强平范围最多一个活动任务；
  - LS 本地去重只能优化性能，不能作为唯一性正确性边界；
  - 服务重启后从未完成 Inbox、Task、Execution 恢复；
  - 重试不得产生重复经济效果。
- **尚未确定的问题**：
  - 多个 LS 实例如何领取任务；
  - 租约或分布式锁是否需要；
  - 旧 Worker 如何被 fencing；
  - 防止双 Worker 对同一任务重复下单。
- **依赖模块**：Ledger、MySQL、Matching
- **验收标准**：待讨论（需提供双 Worker/故障切换验证）

### [V1-LS-OPEN-P0-006] 失败与重试策略

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 FAILED 不解除强平义务、重试不得重复经济效果，但重试分层、退避、上限和恢复规则尚未冻结。
- **当前已确定内容**：
  - `FAILED` 是异常状态，不表示强平义务解除；
  - 失败时不得擅自释放保证金、恢复普通交易或取消强平保护；
  - 对不确定是否 Apply 的情况使用同一 commandId 退避重试/确认；
  - 超过重试阈值应告警，不能静默丢弃。
- **尚未确定的问题**：
  - 重试分层、退避和上限；
  - 不可恢复错误；
  - 长时间未决任务；
  - 任务 FAILED 后如何恢复，不能错误解除强平义务。
- **依赖模块**：Ledger、Matching、Risk Engine、Wallet
- **验收标准**：待讨论（需覆盖超时/重启/重复 Apply 场景）

### [V1-LS-OPEN-P0-007] Ledger 与 Matching 事实对账

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 Result/Business Event 分离和 eventId 幂等，但 Matching 成交、Ledger 结算与 LS 本地状态之间的完整对账/补偿尚未冻结。
- **当前已确定内容**：
  - Result 表示命令处理结果；Business Event 表示 Ledger 已发生的业务事实；
  - `ledger.liquidation-event` 由 Ledger Outbox 发布，LS 按 eventId 幂等消费；
  - 本地状态与 Ledger 不一致时以 Ledger 为准并重新对账；
  - LS 不得伪造 Ledger 状态或自行解除强平保护；
  - Matching 刚产生 Trade 不等于 Ledger 已完成结算。
- **尚未确定的问题**：
  - Matching 已成交但 Ledger 尚未结算；
  - Ledger 事件延迟/重复；
  - LS 本地状态与 Ledger 状态不一致；
  - Outbox/Kafka 恢复和补偿机制。
- **依赖模块**：Ledger、Matching、Kafka
- **验收标准**：待讨论（需覆盖对账差异发现与补偿闭环）

### [V1-LS-OPEN-P1-001] LS 启动恢复与任务扫描顺序

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结服务重启后从未完成 Inbox、Task、Execution 恢复，但恢复和扫描的详细顺序尚未讨论。
- **当前已确定内容**：
  - LS 使用 MySQL 的 `liquidation_task`、`liquidation_execution`、`liquidation_inbox`；
  - 服务重启后从未完成 Inbox、Task、Execution 恢复；
  - 本地状态以 Ledger 为准并重新对账。
- **尚未确定的问题**：
  - LS 启动恢复与任务扫描的详细顺序；
  - 恢复期间如何避免与在线 Worker 重复执行；
  - 扫描失败/中断后的恢复点。
- **依赖模块**：MySQL、Ledger
- **验收标准**：待讨论（需提供重启/中断恢复测试）

### [V1-LS-OPEN-P1-002] Inbox、Task、Execution 保留周期与归档

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 Inbox 必须保留足够长时间、Execution 追加历史，但具体保留周期和归档策略尚未冻结。
- **当前已确定内容**：
  - `liquidation_execution` 每次执行尝试一条记录，追加历史、不覆盖已发生事实；
  - Inbox 保留时间必须足够长，不能因短期清理使旧消息重新产生业务效果；
  - 不得持有 MySQL 长事务或行锁等待 Ledger 网络调用。
- **尚未确定的问题**：
  - Inbox、Task、Execution 的保留周期；
  - 归档策略、清理任务和恢复兼容性。
- **依赖模块**：MySQL、Ledger、Matching
- **验收标准**：待讨论（需结合恢复/审计需求给出周期）

### [V1-LS-OPEN-P1-003] 保险基金与 ADL 详细编排状态机与跨服务 Saga

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 Insurance Fund → ADL → 平台承担的处理顺序和 ADL 原则，但详细编排状态机与跨服务 Saga 尚未冻结。
- **当前已确定内容**：
  - 穿仓 deficit 按 non-recourse 风险负债处理；处理顺序 Insurance Fund → ADL → 平台承担剩余损失；
  - Insurance Fund 使用独立第 4 个 Ledger Group；V1 仅使用 USDT 保险基金账务；
  - ADL 按同一币对反向盈利仓位候选排名，score 使用 `P × L`；使用最新风险快照；Ledger 重新权威校验；
  - ADL 通过正常订单簿执行；跨 User Shard 采用 Saga/分步处理，不要求跨 Shard Raft 原子事务。
- **尚未确定的问题**：
  - 保险基金与 ADL 的详细编排状态机；
  - 跨服务 Saga 的失败/补偿/重试状态；
  - ADL 完整精确定义和边界公式的落地规范；
  - 长时间未决 Insurance/ADL 任务的恢复。
- **依赖模块**：Ledger、Insurance Fund Ledger、ADL、Matching
- **验收标准**：待讨论（需提供跨分片 Saga 故障注入验收）

### [V1-LS-OPEN-P1-004] 长时间卡住任务的人工介入、审计和权限

- **状态**：OPEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 尚未讨论长时间卡住任务的运维介入、审计和权限模型。
- **当前已确定内容**：无（尚未讨论）。
- **尚未确定的问题**：
  - 人工介入的触发条件、审批和操作边界；
  - 人工操作审计、权限与双人复核；
  - 人工介入后如何恢复自动流程。
- **依赖模块**：Ledger、Risk Engine、安全/权限、审计
- **验收标准**：待讨论（需给出权限矩阵和审计要求）

### [V1-LS-OPEN-P1-005] 监控指标、告警阈值、审计日志和运维操作

- **状态**：OPEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 尚未冻结 LS 的监控、告警、审计日志和运维操作规范。
- **当前已确定内容**：无（尚未讨论）。
- **尚未确定的问题**：
  - 监控指标；
  - 告警阈值；
  - 审计日志；
  - 运维操作流程。
- **依赖模块**：LS、Ledger、Matching、Oracle/Market Data、运维平台
- **验收标准**：待讨论（需给出指标/阈值/审计清单）

### [V1-LS-OPEN-P1-006] 强平事件和命令的最终 Schema、字段编号与兼容规则

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 Command/Result/Business Event 三类消息及主要字段，但最终序列化 Schema、字段编号和兼容策略尚未评审。
- **当前已确定内容**：
  - Command 走 `ledger.user-command`（Key=userId），命令类型 `CREATE_OR_GET_LIQUIDATION`；
  - Result 走 `ledger.user-result`（Key=userId），结果类别 `SUCCESS / REJECTED / RETRYABLE_ERROR`；
  - Business Event 走 `ledger.liquidation-event`（Key=userId）；
  - 三类消息带 `schemaVersion`；事件类型建议基线已列出；
  - 示例 JSON 只是字段基线，不能直接当作最终生产 Schema。
- **尚未确定的问题**：
  - 最终 Protobuf/Avro/JSON Schema；
  - 字段编号；
  - 兼容/升级规则；
  - 完整枚举表；
  - 跨 Topic 顺序假设的最终验证。
- **依赖模块**：Ledger、Matching、Kafka
- **验收标准**：待讨论（需通过 Schema 兼容性评审）

### [V1-XMOD-OPEN-001] Raft 故障切换、旧 Leader fencing、Outbox 重放故障注入测试

- **状态**：PARTIALLY_FROZEN
- **所属模块**：跨模块（Matching/Ledger/Kafka）
- **问题背景**：V1 已冻结 Raft Leader 安全边界、Outbox 至少一次和 eventId 幂等原则，但故障注入验收尚未形成。
- **当前已确定内容**：
  - Raft Term、Leader 身份和多数派提交构成最终安全边界；新旧 Leader 切换必须防止旧 Leader 继续产生有效业务输出；
  - Outbox 发布后收到 Kafka ACK，再推进持久化发布水位；只确认连续 sequence；at-least-once + eventId 幂等；
  - Kafka Offset、Raft Commit Index、Raft Applied Index、Business Apply Offset 不得混用。
- **尚未确定的问题**：
  - Raft 故障切换故障注入场景；
  - 旧 Leader fencing 的验收方法；
  - Outbox 重放/重复投递验收。
- **依赖模块**：Matching、Ledger、Kafka
- **验收标准**：待讨论（需形成可重复的故障注入用例）

### [V1-XMOD-OPEN-002] Ledger / Matching / LS 端到端幂等与恢复测试

- **状态**：PARTIALLY_FROZEN
- **所属模块**：跨模块（Ledger/Matching/LS）
- **问题背景**：V1 已有幂等、恢复和权威边界原则，但端到端测试范围与通过标准尚未冻结。
- **当前已确定内容**：
  - 所有写命令有稳定幂等 ID；事件按 eventId 幂等；
  - 服务重启/恢复完成前不得对外恢复服务；
  - LS 本地状态以 Ledger 为准；
  - 任何 FAILED/timeout 不得被误解释为强平义务解除。
- **尚未确定的问题**：
  - 端到端幂等测试矩阵；
  - 恢复测试场景与通过标准；
  - LS/Matching/Ledger 跨服务故障组合。
- **依赖模块**：Ledger、Matching、LS、Kafka、MySQL
- **验收标准**：待讨论（需定义端到端测试矩阵）

### [V1-XMOD-OPEN-003] 价格快照最大年龄、Cross 最大时间偏差、快照最大有效期

- **状态**：PARTIALLY_FROZEN
- **所属模块**：跨模块（LS/Price Ingress/Ledger/Market Data）
- **问题背景**：V1 已冻结 Mark Price 快照校验机制和 admission/执行前重新校验原则，但具体数值尚未配置。
- **当前已确定内容**：
  - 强平任务创建前 Price Ingress 校验 Mark Price 快照；Ledger Apply 使用命令固定输入做确定性检查；
  - 强平订单执行前重新获取并验证最新有效 Mark Price/盘口；
  - Cross 快照需覆盖全部有效 Cross 仓位，任一价格无效/过期/sequence gap 则整份快照不可用；
  - 最大快照有效期独立于单个 Mark Price 最大年龄。
- **尚未确定的问题**：
  - 单个 Mark Price 最大年龄；
  - Cross 多币对最大时间偏差；
  - 快照最大有效期；
  - 具体配置值和验收标准。
- **依赖模块**：Market Data、Price Ingress、Ledger、LS
- **验收标准**：待讨论（需通过回测/配置验收）

### [V1-XMOD-OPEN-004] BufferRatio 的回测、配置值与验收标准

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Engine / Liquidation Service
- **问题背景**：V1 已冻结健康度触发和恢复阈值公式，但 `BufferRatio` 数值未定。
- **当前已确定内容**：
  - `healthRatio = Equity / (MaintenanceMargin + FeeReserve)`；
  - 触发阈值 `healthRatio <= 1`；
  - 恢复阈值 `healthRatio >= 1 + BufferRatio`。
- **尚未确定的问题**：
  - `BufferRatio` 的回测方法；
  - 配置值；
  - 验收标准。
- **依赖模块**：Risk Engine、Ledger、LS
- **验收标准**：待讨论（需回测和配置验收）

### [V1-XMOD-OPEN-005] TDengine 版本相关 schema/upsert 行为测试

- **状态**：OPEN
- **所属模块**：Market Data / TDengine
- **问题背景**：V1 已确定 TDengine 使用时序行情/Kline 存储，但具体版本的 schema/upsert 行为尚未验证。
- **当前已确定内容**：
  - 行情历史时序数据使用 TDengine；
  - Kline 保存 8 个周期，查询只读已存储数据；
  - Kline 业务主键 `symbol + interval + openTime`。
- **尚未确定的问题**：
  - TDengine 具体版本；
  - schema/upsert 行为测试；
  - 与 Kline correction/revision 的兼容性。
- **依赖模块**：Market Data、Kline、TDengine
- **验收标准**：待讨论（需提供版本/写入/查询测试结果）

### [V1-XMOD-OPEN-006] Kafka 生产配置（非 symbol 主链 Topic）

- **状态**：PARTIALLY_FROZEN
- **所属模块**：跨模块（Kafka）
- **问题背景**：V1 已冻结 256 个 Symbol、每个 Symbol 一个 Kafka Partition；其他 Topic 的生产配置尚未冻结。
- **当前已确定内容**：
  - V1 规划 256 个 Symbol；每个 Symbol 对应一个 Kafka Partition；
  - 强平、用户命令、执行事件、行情等 Topic 名和 Key 已在 V1 需求基线列出；
  - Kafka ACK 只代表 Broker 确认，不代表 Ledger/Matching 业务 Apply 完成。
- **尚未确定的问题**：
  - 非 symbol 主链 Topic 的分区数；
  - 吞吐；
  - 保留时间；
  - ISR；
  - 其他生产配置。
- **依赖模块**：Kafka、Matching、Ledger、LS、Market Data
- **验收标准**：待讨论（需压测/容量评审）

### [V1-XMOD-OPEN-007] 目标 TPS、延迟和容量基准测试

- **状态**：OPEN
- **所属模块**：跨模块（容量/性能）
- **问题背景**：V1 尚未提供目标 TPS、延迟和容量压测结果，不能写成已达成指标。
- **当前已确定内容**：
  - 不将尚未验证的性能目标写成系统已达到的性能承诺；
  - 节点资源规划与故障后的容量承载必须通过实际压测验证。
- **尚未确定的问题**：
  - 目标 TPS；
  - 延迟目标；
  - 容量基准；
  - 压测场景与通过标准。
- **依赖模块**：Matching、Ledger、Kafka、Market Data、LS
- **验收标准**：待讨论（需提供基准测试报告）

## 附录 A：V1 明确暂不纳入 / 不主动重开（Frozen negative scope，非 Open）

以下内容为 V1 已冻结的范围边界，不属于 Open Items，不计入 Open 数量：

- 不做 V1 动态 User Shard 扩容与迁移。
- 不做跨币对用户结算双边 Posting。
- 不把每次 Mark Price 更新写入 Ledger Raft。
- 不增加此前明确暂缓的 Mark Price 质量评估模块。
- 不将 WebSocket 模块重新纳入当前讨论，除非明确提出变更。
- 不将 Kline 模块重新纳入当前讨论，除非明确提出变更。
- 不在 Risk Engine 已冻结后主动重开其模块设计。
- 不将 MySQL 作为 Ledger 资金账务权威。
- 不让 Matching 直接修改 Ledger 资金或仓位。
- 不让 Risk Engine 直接执行强平或修改账户。
- 不把服务本地去重作为跨故障唯一正确性边界。
- 不使用 float/double 处理交易金额、价格和数量。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01，sha256 `76dff5d54915c7e0a54d9a01a79398005e8352c9f004cbb85aa136da13b39d8f`）。
- 已冻结内容见 [V1 总览](../01-domain/v1/README.md)、[Liquidation Service](../01-domain/v1/liquidation-service.md)。
