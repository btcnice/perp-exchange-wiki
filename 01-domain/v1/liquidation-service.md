---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Partially Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Liquidation Service
---

# V1 需求基线 · Liquidation Service

> 需求状态：**Partially Frozen**。本页保留 2027-01-01 的 LS 流程/状态/持久化/强平原则。
> 2027-01-02 基线新增的冻结需求见：
> [Liquidation Execution](liquidation-execution.md)、
> [Bankruptcy / Insurance / ADL](bankruptcy-insurance-adl.md)、
> [Risk Recovery Saga](risk-recovery-saga.md)、
> [ADL 仓位预留](adl-position-reservation.md)、
> [ADL Symbol FIFO Scheduler](adl-symbol-scheduler.md)。
> 剩余 Open Items 见 [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md)。

## 7. Liquidation Service（当前重点模块，已冻结部分）

### 7.1 职责边界与工作流

需求 ID：`LIQUIDATION-WORKFLOW-STATE-MACHINE-001`

-   Liquidation Service（LS）拥有独立持久化工作流状态机，负责流程编排。
-   LS 不取代 Risk Engine、Ledger、Matching、Insurance Fund 或 ADL。
-   流程主线：

``` text
RECEIVED
  -> VALIDATING
  -> CREATED
  -> EXECUTING
  -> SETTLING
  -> RECHECKING
       |-> COMPLETED
       |-> EXECUTING       (继续部分强平)
       |-> INSURANCE -> ADL
```

-   `FAILED` 是异常状态，不表示强平义务解除。
-   任务必须持久化，服务重启后恢复。
-   重试不得产生重复经济效果。
-   失败时不得擅自释放保证金、恢复普通交易或取消强平保护。
-   Risk Engine 负责发现候选；LS 负责编排、状态、超时和重试；Ledger
    负责权威复核、任务创建及账务/仓位结算；Matching 负责真实撮合。

### 7.2 强平任务唯一性

需求 ID：`LIQUIDATION-TASK-UNIQUENESS-001`

-   Ledger StateMachine 保证同一强平范围最多一个活动任务。
-   Isolated scope：`userId + symbol + positionSide`。
-   Cross scope：`userId + crossAccountId`。
-   Ledger Apply 时检查活动任务：
    -   已有活动任务：返回已有 `liquidationId`；
    -   没有活动任务：创建新任务。
-   创建任务、设置强平保护、幂等记录和 Outbox 必须在同一次 Ledger Apply
    中完成。
-   只有明确进入允许新任务的终态后，才允许同一 scope 创建新任务。
-   LS 本地去重只能优化性能，不能作为唯一性正确性边界。

### 7.3 候选 Inbox

需求 ID：`LIQUIDATION-CANDIDATE-INBOX-001`

-   LS 持久化 Risk Engine 候选事件 `candidateEventId`。
-   同一事件重复投递只处理一次。
-   Inbox 必须先持久化，再调用 Ledger。
-   如果 Ledger 已创建任务、但 LS 在 Inbox
    更新前崩溃，恢复后使用同一请求幂等 ID 重试；Ledger
    返回已有任务，不产生第二次经济效果。
-   Inbox 保留时间必须足够长，不能因短期清理使旧消息重新产生业务效果。

### 7.4 状态归属

需求 ID：`LIQUIDATION-STATE-OWNERSHIP-001`

-   Ledger 业务状态是强平业务状态的唯一权威。
-   LS 只维护本地编排状态。
-   Ledger
    业务状态示意：`CREATED / LIQUIDATING / SETTLING / COMPLETED / BANKRUPTCY`；完整
    Ledger 业务状态机仍需后续细化。
-   LS
    编排状态示意：`RECEIVED / VALIDATING / CREATED / EXECUTING / SETTLING / RECHECKING`
    等。
-   Ledger Outbox 发布到 `ledger.liquidation-event`，LS 消费并按
    `eventId` 幂等。
-   本地状态与 Ledger 不一致时，以 Ledger 为准并重新对账。
-   LS 不得伪造 Ledger 状态，也不得自行解除 Ledger 强平保护。

### 7.5 LS 持久化模型

需求 ID：`LIQUIDATION-PERSISTENCE-MODEL-001`

V1 使用 MySQL，不增加 LS JRaft。

三张核心表：

1.  `liquidation_task`
    -   保存每个强平任务最新编排状态。
2.  `liquidation_execution`
    -   每次强平执行尝试一条记录。
    -   采用追加历史方式，不覆盖已经发生的执行事实。
3.  `liquidation_inbox`
    -   保存候选事件和 Ledger 业务事件的幂等处理记录。

约束：

-   Task 与 Execution 本地状态变更使用 MySQL 事务。
-   不得持有 MySQL 长事务或行锁等待 Ledger 网络调用。
-   Ledger 请求必须使用稳定幂等 ID。
-   服务重启后从未完成 Inbox、Task、Execution 恢复。
-   MySQL 仅是 LS 编排数据，不是资金或仓位权威账本。

### 7.6 ID 体系

需求 ID：`LIQUIDATION-ID-GENERATION-001`

-   `candidateEventId`：Risk Engine 生成，标识候选事件。
-   `requestId`：LS 生成，标识创建/获取任务的请求幂等 ID。
-   `liquidationId`：Ledger 生成，标识权威强平业务任务。
-   Ledger 在 StateMachine Apply 中确定性生成：

``` text
LIQ-{ledgerGroupId}-{raftIndex}-{ordinal}
```

示例：`LIQ-USER-0-120056-0`

-   `ordinal` 表示同一 Raft 日志 Apply 中创建的第几个任务。
-   若已有活动任务，返回原 `liquidationId`，不生成新 ID。

### 7.7 requestId 幂等

需求 ID：`LIQUIDATION-REQUEST-IDEMPOTENCY-001`

-   创建任务请求 ID 固定为：

``` text
requestId = "LIQ-CREATE:" + candidateEventId
```

-   同一个 `candidateEventId` 永远映射同一个 `requestId`。
-   Kafka 重投、超时、LS 重启均复用同一个 ID。
-   Ledger 持久化 `requestId -> liquidationId` 映射，并纳入 Snapshot /
    恢复。
-   相同 requestId 返回第一次成功结果。
-   不同 requestId 命中同一活动强平 scope 时，Ledger
    活动任务唯一性规则返回相同 `liquidationId`。
-   后续执行、撤单、结算等命令需要独立 commandId 幂等体系，尚未冻结。

### 7.8 Ledger 命令通道

需求 ID：`LIQUIDATION-LEDGER-COMMAND-CHANNEL-001`

-   LS 复用 `ledger.user-command`，Kafka Key 为 `userId`。
-   Ledger 结果通过 `ledger.user-result` 返回，Kafka Key 为 `userId`。
-   不另建强平专用 HTTP / gRPC 命令通道。
-   Ledger 检查 commandId 幂等与活动任务唯一性。
-   创建任务、强平保护、幂等记录和 Outbox 在同一次 Apply 完成。
-   Kafka ACK 不代表 Ledger Apply 成功；LS 必须等待结果事件。
-   超时使用相同 commandId 重试。
-   结果 eventId 必须幂等，并关联原始 commandId。
-   区分业务拒绝与可重试系统错误。

### 7.9 Ledger 命令结果类别

需求 ID：`LIQUIDATION-LEDGER-RESULT-CATEGORY-001`

结果类别固定为：

-   `SUCCESS`
-   `REJECTED`
-   `RETRYABLE_ERROR`

规则：

-   SUCCESS 包含新建任务、已存在活动任务、幂等重放。
-   `ACTIVE_TASK_EXISTS` 属于 SUCCESS，不是拒绝。
-   REJECTED 示例：
    -   `POSITION_NOT_FOUND`
    -   `POSITION_ALREADY_CLOSED`
    -   `RISK_CONDITION_RECOVERED`
    -   `SNAPSHOT_STALE`
    -   `INVALID_LIQUIDATION_SCOPE`
-   RETRYABLE_ERROR 示例：
    -   Ledger 选主中；
    -   Raft 暂时无法提交；
    -   资源暂时异常；
    -   当前无法确定命令是否已经 Apply。
-   对不确定是否 Apply 的情况，必须使用同一 commandId
    退避重试/确认，不得生成新命令 ID。
-   超过重试阈值应告警，不能静默丢弃。
-   对可重新评估的业务拒绝，后续应由新候选/新快照重新评估，不得用过期输入无限重放。

### 7.10 Ledger 权威风险复核

需求 ID：`LIQUIDATION-LEDGER-AUTHORITATIVE-RECHECK-001`

-   Risk Engine 只提供候选；Ledger 创建任务前必须重新权威复核。
-   Ledger 使用自身权威账户和仓位状态，不直接信任 Risk Engine snapshot。
-   复核至少包括：
    -   余额与冻结状态；
    -   仓位状态；
    -   账户权益；
    -   维持保证金；
    -   Fee Reserve；
    -   强平 scope 对应风险条件。
-   Isolated 只复核对应仓位。
-   Cross 复核整个 Cross Account 的全部仓位。
-   `riskSnapshotVersion` 用于追踪候选来源的新旧，不替代 Ledger
    当前权威状态。
-   风险条件已恢复时不创建任务。
-   任务创建、强平保护、幂等和 Outbox 必须在同一次 Ledger Apply 中完成。
-   Mark Price 来自 Market Data，Ledger
    必须通过明确的接入与校验机制获得输入。

### 7.11 Ledger Mark Price Ingress

需求 ID：`LIQUIDATION-LEDGER-MARK-PRICE-INGRESS-001`

-   Ledger 通过独立 Price Ingress 消费 `market.mark-price`。
-   不将每次行情更新都写入 Ledger Raft。
-   Ingress 检查 Symbol Sequence
    连续性、价格有效性和新鲜度，并维护本地价格快照。
-   强平复核命令携带价格、`symbolSequence`、`priceTime` 等完整输入。
-   StateMachine Apply
    不读取本地价格缓存，只使用命令携带的固定价格输入，以保证确定性。
-   Price Ingress 是数据接入与校验层，不是第二套行情权威。
-   价格无效或过期时不得创建强平任务。

### 7.12 Cross 多币对价格快照

需求 ID：`LIQUIDATION-CROSS-PRICE-SNAPSHOT-001`

-   Cross 使用有界时间偏差的多币对 Mark Price 快照。
-   不要求所有币对在同一毫秒更新，避免全市场时间 barrier
    被冷门币对阻塞。
-   快照包含：
    -   `snapshotId`
    -   `capturedAt`
    -   每个 Symbol 的 `markPrice`
    -   `symbolSequence`
    -   `priceTime`
-   快照必须覆盖当前全部有效 Cross 仓位对应的 Symbol。
-   每个 Symbol sequence 必须连续，价格有效且新鲜。
-   任一价格无效、过期或 sequence gap，整份快照不可用。
-   完整价格快照作为命令输入提交。
-   最大价格年龄和多币对最大时间偏差的具体数值尚待配置和验收。

### 7.13 Cross 账户/仓位版本绑定

需求 ID：`LIQUIDATION-CROSS-SNAPSHOT-VERSION-BINDING-001`

采用两阶段流程：

1.  Ledger 返回 Cross Account 完整账户状态快照，包含
    `accountVersion`、`positionVersion` 和全部有效仓位。
2.  Price Ingress 根据仓位 Symbol
    集合获取完整价格快照，再将价格快照和原版本提交给 Ledger。

Ledger Apply 检查：

-   `accountVersion` 是否仍一致；
-   `positionVersion` 是否仍一致；
-   价格 Symbol 集合是否覆盖当前全部有效仓位。

若账户版本变化、仓位增减或价格覆盖不完整：

-   拒绝旧快照；
-   返回如 `STATE_VERSION_CHANGED` 的可重试结果；
-   重新获取账户和价格快照。

不通过长时间锁定账户来维持版本一致性。Mark Price freshness 独立于 Ledger
账户/仓位版本检查。

### 7.14 Mark Price Freshness Validation

需求 ID：`LIQUIDATION-MARK-PRICE-FRESHNESS-VALIDATION-001`

Price Ingress 统一时间基准检查：

-   单个 Mark Price 最大年龄；
-   多币对最大时间偏差；
-   Symbol Sequence 连续性；
-   价格有效性；
-   快照生成时间。

命令携带：

-   `capturedAt`
-   `validatedAt`
-   `validationPolicyVersion`
-   `validationPassed`
-   完整 price snapshot

Ledger Apply
不读取各节点本地系统时钟；只对命令固定输入做确定性检查，包括结构、价格有效性、Symbol
覆盖、时间戳关系、版本和校验策略字段。

最大快照有效期独立于单个 Mark Price 最大年龄，具体数值待配置/验收。

### 7.15 Mark Price Admission 与执行前重新校验

需求 ID：`LIQUIDATION-EXECUTION-PRICE-REVALIDATION-001`

已选择方案 A 并冻结。

**任务创建阶段：**

-   Price Ingress 获取并校验 Mark Price 快照。
-   Ledger Leader 在将命令提案入 Raft 前，使用统一可信时间基准执行
    admission freshness check。
-   固定 `admissionTime`、快照时间字段、过期策略/策略版本等信息写入 Raft
    命令。
-   StateMachine Apply
    只使用命令固定输入进行确定性校验，不读取本地系统时间。
-   该机制保证的是"命令被接受提案时快照满足 admission 规则"，**不保证
    Raft 延迟期间快照到 Apply 时仍然新鲜**。

**强平订单执行阶段：**

-   不得把创建任务时的价格快照直接当作实际下单价格依据。
-   每次提交强平订单前重新获取并验证当前有效 Mark Price。
-   同时检查最新有效盘口及已有价格保护规则。
-   Mark Price 或盘口不合格时暂停提交新的强平 IOC。
-   创建强平任务的价格快照用于 Ledger
    风险复核；执行前重新验证的价格用于强平订单风险与价格保护。两者用途不同。

### 7.16 强平创建消息协议

本项刚刚选择方案 A 并冻结：Command、Result、Business Event
三类独立消息。

**Command**

-   Topic：`ledger.user-command`
-   Key：`userId`
-   命令类型：`CREATE_OR_GET_LIQUIDATION`
-   包含稳定 `commandId`、用户和分片信息、强平类型与
    scope、候选来源版本、触发原因、账户/仓位版本及完整价格快照。
-   Isolated 命令携带 `symbol + positionSide`。
-   Cross 命令携带 `crossAccountId` 和完整 Cross 仓位价格快照。
-   金额、价格、数量使用 Decimal 字符串或明确的定点整数协议，禁止
    float/double。

**Result**

-   Topic：`ledger.user-result`
-   Key：`userId`
-   至少包含 `eventId`、原始
    `commandId`、`userId`、`result`、`reasonCode`、`liquidationId`（若存在）、`ledgerRaftIndex`、`ledgerTerm`、`occurredAt`。
-   结果类别固定为 `SUCCESS / REJECTED / RETRYABLE_ERROR`。
-   `ACTIVE_TASK_EXISTS` 是 SUCCESS。
-   Result 表示命令处理结果，不等同于业务事件。

**Business Event**

-   Topic：`ledger.liquidation-event`
-   Key：`userId`
-   至少包含
    `eventId`、`eventType`、`liquidationId`、用户/分片、强平类型/scope、Ledger
    Raft index/term、业务状态、相关账户/仓位版本和发生时间。
-   事件表示 Ledger 已经发生的业务事实，不是命令应答。

**原子性与发布：**

-   创建任务成功时，Ledger 在同一次 StateMachine Apply 中生成命令 Result
    和 `LIQUIDATION_TASK_CREATED` Business Event 对应的 Outbox 记录。
-   两类消息均由 Ledger Outbox 发布。
-   避免任务已经创建，但命令结果或业务事件永久丢失。
-   所有消息带 `schemaVersion`。
-   命令使用稳定 `commandId`；事件使用唯一 `eventId`。
-   所有事件携带 `occurredAt`，但时间戳不能代替业务顺序。
-   Ledger 业务事件携带 `ledgerRaftIndex` 和 `ledgerTerm`。
-   LS 使用 `liquidationId` 关联任务、执行记录及后续 Insurance / ADL
    流程。
-   Result 与 Business Event 分别在各自 Topic
    的分区顺序内消费，不能假设跨 Topic 存在全局先后顺序。

**事件类型建议基线：**

-   `LIQUIDATION_TASK_CREATED`
-   `LIQUIDATION_STARTED`
-   `LIQUIDATION_FILL_SETTLED`
-   `LIQUIDATION_RECHECKED`
-   `LIQUIDATION_COMPLETED`
-   `LIQUIDATION_BANKRUPTCY`
-   `LIQUIDATION_INSURANCE_REQUIRED`
-   `LIQUIDATION_ADL_REQUIRED`

其中 `LIQUIDATION_FILL_SETTLED` 表示 Ledger
已完成对应成交的资金和仓位结算；Matching 刚产生 Trade 不等于 Ledger
已完成结算。

> Schema 字段示例是协议设计草案的字段基线，最终 Protobuf/Avro/JSON
> Schema
> 文件、字段编号、兼容策略和完整枚举表仍需单独落地评审。不能将示例 JSON
> 直接当作最终生产 Schema。

## 8. 强平、保险基金与 ADL 已冻结业务原则

### 8.1 强平触发与执行原则

-   Risk Engine 产生候选，Ledger 权威复核。
-   部分强平优先于直接全仓清算。
-   健康度指标：

``` text
healthRatio = Equity / (MaintenanceMargin + FeeReserve)
```

-   触发阈值：`healthRatio <= 1`。
-   恢复阈值：`healthRatio >= 1 + BufferRatio`。
-   `BufferRatio` 具体数值待回测和配置验收。
-   强平订单进入对应 Symbol 的 Matching Raft Group / 正常订单簿。
-   强平订单标记 `orderSource=LIQUIDATION`。
-   采用受保护 IOC；正常价格优先规则仍适用。
-   风险参考使用 Mark Price；实际执行参考最新有效盘口。
-   滑点保护必须生效。
-   Mark Price 或盘口 stale 时停止提交新的强平 IOC。
-   重试应有界并分层；超时不能擅自解锁保证金。
-   强平手续费只对实际成交部分收取，并进入单独收入账户。
-   每笔强平成交需要独立幂等控制。
-   Isolated 按比例释放保证金；Cross 释放相应 Cross 占用。
-   Isolated 残余净额按既定账务规则回到 Available；不足部分形成穿仓
    deficit。
-   强平失败不代表强平义务消失，也不自动恢复普通交易。

### 8.2 穿仓与保险基金

-   穿仓 deficit 按 non-recourse 风险负债处理。
-   处理顺序：Insurance Fund → ADL → 平台承担剩余损失。
-   Insurance Fund 使用独立第 4 个 Ledger Group。
-   V1 仅使用 USDT 保险基金账务。
-   Insurance Fund payout 串行处理。
-   保险基金支付必须有独立幂等和账务流水。
-   不将 Insurance Fund 余额直接并入普通用户账户余额。

### 8.3 ADL

-   ADL 按同一币对的反向盈利仓位候选排名。
-   排名 score 使用
    `P × L`（盈利程度与杠杆维度）；完整精确定义和边界公式需按既定 ADL
    算法实现规范。
-   使用最新风险快照进行候选选择。
-   Ledger 必须重新权威校验候选仓位和状态。
-   ADL Engine Order 由候选用户所属 Ledger Shard 通过 Outbox 创建。
-   Matching 通过正常订单簿执行，不绕过撮合事实链路。
-   正常成交价格作为真实执行价格。
-   Bankruptcy Price 用于经济损失分摊参考，不替代实际 Matching 成交价。
-   跨 User Shard 采用 Saga / 分步处理；候选用户结算与 deficit
    settlement 分别记 Journal。
-   不要求跨 Shard Raft 原子事务。
-   V1 不做跨币对用户结算双边 Posting。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
