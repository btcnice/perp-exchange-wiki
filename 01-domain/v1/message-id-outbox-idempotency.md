---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md
module: V1 / Message ID / Outbox / Idempotency
---

# V1 需求基线 · ID、Outbox、幂等与恢复

> 需求状态：**Frozen**。基线：2027-01-02；共 81 项中的一部分。

### C. ID、Outbox、幂等与恢复（29--39）

#### 29. `MESSAGE-ID-GENERATION-001`

-   `messageId`、`eventId`、`commandId` 使用 UUIDv7。
-   权威创建方生成并先持久化；重试 / 重放保留原 ID。
-   UUIDv7 的时间有序性不等于业务顺序。

#### 30. `MESSAGE-SAGA-ID-LIFECYCLE-001`

-   `sagaId` 使用 UUIDv7，由 LS Saga 模块生成。
-   先在 MySQL 持久化初始 Saga 状态，再通过 Outbox 发布。
-   一次穿仓恢复流程对应一个 `sagaId`；UNKNOWN / 故障恢复不得另建 Saga。

#### 31. `MESSAGE-ID-OUTBOX-ATOMICITY-001`

-   业务状态与 Outbox 在权威存储中原子提交。
-   Ledger / Insurance Fund 使用 Raft Apply；Matching 使用 JRaft
    Apply；Saga 使用 MySQL 本地事务。
-   Kafka ACK 后才标记 Outbox 已发布；ACK 只代表 Kafka
    接收，不代表业务成功。

#### 32. `MESSAGE-COMMAND-RESULT-SEMANTICS-001`

-   每类 COMMAND 定义对应领域结果 EVENT，不使用通用 `COMMAND_RESULT`
    代替领域语义。
-   一个命令可产生多个事件。
-   必须区分 ACK、受理和业务完成。

#### 33. `MESSAGE-COMMAND-IDEMPOTENCY-SCOPE-001`

-   `commandId` 全局唯一。
-   接收方持久化命令记录；同 ID + 同请求返回首次处理结果；同 ID +
    不同请求拒绝。
-   幂等记录与业务变更原子提交；不能只依赖缓存。

#### 34. `MESSAGE-COMMAND-REQUEST-FINGERPRINT-001`

-   Schema 校验后规范化 Payload 并计算 SHA-256。
-   排除 `commandId` 本身和 Envelope 元数据；Payload 其余业务字段参与。
-   语义相同的 JSON 表示必须得到一致 Hash。

#### 35. `MESSAGE-COMMAND-CANONICALIZATION-001`

-   采用 RFC 8785 JCS，UTF-8。
-   禁止重复 JSON Key、NaN、Infinity。
-   不自动补入 Schema 默认值；排除 `commandId`。
-   提供跨语言一致性测试向量。

#### 36. `MESSAGE-COMMAND-REQUEST-HASH-FORMAT-001`

-   Hash 格式为 `sha256:` + 64 位小写十六进制。
-   Hash 只保存在接收方幂等记录，不放入普通命令 Payload。
-   算法升级必须考虑兼容性。

#### 37. `MESSAGE-COMMAND-IDEMPOTENCY-RETENTION-001`

-   `commandId` 身份记录永久保留，不设置 TTL；可归档但仍须参与幂等判断。
-   至少保留 commandId、messageType、requestHash、终态及结果引用。
-   不要求所有原始请求内容永久在线。

#### 38. `MESSAGE-COMMAND-IDEMPOTENCY-STATE-001`

-   状态：PROCESSING、SUCCEEDED、REJECTED。
-   SUCCEEDED / REJECTED 是终态。
-   同 ID / 同 Hash 返回首次状态；UNKNOWN 是发送方状态。
-   技术故障不得伪装成 REJECTED。

#### 39. `MESSAGE-COMMAND-PROCESSING-RECOVERY-001`

-   恢复时查询权威状态。
-   已完成则补发 / 返回结果；未执行则使用原 ID 继续；执行中跟踪原实例。
-   无法确认时不得盲目重执行；不得新建 commandId 绕过恢复。

## 来源

- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`（2027-01-02，sha256 `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34`）。
