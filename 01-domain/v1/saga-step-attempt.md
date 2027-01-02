---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md
module: V1 / Saga Step Attempt
---

# V1 需求基线 · Saga Step / Attempt 身份、状态与一致性

> 需求状态：**Frozen**。基线：2027-01-02；共 81 项中的一部分。

### E. Saga Step / Attempt 身份、状态与一致性（59--69）

#### 59. `MESSAGE-SAGA-STEP-IDENTITY-001`

-   逻辑步骤 `sagaStepId` 使用 UUIDv7；重试、重启、接管、重放均保留。
-   Step 命令和结果携带 sagaId / sagaStepId。
-   `stepType` 是稳定业务类型，如
    INSURANCE_COVERAGE、ADL_RECOVERY、PLATFORM_LOSS；不能替代 ID
    或版本。

#### 60. `MESSAGE-SAGA-STEP-ATTEMPT-001`

-   `attemptNumber` 表示业务执行尝试。
-   Kafka 重投、网络重试、UNKNOWN 查询不增加
    attemptNumber；只有创建新业务命令才增加。
-   从 1 开始单调递增；每个 attemptNumber 对应一个
    commandId；历史永久保留。
-   UNKNOWN 不是新 Attempt。

#### 61. `MESSAGE-SAGA-STEP-ATTEMPT-ID-001`

-   每个新业务 Attempt 生成新的 UUIDv7 `sagaStepAttemptId`。
-   一个 Step 可有多个 Attempt；每个 Attempt 唯一对应 attemptNumber 和
    commandId。
-   技术重试保持身份；新业务尝试才生成新身份。
-   历史记录永久保留；UNKNOWN 未终态时禁止创建下一 Attempt。

#### 62. `MESSAGE-SAGA-STEP-ATTEMPT-STATE-001`

-   Attempt
    状态：CREATED、COMMAND_PENDING、PROCESSING、UNKNOWN、SUCCEEDED、REJECTED、BLOCKED。
-   LS MySQL 持久化状态。
-   状态转换校验 sagaId、stepId、attemptId、version 和预期状态。
-   SUCCEEDED / REJECTED 为终态；UNKNOWN
    先查询权威结果或原命令重投；BLOCKED 不得直接新建 Attempt。
-   技术故障不得伪装为业务拒绝；重启从 MySQL 恢复。

#### 63. `MESSAGE-SAGA-STEP-ATTEMPT-TRANSITION-001`

-   显式允许的状态转换：
    -   CREATED → COMMAND_PENDING（命令及 Outbox 已持久化）
    -   COMMAND_PENDING → PROCESSING（权威受理）
    -   COMMAND_PENDING → UNKNOWN（无法确认）
    -   COMMAND_PENDING → SUCCEEDED / REJECTED（权威终态）
    -   PROCESSING → UNKNOWN / SUCCEEDED / REJECTED
    -   UNKNOWN → PROCESSING / SUCCEEDED / REJECTED / BLOCKED
    -   CREATED / COMMAND_PENDING / PROCESSING →
        BLOCKED（无法安全自动处理）
-   SUCCEEDED、REJECTED、BLOCKED 不自动回退；BLOCKED 需独立人工恢复。
-   冲突权威结果进入对账；合法转换递增 Attempt version。
-   Inbox、状态更新及下一 Outbox 在同一事务提交。

#### 64. `MESSAGE-SAGA-ATTEMPT-CONTEXT-001`

-   Saga Step COMMAND 必带
    sagaId、sagaStepId、sagaStepAttemptId、attemptNumber、commandId。
-   对应权威结果 EVENT 携带相同 Attempt 上下文和原 commandId。
-   同一 Attempt 可产生多个事件；旧 Attempt 的迟到消息不得推进新
    Attempt。

#### 65. `MESSAGE-SAGA-STALE-ATTEMPT-EVENT-001`

-   消费者校验全部 Attempt 身份。
-   非当前有效 Attempt 不得推进 Saga。
-   迟到事件持久化到 Inbox，不得直接丢弃。
-   与原终态一致时按重复处理；冲突时 BLOCKED、查询权威状态并对账。
-   可能已产生副作用时必须查询权威状态；核实前不得推进依赖步骤。

#### 66. `MESSAGE-SAGA-NEW-ATTEMPT-GUARD-001`

-   只有 LS Saga 模块可创建新 Attempt。
-   旧 Attempt
    必须达到权威终态且业务规则允许；UNKNOWN、PROCESSING、BLOCKED
    不允许创建。
-   SUCCEEDED 不允许再创建新 Attempt。
-   必须确认旧副作用已核实 / 对账。
-   新 Attempt ID、attemptNumber 和记录在同一 MySQL 事务中创建，并校验
    Saga / Step / 旧 Attempt / Fencing Token。
-   历史 Attempt 保留。

#### 67. `MESSAGE-SAGA-STEP-ATTEMPT-DB-MODEL-001`

-   使用 `saga_step` 与 `saga_step_attempt` 两张核心表。
-   Step 保存逻辑状态和当前 Attempt 指针；Attempt 保存每次执行记录。
-   attemptId 唯一；(stepId, attemptNumber) 唯一；(stepId, commandId)
    唯一。
-   `current_attempt_id` 指向当前 Attempt；创建
    Attempt、递增编号、更新指针同事务完成。

#### 68. `MESSAGE-SAGA-STEP-ATTEMPT-DB-INTEGRITY-001`

-   Attempt 必须关联真实 Step，且 sagaId 一致。
-   同一 Step / attemptNumber 唯一；同一时刻最多一个当前有效 Attempt。
-   更新指针时校验归属，并在事务内更新。
-   使用行锁 / CAS 防并发；校验 version 和旧 Attempt 终态。
-   定期检查孤儿记录、错误指针、序号异常、多活动
    Attempt；发现异常阻止推进。

#### 69. `MESSAGE-SAGA-STEP-ATTEMPT-STATE-CONSISTENCY-001`

-   Attempt 是单次执行的权威记录；Step 是逻辑汇总，两者同事务更新。
-   映射：CREATED / COMMAND_PENDING → Step PENDING；PROCESSING →
    IN_PROGRESS；UNKNOWN / BLOCKED → BLOCKED；SUCCEEDED →
    COMPLETED；REJECTED → RETRYABLE_FAILED 或 FAILED（按业务规则）。
-   只有当前 Attempt SUCCEEDED 才能使 Step COMPLETED。
-   创建新 Attempt 后 Step 回到 PENDING。
-   Step version 递增；Saga version 独立。

## 来源

- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`（2027-01-02，sha256 `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34`）。
