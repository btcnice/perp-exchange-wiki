---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md
module: V1 / Saga Attempt Outbox Retry
---

# V1 需求基线 · Attempt 快照、Outbox 与 Retry Policy

> 需求状态：**Frozen**。基线：2027-01-02；共 81 项中的一部分。

### F. Attempt 快照、Outbox 与 Retry Policy（70--81）

#### 70. `MESSAGE-SAGA-ATTEMPT-REQUEST-SNAPSHOT-001`

-   创建 Attempt
    时保存完整业务请求快照、commandId、requestHash、messageType、schemaVersion。
-   快照不可变；技术重试、UNKNOWN 查询和重启使用原快照。
-   重发时重新计算 Hash；业务参数变化必须创建新 Attempt / 新命令。
-   快照与 Attempt 身份在同一事务持久化；归档不得丢失幂等核查所需快照。

#### 71. `MESSAGE-SAGA-ATTEMPT-SNAPSHOT-FORMAT-001`

-   `request_snapshot` 使用 MySQL JSON。
-   `request_hash` 使用 VARCHAR(71)，保存 `sha256:` + 64 位小写 hex。
-   `schema_version`、`message_type` 独立存储。
-   创建时 Schema 校验、JCS 规范化并计算 SHA-256；排除
    commandId，其余业务字段参与。
-   重试重新计算 Hash；禁止通过 JSON 更新函数修改快照。
-   MySQL JSON 不保留原始字节；Hash 基于 JCS 规范化结果计算。

#### 72. `MESSAGE-SAGA-ATTEMPT-SNAPSHOT-SECURITY-001`

-   只保存执行和审计必要字段。
-   敏感字段分类；必要时在应用层加密。
-   KMS 管理密钥；密钥不得进入 DB、Kafka 或代码。
-   Hash 在加密前计算；解密后重新验证 Hash 才允许发送。
-   日志不得输出明文；备份 / 归档加密；密钥轮换不改变历史 Hash。

#### 73. `MESSAGE-SAGA-ATTEMPT-OUTBOX-ATOMICITY-001`

-   创建 Attempt 时生成 attemptId、commandId、messageId。
-   在同一 MySQL 事务中校验 Saga / Step / 旧 Attempt / Fencing
    Token，并创建 Attempt、更新 Step 指针 / 状态、保存快照 / Hash、创建
    COMMAND Outbox。
-   事务失败全部回滚；Publisher 只读取已提交记录。
-   发布失败使用原身份重试；Kafka ACK 不代表业务成功。
-   崩溃后允许重复发布，由下游 commandId 幂等。
-   Worker 接管后发布原 Outbox。

#### 74. `MESSAGE-SAGA-ATTEMPT-OUTBOX-PUBLISH-ORDER-001`

-   同一 sagaId 的 COMMAND Outbox 按数据库持久化顺序串行发布。
-   同一 Saga 同时最多一个 Outbox COMMAND 处于发布处理中。
-   使用 MySQL Lease + 单调 Fencing Token；更新时校验 Token / version。
-   前一条未 ACK，不发布下一条。
-   Publisher 接管后重发原 Outbox；不同 Saga 可并行。
-   顺序不依赖时间戳或 UUIDv7；下游仍必须幂等。

#### 75. `MESSAGE-SAGA-ATTEMPT-OUTBOX-RETRY-001`

-   Outbox 发布失败使用指数退避 + 抖动。
-   重试使用原 Outbox、原 ID、原快照；不新建 Attempt 或命令。
-   最大次数 / 最大时长待验收演练确定。
-   超限后 Outbox 进入 BLOCKED 并告警；同 Saga 后续 Outbox
    暂停，不得跳过。
-   Outbox BLOCKED 不等于业务命令失败，不得把 Attempt 标为 REJECTED。
-   恢复前核实 Kafka / 权威状态；人工恢复必须审计并校验 Fencing Token。

#### 76. `MESSAGE-SAGA-OUTBOX-VERSION-BINDING-001`

-   Outbox 保存创建时的 sagaVersion、sagaStepVersion、attemptVersion
    和身份。
-   请求快照不可修改；Publisher 不得用当前最新版本覆盖 Outbox
    创建时版本。
-   消费者按身份 / 版本校验。
-   旧版本不得覆盖新状态；但真实业务事实 EVENT 不能仅因版本较旧而丢弃。
-   Saga、Step、Attempt 版本域各自单调递增，彼此不可直接比较。

#### 77. `MESSAGE-SAGA-COMMAND-CONSUMER-VERSION-001`

-   消费者校验 Saga / Step / Attempt / commandId。
-   查询命令幂等记录和 requestHash；按命令前置条件校验版本。
-   已执行命令返回原结果。
-   非当前 Attempt 且尚未执行的命令拒绝。
-   不得只因版本数字较小就拒绝；无法安全确认时不得产生资金 /
    仓位副作用，应转查询 / 对账。
-   下游不直接修改 Saga 状态，只发布领域 EVENT。
-   版本、幂等记录和业务操作在接收方权威事务内一致提交。

#### 78. `MESSAGE-SAGA-STEP-RETRY-POLICY-001`

-   每个 stepType 注册 Retry Policy，由 Git 管理。
-   字段：stepType、retryPolicyVersion、allowedRejectionCodes、maxBusinessAttempts、preconditionCheck、sideEffectReconciliationRequired、manualApprovalRequired。
-   只有策略许可的拒绝码允许创建新 Attempt。
-   技术异常、UNKNOWN、PROCESSING、BLOCKED 不触发新 Attempt。
-   达到次数上限停止自动创建；策略变更需 CI / Code Review。
-   Attempt 记录所用策略版本。
-   每个业务 Step 的具体次数和允许拒绝码后续单独确定。

#### 79. `MESSAGE-SAGA-RETRY-POLICY-SNAPSHOT-001`

-   创建 Attempt 时保存 retryPolicyVersion、完整策略快照及 SHA-256。
-   策略快照不可变；恢复使用原快照。
-   新 Attempt 使用创建时明确选定的策略版本；策略升级不追溯修改旧
    Attempt。
-   新 Attempt 使用当前有效策略重新校验。
-   策略快照与 Attempt 同事务保存；Retry Policy 注册表版本与 Message
    Schema 版本独立。

#### 80. `MESSAGE-SAGA-RETRY-POLICY-HASH-001`

-   Retry Policy 使用 JSON Object。
-   使用 RFC 8785 JCS、UTF-8、SHA-256。
-   Hash 格式 `sha256:` + 64 位小写 hex。
-   Hash 覆盖完整策略内容，排除数据库时间、操作者等元数据。
-   禁止重复 Key、NaN、Infinity；提供 Java / Rust 测试向量。
-   历史 Hash 不得覆盖。

#### 81. `MESSAGE-SAGA-RETRY-POLICY-ACTIVATION-001`

-   Git 是 Retry Policy 唯一事实源。
-   每个 stepType 可有多个版本，但同一时刻只有一个 active 版本。
-   发布不自动生效，必须显式审批激活。
-   激活记录
    stepType、version、hash、activatedAt、activatedBy、approvalId。
-   LS 启动时校验 active 策略 Hash；运行中受控发布，不得猜测"最新版本"。
-   新 Attempt 原子保存当前 active 策略快照；旧 Attempt 不受新版本影响。
-   激活失败或 Hash 不匹配时，禁止使用新策略创建 Attempt
    并告警；激活过程可审计。

## 来源

- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`（2027-01-02，sha256 `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34`）。
