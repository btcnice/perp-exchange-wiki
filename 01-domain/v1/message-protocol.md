---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md
module: V1 / Message Protocol
---

# V1 需求基线 · 消息协议基础与协议异常

> 需求状态：**Frozen**。基线：2027-01-02；共 81 项中的一部分。

### A. 消息协议基础（01--12）

#### 01. `MESSAGE-SCHEMA-FORMAT-001`

-   JSON、UTF-8、camelCase。
-   统一 Envelope + Payload 结构；Schema 版本化。
-   金融数值精度与编码由专门规则约束，不依赖 JSON 浮点数。

#### 02. `MESSAGE-ENVELOPE-STANDARD-001`

-   Envelope
    固定字段：`schemaVersion`、`messageKind`、`messageType`、`messageId`、`occurredAt`、`producer`、`traceId`、`correlationId`、`causationId`、`payload`。
-   消息差异通过 `messageKind`、`messageType` 和 Payload
    表达，不为不同消息任意改变 Envelope 结构。

#### 03. `MESSAGE-SCHEMA-VERSION-COMPATIBILITY-001`

-   版本采用 MAJOR.MINOR。
-   新增可选字段为 Minor；不兼容变化为 Major。
-   未知非关键字段忽略；未知关键字段严格处理。
-   重试必须保留原 Schema 版本和业务内容。

#### 04. `MESSAGE-TIMESTAMP-STANDARD-001`

-   时间统一 UTC Unix Epoch 毫秒，JSON 整数 Number。
-   `occurredAt` 表示业务事实发生时间，不作为业务顺序依据。

#### 05. `MESSAGE-FINANCIAL-NUMERIC-FORMAT-001`

-   金额、数量、价格、手续费、费率使用 JSON String，禁止使用浮点数表达。
-   大序列号及 Raft Index 使用字符串。
-   Java 使用 BigInteger / BigDecimal 等精确类型处理。

#### 06. `MESSAGE-NULL-DEFAULT-SEMANTICS-001`

-   必填字段缺失拒绝；非空字段显式传 null 拒绝。
-   数值 0 是有效值，不得与缺失混淆。
-   默认值必须在 Schema / 契约中显式定义，不得由消费者自行猜测。

#### 07. `MESSAGE-ENUM-STANDARD-001`

-   枚举使用 String，格式 UPPER_SNAKE_CASE。
-   已发布枚举值不得改名后复用。
-   未知关键枚举值不得推动资金、仓位、订单或 Saga 状态。

#### 08. `MESSAGE-BUSINESS-IDEMPOTENCY-SEPARATION-001`

-   `messageId` 标识消息实例；`eventId` 标识业务事实；`commandId`
    标识命令。
-   `fillEventId`、`bankruptcyId`、`sagaId`、`adlRecoveryId`、`liquidationId`
    等分别标识对应业务实体 / 流程。
-   重复投递保留原业务 ID，不得重新生成。

#### 09. `MESSAGE-KAFKA-KEY-ROUTING-001`

-   Ledger Kafka Key = `userId`；Matching / ADL Key = `symbol`；Saga Key
    = `sagaId`。
-   Insurance Fund 使用固定组标识；Topic 必须配置唯一权威 Consumer
    Group。
-   Kafka Key 只负责路由和分区内顺序，不承担幂等。
-   Kafka 只保证分区内顺序，不代表跨分区全局顺序。

#### 10. `MESSAGE-JSON-SCHEMA-STANDARD-001`

-   JSON Schema Draft 2020-12。
-   每个 `messageType` 独立 Schema；Envelope + Payload 组合校验。
-   生产前、消费后均校验；Schema 纳入 Git 管理。
-   校验失败不得进入业务处理。

#### 11. `MESSAGE-UNKNOWN-FIELD-COMPATIBILITY-001`

-   Envelope / Payload 允许未知字段；未知非关键字段忽略。
-   同一 MAJOR 下新增字段必须可选。
-   未知字段不得改变旧版本语义。

#### 12. `MESSAGE-SCHEMA-CI-COMPATIBILITY-001`

-   CI 检查 Schema 版本兼容性、字段、枚举、Envelope 结构及正反例测试。
-   检查失败禁止合并。

### B. 协议异常、重放与消息语义（13--28）

#### 13. `MESSAGE-PROTOCOL-ERROR-DLQ-001`

-   协议错误与业务拒绝分开处理。
-   有限重试后进入 DLQ；保留原始消息字节、源 Topic / Partition /
    Offset、错误信息和时间。
-   重放必须受控并审计；关键资金流程在协议错误未解决前不得推进。

#### 14. `MESSAGE-DLQ-REPLAY-IDENTITY-001`

-   DLQ 重放保留原业务 ID。
-   每次重放生成新的 `replayId`，并记录
    `replayCount`、`replayedAt`、`operatorId`、原始 Offset。
-   重放不得绕过 Schema 校验、幂等校验或状态机。

#### 15. `MESSAGE-KIND-CLASSIFICATION-001`

-   `messageKind` 必填，取值 COMMAND / EVENT。
-   COMMAND 是请求；EVENT 是权威业务事实。
-   命令结果通过独立领域 EVENT 表达。

#### 16. `MESSAGE-COMMAND-EVENT-CORRELATION-001`

-   COMMAND Payload 必须包含 `commandId`。
-   结果 EVENT 携带原 `commandId`；`causationId` 指向直接上游 command
    messageId。
-   一个 COMMAND 可以产生多个 EVENT。

#### 17. `MESSAGE-COMMAND-UNKNOWN-001`

-   发送方超时后本地状态标记 UNKNOWN。
-   先使用原 `commandId` 查询权威结果；必要时使用原 ID 和原请求重投。
-   不得创建新的替代命令来规避未知结果。

#### 18. `MESSAGE-EVENT-FACT-SNAPSHOT-SEPARATION-001`

-   EVENT 表示不可变业务事实；Snapshot 是独立消息类型。
-   事实更正通过新事件表达。
-   Snapshot 不得替代 Ledger / Matching 的权威事实。

#### 19. `MESSAGE-EVENT-ORDERING-VERSION-001`

-   Matching 使用 `symbolSequence`。
-   Ledger 使用 Raft Index + Apply event ordinal。
-   Saga 使用 `sagaVersion`。
-   Liquidation Task / Execution 各自使用领域版本。
-   版本缺口进入核对 / 对账；Kafka Offset、时间戳、messageId
    不作为业务顺序。

#### 20. `MESSAGE-EVENT-AUTHORITY-REGISTRY-001`

-   每种 EVENT 只有一个权威生产者；消费者校验 producer 与 messageType。
-   权威事实持久化后通过 Outbox 发布。
-   已确认的归属示例：
    -   `BANKRUPTCY_CREATED` → User Ledger Shard
    -   `LIQUIDATION_ORDER_AUTHORIZED` → User Ledger Shard
    -   `LIQUIDATION_ORDER_ACCEPTED` / `LIQUIDATION_FILL` /
        `LIQUIDATION_ORDER_CANCELED` → Matching
    -   `LIQUIDATION_FILL_SETTLED` → User Ledger Shard
    -   `INSURANCE_COVERAGE_COMPLETED` → Insurance Fund Ledger Group
    -   ADL Recovery termination → ADL Engine
    -   `ADL_COVERAGE_REGISTERED` / `PLATFORM_LOSS_RECORDED` → Insurance
        Fund Ledger Group
    -   `RISK_RECOVERY_SAGA_COMPLETED` → Liquidation Service
-   必须区分 `ADL_RECOVERY_TERMINATED` 与 LS 自身 ADL Saga
    步骤完成事件。

#### 21. `MESSAGE-PRODUCER-IDENTITY-001`

-   `producer` 是稳定逻辑身份，不得使用 IP、Pod、机器或 Leader ID。
-   Leader 切换后逻辑 producer 身份不变。
-   V1
    身份：`ledger-user-shard-0`、`ledger-user-shard-1`、`ledger-user-shard-2`、`ledger-insurance-fund`、`matching-engine`、`liquidation-service`、`adl-engine`。

#### 22. `MESSAGE-ENVELOPE-REQUIRED-FIELDS-001`

-   必填：`schemaVersion`、`messageKind`、`messageType`、`messageId`、`occurredAt`、`producer`、`traceId`、`correlationId`、`payload`。
-   存在直接上游时 `causationId` 必填，否则省略。
-   `replayMetadata` 仅用于重放场景。

#### 23. `MESSAGE-EVENT-ID-REQUIREMENT-001`

-   所有 EVENT Payload 必须包含 `eventId`。
-   重发保留原 `eventId`；COMMAND 不需要 `eventId`。
-   `eventId` 放在 Payload，不放入 Envelope。

#### 24. `MESSAGE-BUSINESS-CONTEXT-PLACEMENT-001`

-   `userId`、`symbol`、`userShardId`、`groupId` 等业务上下文放在
    Payload。
-   Envelope 只承载协议元数据。
-   Kafka Key 独立用于路由；Key 与 Payload 一致性校验另列待讨论项。

#### 25. `MESSAGE-COMMAND-ID-PLACEMENT-001`

-   所有 COMMAND Payload 必须包含 `commandId`。
-   COMMAND 不带 `eventId`；Envelope 不增加 `commandId`。

#### 26. `MESSAGE-EVENT-CAUSATION-SEMANTICS-001`

-   `causationId` 指向直接上游消息的 `messageId`。
-   不得将 `commandId`、`eventId` 或 `sagaId` 填入 `causationId`。

#### 27. `MESSAGE-CORRELATION-ID-LIFECYCLE-001`

-   每个业务流程使用一个 `correlationId`；同一 Saga 内共用。
-   独立业务流程使用新的 `correlationId`。
-   `correlationId` 不承担幂等职责。

#### 28. `MESSAGE-TRACE-ID-LIFECYCLE-001`

-   一个技术调用链使用一个 `traceId`；同一调用链异步传递时继承。
-   长期 Saga 可跨多个技术调用链，因此可有多个 `traceId`。
-   `traceId` 与 `correlationId` 语义不同。

## 来源

- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`（2027-01-02，sha256 `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34`）。
