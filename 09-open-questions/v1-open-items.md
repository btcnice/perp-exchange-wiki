---
status: draft
owner: lead
updated: 2027-01-02
requirement_status: Open
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / Open Items
---

# V1 需求基线 · Open Items

> 需求状态：**Open**。本文件只保留 V1 尚未冻结或部分冻结的事项；不包含已冻结需求正文。
> 最近基线：**V1 Frozen Requirements 1.0 / 2027-01-02**。
> 已冻结需求见 [FROZEN / RESOLVED 索引](#frozen--resolved-索引) 及详细规范页面。

## 状态定义

- **OPEN**：尚未讨论或尚未作出决定。
- **PARTIALLY_FROZEN**：原则已冻结，但参数/验收/实现细节仍待讨论。
- **FROZEN**：已明确讨论并正式冻结，原则上不留在 Open Items；本文件只保留索引。

## OPEN

### [V1-LS-OPEN-P1-005] 监控指标、告警阈值、审计日志和运维大盘

- **状态**：OPEN
- **所属模块**：Liquidation Service / Risk Recovery Saga
- **问题背景**：V1 尚未冻结 LS、Saga 和 ADL Scheduler 的监控指标、告警阈值、审计日志和运维大盘。
- **当前已确定内容**：无（尚未讨论）。
- **尚未确定的问题**：
  - 监控指标；
  - 告警阈值；
  - 审计日志；
  - 运维大盘。
- **依赖模块**：LS、Saga、ADL Scheduler、Ledger、Matching、Market Data
- **验收标准**：待讨论（需给出指标/阈值/审计清单）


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

### [V1-SAGA-OPEN-009] Kafka Key 与 Payload 定位字段一致性

- **状态**：OPEN
- **所属模块**：Risk Recovery Saga / 消息协议
- **问题背景**：V1 已冻结消息协议和 Kafka Key 路由原则，但 `userId`、`symbol`、`sagaId` 等定位字段与 Kafka Key 的校验规则尚未定义。
- **当前已确定内容**：
  - 消息协议已有 Kafka Key 路由和 Envelope/Payload 规范；
  - 生产/消费必须使用稳定业务 ID 幂等。
- **尚未确定的问题**：
  - `userId`、`symbol`、`sagaId` 等定位字段与 Kafka Key 的校验规则；
  - 不一致时的处理（拒绝/告警/重试）及责任方。
- **依赖模块**：LS、Kafka、消息协议
- **验收标准**：待讨论（需定义 Key/Payload 校验与测试用例）

### [V1-SAGA-OPEN-010] Retry Policy 治理流程

- **状态**：OPEN
- **所属模块**：Risk Recovery Saga / Retry Policy
- **问题背景**：V1 已冻结 Retry Policy 的 Part/Attempt 状态与激活规则的一部分，但审批角色、灰度、生效确认、回滚判据和审计流程尚未确定。
- **当前已确定内容**：
  - Retry Policy 版本化、快照、哈希和激活屏障相关需求已冻结；
  - Retry Policy 多实例分发和激活屏障仍是待讨论项。
- **尚未确定的问题**：
  - 审批角色；
  - 灰度与生效确认；
  - 回滚判据；
  - Retry Policy 治理审计流程。
- **依赖模块**：LS、Saga、配置/发布、审计
- **验收标准**：待讨论（需定义治理流程与审计要求）

## PARTIALLY_FROZEN

### [V1-LS-OPEN-P1-002] Inbox、Task、Execution、Command 保留周期与归档

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 Inbox 必须保留足够长时间、Execution 追加历史，但具体保留周期和归档策略尚未冻结。
- **当前已确定内容**：
  - `liquidation_execution` 每次执行尝试一条记录，追加历史、不覆盖已发生事实；
  - Inbox 保留时间必须足够长，不能因短期清理使旧消息重新产生业务效果；
  - 不得持有 MySQL 长事务或行锁等待 Ledger 网络调用。
- **尚未确定的问题**：
  - Inbox、Task、Execution、Command 的保留周期；
  - 归档策略、清理任务和恢复兼容性。
- **依赖模块**：MySQL、Ledger、Matching
- **验收标准**：待讨论（需结合恢复/审计需求给出周期）

### [V1-LS-OPEN-P1-004] 人工运维告警等级、审批流程落地细节和审计保留周期

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service / Risk Recovery Saga
- **问题背景**：V1 已冻结人工运维允许/禁止操作和角色模型，但告警等级、审批流程落地和审计保留周期尚未确定。
- **当前已确定内容**：
  - 允许操作：QUERY_STATUS、RECONCILE、RETRY_COMMAND、REPLAY_EVENT、RESUME_SAGA、PAUSE_SAGA；
  - 禁止直接修改权威金额、手动改 Saga 为 COMPLETED、绕过 ADL 终止条件、用新身份替代 UNKNOWN 原命令、绕过 Fencing Token；
  - 角色：Observer、Operator、Approver；RESUME_SAGA 双人审批；
  - 人工只能改变执行控制，不能伪造或改写业务事实。
- **尚未确定的问题**：
  - 人工运维告警等级；
  - 审批流程落地细节；
  - 审计保留周期。
- **依赖模块**：LS、Ledger、Insurance Fund、安全/权限、审计
- **验收标准**：待讨论（需给出权限矩阵和审计保留要求）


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

### [V1-LS-OPEN-P1-007] 强平命令 ID 最终编码、数据库字段与唯一索引

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Liquidation Service
- **问题背景**：V1 已冻结 Task/Execution/Command/ClientOrder/ExchangeOrder/FillEvent 等身份层次，但最终编码、数据库字段和唯一索引仍待实现设计。
- **当前已确定内容**：
  - `liquidationId`、`executionId`、`commandId`、`clientOrderId`、`exchangeOrderId`、`fillEventId` 的身份职责已区分；
  - Matching 负责订单创建幂等；Ledger 负责 fillEventId 成交账务幂等；LS 不自行结算成交。
- **尚未确定的问题**：
  - ID 最终编码格式；
  - 数据库字段；
  - 数据库唯一索引。
- **依赖模块**：LS、Ledger、Matching、MySQL
- **验收标准**：待讨论（需给出 ID 编码与唯一约束设计）


### [V1-LS-OPEN-P1-008] Saga、Lease 与重试超时参数

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga / Liquidation Service
- **问题背景**：V1 已冻结 Saga 状态机、UNKNOWN/重试/BLOCKED 原则和 Lease 使用数据库时间、Fencing Token 原则，但具体超时/重试/续租参数尚未冻结。
- **当前已确定内容**：
  - Saga 状态流和 `BLOCKED` 异常处理已冻结；
  - 命令超时进入 UNKNOWN，步骤超时触发恢复检查，Saga 超时告警/升级、不自动终止；
  - 技术异常有界指数退避；达到重试限制进入 BLOCKED；
  - Lease 使用 MySQL 数据库时间，续租校验 ownerId/Token，接管递增 Token，续租失败立即停止新调度。
- **尚未确定的问题**：
  - Saga 各命令、步骤、整体超时阈值；
  - Saga 有界重试次数和指数退避参数；
  - Lease 时长、续租间隔、故障接管等待参数。
- **依赖模块**：LS、MySQL、Ledger、Kafka
- **验收标准**：待讨论（需回测/故障演练给出参数）


### [V1-LS-OPEN-P1-009] ADL Scheduler 数据库、Lease SQL 与 Fencing 实现细节

- **状态**：PARTIALLY_FROZEN
- **所属模块**：ADL Symbol FIFO Scheduler
- **问题背景**：9 项 ADL Symbol Scheduler 业务需求已冻结，但数据库最终 Schema、SQL 原子性、隔离级别和 Token 实现细节尚未冻结。
- **当前已确定内容**：
  - 同 Symbol 严格 FIFO，队首 BLOCKED 不自动跳过；
  - 入队由 `bankruptcyId` 幂等，`queueSequence` 由 MySQL 持久化序列分配；
  - 入队/序列分配/队列记录/Outbox 同一 MySQL 事务；
  - Scheduler Fencing 作用域为 `symbol`，与 Saga `sagaId` Fencing 分开；
  - Lease 使用数据库时间，续租/接管校验 ownerId/Token。
- **尚未确定的问题**：
  - ADL Scheduler 数据库最终 Schema、索引和 SQL；
  - Lease 获取、续租、释放、接管的具体原子 SQL 与隔离级别验证；
  - Fencing Token 溢出保护、持久化字段类型及验证实现；
  - FIFO 入队并发、重复事件和事务失败验收。
- **依赖模块**：LS、ADL Engine、Ledger、MySQL
- **验收标准**：待讨论（需提供并发/事务失败/隔离级别测试）


### [V1-LS-OPEN-P1-010] ADL Scheduler 故障演练与监控阈值

- **状态**：PARTIALLY_FROZEN
- **所属模块**：ADL Symbol FIFO Scheduler
- **问题背景**：V1 已冻结 Scheduler/Lease/Fencing/Reconciliation 业务规则，但故障演练和监控阈值尚未确定。
- **当前已确定内容**：
  - Scheduler 内部 Reconciliation Worker 负责 Saga/Scheduler 状态一致性；
  - 无法确认的状态一律阻塞，不推进 FIFO；
  - Scheduler 崩溃、网络分区、MySQL 不可用、旧 Worker 恢复时必须核对持久化状态和 Token。
- **尚未确定的问题**：
  - Scheduler 崩溃、网络分区、MySQL 不可用、旧 Worker 恢复等故障演练；
  - 队首阻塞时间、队列长度、Lease 续租失败、Reconciliation 异常等监控阈值。
- **依赖模块**：ADL Scheduler、Saga、MySQL、LS、监控平台
- **验收标准**：待讨论（需故障演练报告与阈值配置）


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

### [V1-XMOD-OPEN-008] 强平 IOC 与 ADL 安全上限执行参数

- **状态**：PARTIALLY_FROZEN
- **所属模块**：跨模块（Liquidation Execution / ADL）
- **问题背景**：V1 已冻结强平执行调度原则、IOC/滑点保护原则和 ADL `POLICY_LIMIT_REACHED` 终止类型，但具体执行参数尚未冻结。
- **当前已确定内容**：
  - 同一 Task 串行执行，分批 IOC，下一笔 IOC 等待上一笔 Completion Barrier；
  - 新 IOC 前检查 Mark Price、盘口和滑点保护；
  - ADL 合法终止类型包括 `RECOVERY_COMPLETED`、`CANDIDATES_EXHAUSTED`、`POLICY_LIMIT_REACHED`；达到安全限制后剩余部分进入平台损失。
- **尚未确定的问题**：
  - 强平执行次数；
  - 单次执行总时长；
  - 单笔 IOC 数量；
  - 滑点保护具体参数；
  - ADL `POLICY_LIMIT_REACHED` 对应的具体安全执行上限。
- **依赖模块**：LS、Risk Engine、Ledger、Matching、ADL Engine
- **验收标准**：待讨论（需回测/风控验收）


### [V1-SAGA-OPEN-001] Retry Policy 多实例分发与激活屏障

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga / Retry Policy
- **问题背景**：Retry Policy 的版本化、快照/哈希/激活相关需求已冻结，但多 LS 实例如何确认策略版本一致、旧实例如何阻止创建新 Attempt、切换失败与回滚尚未确定。
- **当前已确定内容**：
  - Retry Policy 版本化、快照、哈希与激活需求已作为 Frozen Requirement 存在；
  - 策略切换必须可审计、可确认，不能创建新 Attempt 的旧实例需被阻止。
- **尚未确定的问题**：
  - 所有 LS 实例如何确认策略版本一致；
  - 旧实例如何阻止创建新 Attempt；
  - 切换失败与回滚机制。
- **依赖模块**：LS、Saga、MySQL、Kafka、配置发布
- **验收标准**：待讨论（需多实例切换/回滚测试）

### [V1-SAGA-OPEN-002] 各业务 Step 的具体 Retry Policy

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga
- **问题背景**：通用 Retry Policy 规则已冻结，但 Insurance Coverage、ADL Recovery、Platform Loss 各自允许的拒绝码、最大业务 Attempt、审批条件和副作用核查条件尚未确定。
- **当前已确定内容**：
  - 通用 Retry Policy 需求已冻结；
  - 保险赔付、ADL Recovery、平台损失处理顺序与权威边界已冻结。
- **尚未确定的问题**：
  - Insurance Coverage 的具体 Retry Policy；
  - ADL Recovery 的具体 Retry Policy；
  - Platform Loss 的具体 Retry Policy；
  - 各业务 Step 的拒绝码、最大业务 Attempt、审批条件和副作用核查条件。
- **依赖模块**：Saga、Insurance Fund、ADL Engine、Ledger
- **验收标准**：待讨论（需按业务 Step 给出策略）

### [V1-SAGA-OPEN-003] Saga/Inbox/Outbox/Lease/审计表完整 DDL

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga
- **问题背景**：Saga 状态、Step、Attempt、Inbox、Outbox、Lease 等模型与原则已冻结，但完整数据库 DDL、字段、索引和归档方案尚未冻结。
- **当前已确定内容**：
  - Saga 状态、Step/Attempt、Inbox/Outbox、Lease 的业务模型与一致性约束已冻结；
  - Saga 状态、Step、Attempt、Inbox、Outbox 由 LS MySQL 本地事务管理。
- **尚未确定的问题**：
  - `saga_step`、`saga_step_attempt`、Inbox、Outbox、Lease、审计表的完整字段；
  - 索引；
  - 归档方案。
- **依赖模块**：LS、MySQL、Saga
- **验收标准**：待讨论（需经 DDL/容量/并发评审）

### [V1-SAGA-OPEN-004] 正式消息契约（messageType/完整 JSON Schema/正反例）

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga / 消息协议
- **问题背景**：消息协议基础、异常、重放、Idempotency 等原则已冻结，但每种 COMMAND/EVENT 的正式 messageType、完整 JSON Schema 和正反例尚未冻结。
- **当前已确定内容**：
  - 消息 Schema 格式、Envelope、版本兼容、时间戳、数值、枚举、Kafka Key 路由、Unknown 字段兼容等已冻结；
  - 错误码治理主题已结束。
- **尚未确定的问题**：
  - 每种 COMMAND/EVENT 的正式 messageType；
  - 完整 JSON Schema；
  - 正反例。
- **依赖模块**：LS、Matching、Ledger、Kafka、消息 Schema CI
- **验收标准**：待讨论（需 Schema CI/兼容性评审）

### [V1-SAGA-OPEN-005] Inbox 与对账契约

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga
- **问题背景**：Inbox 登记、幂等、顺序和事务原则已冻结，但重复/乱序/版本缺口处理、权威查询接口和对账协议尚未确定。
- **当前已确定内容**：
  - 外部事件使用 eventId 幂等并先登记 saga_inbox；
  - Inbox 登记、Saga 状态、Step/Attempt 更新和下一步 Outbox 在同一 MySQL 事务；
  - Kafka 至少一次，不依赖 Exactly Once。
- **尚未确定的问题**：
  - 重复、乱序、版本缺口的处理；
  - 权威查询接口；
  - 对账协议。
- **依赖模块**：LS、MySQL、Ledger、Insurance Fund、Kafka
- **验收标准**：待讨论（需对账/乱序/重复测试）

### [V1-SAGA-OPEN-006] Outbox 验收参数

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga / Outbox
- **问题背景**：Outbox 至少一次、重试、幂等和版本绑定原则已冻结，但最大重试次数/时长、退避参数、Lease 时长、扫描批次等验收参数尚未确定。
- **当前已确定内容**：
  - Outbox 异步发布、失败可重试、不确定成功允许重复投递；
  - 下游使用稳定业务 ID 幂等；
  - 不依赖 Kafka 端到端 Exactly Once。
- **尚未确定的问题**：
  - 最大重试次数/时长；
  - 退避参数；
  - Lease 时长；
  - 扫描批次。
- **依赖模块**：Saga、MySQL、Kafka
- **验收标准**：待讨论（需故障演练/压测参数）

### [V1-SAGA-OPEN-007] Attempt/Retry Policy 保留与归档实现

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga
- **问题背景**：永久保留约束下的 Attempt/Retry Policy 冷热分层、密钥版本和归档恢复 SLA 尚未实现设计。
- **当前已确定内容**：
  - Retry Policy/Attempt 相关数据保留约束已提出；
  - 不得因清理导致旧事件重新产生业务效果。
- **尚未确定的问题**：
  - 永久保留约束下的冷热分层；
  - 密钥版本；
  - 归档恢复 SLA。
- **依赖模块**：LS、MySQL、归档/审计
- **验收标准**：待讨论（需归档恢复演练）

### [V1-SAGA-OPEN-008] Saga/Retry Policy 故障演练与验收标准

- **状态**：PARTIALLY_FROZEN
- **所属模块**：Risk Recovery Saga
- **问题背景**：Saga/Retry Policy 的崩溃点、并发、重复乱序消息、Fencing 冲突、策略切换与重启等量化阈值尚未确定。
- **当前已确定内容**：
  - Saga 状态机、Fencing、Inbox/Outbox、Retry Policy 激活等原则已冻结；
  - 系统不依赖 Exactly Once，采用至少一次 + 幂等。
- **尚未确定的问题**：
  - 崩溃点演练；
  - 并发与重复/乱序消息演练；
  - Fencing 冲突演练；
  - 策略切换与重启演练；
  - 量化验收阈值。
- **依赖模块**：LS、Saga、MySQL、Kafka、监控/演练平台
- **验收标准**：待讨论（需制定演练矩阵与通过标准）

## FROZEN / RESOLVED 索引

以下为 2027-01-02 基线新增的 37 个已冻结需求及 2027-01-01 历史冻结需求索引。正文在对应详细页面。

### 2027-01-02 冻结需求（37 个）

| 需求 ID | 名称 | 基线 | 详细文档 |
|---|---|---|---|
| `LIQUIDATION-EXECUTION-COMMAND-IDEMPOTENCY-001` | 强平执行命令幂等 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-ORDER-AUTHORIZATION-001` | 强平订单创建与授权 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-MATCHING-ORDER-EVENT-PROTOCOL-001` | 强平订单事件协议 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-ORDER-UNKNOWN-RESULT-001` | 提交超时与 UNKNOWN | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-CANCEL-FILL-RACE-001` | 撤单与成交竞态 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-EXECUTION-COMPLETION-BARRIER-001` | Execution 完成屏障 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-TASK-EXECUTION-BLOCKED-001` | Task 与 Execution 分离 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-WORKER-FENCING-001` | LS 多实例 Fencing | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-EXECUTION-SCHEDULING-001` | 强平执行调度 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-POST-EXECUTION-RISK-RECHECK-001` | 成交后风险复核 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-FAILURE-RETRY-POLICY-001` | 失败分类与重试 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-LEDGER-MATCHING-RECONCILIATION-001` | Ledger / Matching 对账 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-SERVICE-STARTUP-RECOVERY-001` | LS 启动恢复 | 2027-01-02 | [liquidation-execution.md](../01-domain/v1/liquidation-execution.md) |
| `LIQUIDATION-RISK-RECOVERY-SAGA-OWNERSHIP-001` | Saga 模块归属 | 2027-01-02 | [bankruptcy-insurance-adl.md](../01-domain/v1/bankruptcy-insurance-adl.md) |
| `BANKRUPTCY-RECORD-CREATION-001` | Bankruptcy 创建 | 2027-01-02 | [bankruptcy-insurance-adl.md](../01-domain/v1/bankruptcy-insurance-adl.md) |
| `INSURANCE-FUND-BANKRUPTCY-COVERAGE-001` | Insurance Fund 赔付 | 2027-01-02 | [bankruptcy-insurance-adl.md](../01-domain/v1/bankruptcy-insurance-adl.md) |
| `ADL-BANKRUPTCY-RECOVERY-COORDINATION-001` | ADL Recovery 协同 | 2027-01-02 | [bankruptcy-insurance-adl.md](../01-domain/v1/bankruptcy-insurance-adl.md) |
| `BANKRUPTCY-PLATFORM-LOSS-ACCOUNTING-001` | 平台承担剩余穿仓损失 | 2027-01-02 | [bankruptcy-insurance-adl.md](../01-domain/v1/bankruptcy-insurance-adl.md) |
| `ADL-RECOVERY-COVERAGE-AGGREGATION-001` | ADL 覆盖金额跨 Shard 汇总 | 2027-01-02 | [bankruptcy-insurance-adl.md](../01-domain/v1/bankruptcy-insurance-adl.md) |
| `RISK-RECOVERY-SAGA-STATE-MACHINE-001` | Saga 状态机与持久化恢复 | 2027-01-02 | [risk-recovery-saga.md](../01-domain/v1/risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-EVENT-RELIABILITY-001` | Inbox / Outbox 可靠性 | 2027-01-02 | [risk-recovery-saga.md](../01-domain/v1/risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-WORKER-FENCING-001` | Saga Worker Fencing | 2027-01-02 | [risk-recovery-saga.md](../01-domain/v1/risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-TIMEOUT-RETRY-001` | 超时、重试和 UNKNOWN | 2027-01-02 | [risk-recovery-saga.md](../01-domain/v1/risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-OPERATIONS-001` | 人工介入与运维权限 | 2027-01-02 | [risk-recovery-saga.md](../01-domain/v1/risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-COMPENSATION-POLICY-001` | 正向恢复，不自动回滚 | 2027-01-02 | [risk-recovery-saga.md](../01-domain/v1/risk-recovery-saga.md) |
| `ADL-CONCURRENT-RECOVERY-POSITION-RESERVATION-001` | 并发 Recovery 仓位预留 | 2027-01-02 | [adl-position-reservation.md](../01-domain/v1/adl-position-reservation.md) |
| `ADL-REDUCE-ONLY-ORDER-RESERVATION-001` | 普通平仓与 ADL 共享预留 | 2027-01-02 | [adl-position-reservation.md](../01-domain/v1/adl-position-reservation.md) |
| `ADL-REDUCE-ONLY-RESERVATION-LIFECYCLE-001` | 减仓预留生命周期 | 2027-01-02 | [adl-position-reservation.md](../01-domain/v1/adl-position-reservation.md) |
| `ADL-SYMBOL-RECOVERY-SCHEDULING-001` | Symbol FIFO 调度 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-FENCING-001` | Symbol 级调度执行权 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-BLOCKED-HEAD-OF-LINE-001` | 队首阻塞 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-QUEUE-ENQUEUE-IDEMPOTENCY-001` | FIFO 入队原子性与幂等 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-QUEUE-START-ATOMICITY-001` | 队首启动原子性 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-QUEUE-COMPLETION-ADVANCEMENT-001` | 完成与队列释放 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-SAGA-CONSISTENCY-001` | Scheduler / Saga 状态一致性 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-RECONCILIATION-001` | Scheduler / Saga 对账 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |
| `ADL-SYMBOL-LEASE-LIFECYCLE-001` | Lease 生命周期、续租与接管 | 2027-01-02 | [adl-symbol-scheduler.md](../01-domain/v1/adl-symbol-scheduler.md) |

### 2027-01-02 Risk Recovery Saga 冻结需求（81 个）

| 需求 ID | 详细文档 | 基线 |
|---|---|---|
| `MESSAGE-SCHEMA-FORMAT-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-ENVELOPE-STANDARD-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-SCHEMA-VERSION-COMPATIBILITY-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-TIMESTAMP-STANDARD-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-FINANCIAL-NUMERIC-FORMAT-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-NULL-DEFAULT-SEMANTICS-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-ENUM-STANDARD-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-BUSINESS-IDEMPOTENCY-SEPARATION-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-KAFKA-KEY-ROUTING-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-JSON-SCHEMA-STANDARD-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-UNKNOWN-FIELD-COMPATIBILITY-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-SCHEMA-CI-COMPATIBILITY-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-PROTOCOL-ERROR-DLQ-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-DLQ-REPLAY-IDENTITY-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-KIND-CLASSIFICATION-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-COMMAND-EVENT-CORRELATION-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-COMMAND-UNKNOWN-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-EVENT-FACT-SNAPSHOT-SEPARATION-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-EVENT-ORDERING-VERSION-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-EVENT-AUTHORITY-REGISTRY-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-PRODUCER-IDENTITY-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-ENVELOPE-REQUIRED-FIELDS-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-EVENT-ID-REQUIREMENT-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-BUSINESS-CONTEXT-PLACEMENT-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-COMMAND-ID-PLACEMENT-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-EVENT-CAUSATION-SEMANTICS-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-CORRELATION-ID-LIFECYCLE-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-TRACE-ID-LIFECYCLE-001` | [message-protocol.md](../01-domain/v1/message-protocol.md) | 2027-01-02 |
| `MESSAGE-ID-GENERATION-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-SAGA-ID-LIFECYCLE-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-ID-OUTBOX-ATOMICITY-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-RESULT-SEMANTICS-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-IDEMPOTENCY-SCOPE-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-REQUEST-FINGERPRINT-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-CANONICALIZATION-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-REQUEST-HASH-FORMAT-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-IDEMPOTENCY-RETENTION-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-IDEMPOTENCY-STATE-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-COMMAND-PROCESSING-RECOVERY-001` | [message-id-outbox-idempotency.md](../01-domain/v1/message-id-outbox-idempotency.md) | 2027-01-02 |
| `MESSAGE-BUSINESS-REJECTION-ERROR-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-CODE-REGISTRY-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-BUSINESS-REJECTION-RETRY-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-REJECTION-EVENT-PAYLOAD-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-REJECTION-ATOMICITY-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-REJECTION-CONTEXT-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-REJECTION-AUTHORITY-VERSION-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-RETRYABILITY-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-OWNERSHIP-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-SEVERITY-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-DEFAULT-ACTION-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-REGISTRY-DISTRIBUTION-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-UNKNOWN-ERROR-CODE-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-REGISTRY-SCHEMA-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-REGISTRY-VERSIONING-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-REGISTRY-APPROVAL-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-REGISTRY-DEPRECATION-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-REGISTRY-MIN-COMPATIBILITY-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-ERROR-ACTION-OVERRIDE-001` | [message-error-governance.md](../01-domain/v1/message-error-governance.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-IDENTITY-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-ID-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-STATE-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-TRANSITION-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-CONTEXT-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STALE-ATTEMPT-EVENT-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-NEW-ATTEMPT-GUARD-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-DB-MODEL-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-DB-INTEGRITY-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-ATTEMPT-STATE-CONSISTENCY-001` | [saga-step-attempt.md](../01-domain/v1/saga-step-attempt.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-REQUEST-SNAPSHOT-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-SNAPSHOT-FORMAT-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-SNAPSHOT-SECURITY-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-OUTBOX-ATOMICITY-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-OUTBOX-PUBLISH-ORDER-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-ATTEMPT-OUTBOX-RETRY-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-OUTBOX-VERSION-BINDING-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-COMMAND-CONSUMER-VERSION-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-STEP-RETRY-POLICY-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-RETRY-POLICY-SNAPSHOT-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-RETRY-POLICY-HASH-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |
| `MESSAGE-SAGA-RETRY-POLICY-ACTIVATION-001` | [saga-attempt-outbox-retry.md](../01-domain/v1/saga-attempt-outbox-retry.md) | 2027-01-02 |

### 2027-01-01 历史冻结需求（15 个，保留）

| 需求 ID | 名称 | 基线 | 详细文档 |
|---|---|---|---|
| `LIQUIDATION-WORKFLOW-STATE-MACHINE-001` | 职责边界与工作流 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-TASK-UNIQUENESS-001` | 强平任务唯一性 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-CANDIDATE-INBOX-001` | 候选 Inbox | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-STATE-OWNERSHIP-001` | 状态归属 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-PERSISTENCE-MODEL-001` | LS 持久化模型 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-ID-GENERATION-001` | ID 体系 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-REQUEST-IDEMPOTENCY-001` | requestId 幂等 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-LEDGER-COMMAND-CHANNEL-001` | Ledger 命令通道 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-LEDGER-RESULT-CATEGORY-001` | Ledger 命令结果类别 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-LEDGER-AUTHORITATIVE-RECHECK-001` | Ledger 权威风险复核 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-LEDGER-MARK-PRICE-INGRESS-001` | Ledger Mark Price Ingress | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-CROSS-PRICE-SNAPSHOT-001` | Cross 多币对价格快照 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-CROSS-SNAPSHOT-VERSION-BINDING-001` | Cross 账户/仓位版本绑定 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-MARK-PRICE-FRESHNESS-VALIDATION-001` | Mark Price Freshness Validation | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |
| `LIQUIDATION-EXECUTION-PRICE-REVALIDATION-001` | Mark Price Admission 与执行前重新校验 | 2027-01-01 | [liquidation-service.md](../01-domain/v1/liquidation-service.md) |

## OUT_OF_SCOPE / ARCHIVED

- Risk Engine 需求讨论已关闭，不主动重开。
- WebSocket 需求讨论已关闭，不主动重开。
- Kline 需求讨论已关闭，不主动重开。
- 原 Liquidation Execution 模块讨论已结束；2027-01-02 的 Liquidation Execution 冻结需求不重开，Risk Recovery Saga 为独立职责。
- V1 不新增独立 Risk Recovery Orchestrator 服务；Saga 留在 Liquidation Service 内部。
- V1 不新增第 5 个 Ledger JRaft Group；Insurance Fund Ledger Group 为第 4 个。
- V1 不支持动态 User Shard 扩容/迁移；不跨币对用户结算双边 Posting；仅使用 USDT 结算资产。
- 不做跨 Raft Group 原子事务；不依赖 Kafka 端到端 Exactly Once；不自动回滚已完成经济事实。
- 同 Symbol ADL 不允许并发 Recovery、优先级插队或自动跳过 BLOCKED 队首。
- 历史其他版本方案归档，不混入 V1 冻结基线。

## 更新记录

- 2027-01-02：按 V1 Frozen Requirements 1.0 基线迁移 37 个显式冻结需求至详细页面；Open Items 仅保留 OPEN/PARTIALLY_FROZEN；冻结需求只保留索引；补充 ADL Scheduler、Lease/Fencing、Saga 超时/重试、IOC/ADL 安全上限、监控故障演练等待定项。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02，sha256 `547d2a424f9ef8e738048ab21f64bc01cc36e2381765929d2c91d9dd145a233d`）。
- 历史 V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
