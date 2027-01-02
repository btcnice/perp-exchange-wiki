---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md
module: V1 / Message Error Governance
---

# V1 需求基线 · 业务拒绝与错误码治理

> 需求状态：**Frozen**。基线：2027-01-02；共 81 项中的一部分。

### D. 业务拒绝与错误码治理（40--58；本主题已结束）

#### 40. `MESSAGE-BUSINESS-REJECTION-ERROR-001`

-   领域拒绝通过业务拒绝 EVENT 表达，包含 rejection 对象。
-   `errorCode` / `errorCategory` 必填；`description` 仅作诊断。
-   协议错误不得伪装为业务拒绝。

#### 41. `MESSAGE-ERROR-CODE-REGISTRY-001`

-   错误码格式 `<DOMAIN>_<ERROR_NAME>`，UPPER_SNAKE_CASE，全局唯一。
-   领域前缀包括 LEDGER、MATCHING、RISK、LIQUIDATION、ADL、SAGA。
-   错误码语义保持稳定。

#### 42. `MESSAGE-BUSINESS-REJECTION-RETRY-001`

-   REJECTED 是终态。
-   业务条件变化后创建新 commandId；旧命令重投仍返回原拒绝。

#### 43. `MESSAGE-REJECTION-EVENT-PAYLOAD-001`

-   拒绝事件包含 eventId、commandId、最小关联 ID 和 rejection。
-   不复制完整原请求。

#### 44. `MESSAGE-REJECTION-ATOMICITY-001`

-   幂等 REJECTED 状态、拒绝结果和 Outbox 在权威事务中原子提交。
-   Publisher 异步发布；重发使用原 ID。

#### 45. `MESSAGE-REJECTION-CONTEXT-001`

-   每种拒绝事件定义自己的最小关联上下文。
-   不得只依赖 traceId、correlationId 或 Kafka Key。

#### 46. `MESSAGE-REJECTION-AUTHORITY-VERSION-001`

-   拒绝事件携带权威状态版本：Ledger RaftIndex + ordinal、Matching
    symbolSequence、Saga sagaVersion、Liquidation 自身版本。

#### 47. `MESSAGE-ERROR-RETRYABILITY-001`

-   注册表 retryPolicy 取 NEW_COMMAND_ALLOWED / NO_AUTOMATIC_RETRY。
-   不复用旧 commandId；技术故障不属于业务拒绝。

#### 48. `MESSAGE-ERROR-OWNERSHIP-001`

-   每个错误码只有一个 ownerDomain。
-   领域负责定义，协议维护者审核；跨领域错误指定主责领域。

#### 49. `MESSAGE-ERROR-SEVERITY-001`

-   严重级别：INFO、WARN、ERROR、CRITICAL。
-   Severity 不替代 errorCategory，也不直接决定 retry。

#### 50. `MESSAGE-ERROR-DEFAULT-ACTION-001`

-   defaultAction：CONTINUE、STOP_CURRENT_OPERATION、BLOCK_BUSINESS_FLOW、REQUIRE_RECONCILIATION、ESCALATE_MANUAL。
-   defaultAction 表示最低安全要求；需要对账时，对账前不得推进。

#### 51. `MESSAGE-ERROR-REGISTRY-DISTRIBUTION-001`

-   Git 是错误码注册表唯一事实源。
-   CI 生成多语言 SDK；服务固定使用明确版本，不在运行时拉取注册表。

#### 52. `MESSAGE-UNKNOWN-ERROR-CODE-001`

-   未知错误码安全失败，映射为 UNKNOWN_ERROR_CODE。
-   保存原消息和版本；进入受控队列并告警。
-   关键业务阻塞；升级 SDK 后受控重放。

#### 53. `MESSAGE-ERROR-REGISTRY-SCHEMA-001`

-   注册表字段：errorCode、ownerDomain、errorCategory、severity、retryPolicy、defaultAction、description、introducedVersion、status。
-   status：ACTIVE、DEPRECATED、RETIRED。

#### 54. `MESSAGE-ERROR-REGISTRY-VERSIONING-001`

-   注册表版本采用 MAJOR.MINOR.PATCH。
-   新增错误码为 Minor；文案修复为 Patch；结构破坏为 Major。
-   策略变更需审核。

#### 55. `MESSAGE-ERROR-REGISTRY-APPROVAL-001`

-   领域负责人和协议维护者审批；跨领域时相关领域参与审批。
-   CI 检查；紧急变更不得绕过审计。

#### 56. `MESSAGE-ERROR-REGISTRY-DEPRECATION-001`

-   状态生命周期 ACTIVE → DEPRECATED → RETIRED。
-   错误码永不物理删除；先发布替代码，再逐步停用旧码。

#### 57. `MESSAGE-ERROR-REGISTRY-MIN-COMPATIBILITY-001`

-   每个错误码定义消费者最低兼容要求。
-   关键消费者确认 SDK 与业务逻辑兼容；发布顺序先消费者、后生产者。

#### 58. `MESSAGE-ERROR-ACTION-OVERRIDE-001`

-   defaultAction 是最低安全要求。
-   消费者可采取更严格动作，不得采取更宽松动作；不允许本地覆盖放宽。

> **主题边界：** 用户已明确表示"错误码规范需求到此结束"。Wiki Agent
> 不得自行重开或扩展该主题；仅可按本基线同步已有冻结条目。

## 来源

- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`（2027-01-02，sha256 `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34`）。
