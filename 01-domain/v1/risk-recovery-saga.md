---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / Risk Recovery Saga
---

# V1 需求基线 · Risk Recovery Saga

> 需求状态：**Frozen**。基线：2027-01-02。
> 2027-01-02 消息协议/Saga Step/Attempt/Retry Policy 的 81 项冻结需求另见：
> [消息协议基础](message-protocol.md)、[ID/Outbox/幂等](message-id-outbox-idempotency.md)、
> [错误码治理](message-error-governance.md)、[Saga Step/Attempt](saga-step-attempt.md)、
> [Attempt 快照/Outbox/Retry Policy](saga-attempt-outbox-retry.md)。

# 5. Risk Recovery Saga 冻结需求

## 5.1 `RISK-RECOVERY-SAGA-STATE-MACHINE-001` — Saga 状态机与持久化恢复

1. Risk Recovery Saga 是 Liquidation Service 内独立模块，与原 Liquidation Execution Module 分离。
2. Saga 状态持久化在 LS MySQL，不依赖内存。
3. 每个步骤先持久化待执行状态，再发送命令；收到权威结果后才能持久化完成状态。
4. 重试复用原业务幂等 ID 和原请求内容，不得因超时/重启创建新业务身份。
5. LS 重启后先恢复 Saga 状态，再查询各权威服务执行结果，核实后继续。
6. MySQL 只保存编排状态，不是资金或成交账务权威。
7. 权威边界：
   - User Ledger Shard：ADL 成交结算；
   - Insurance Fund Ledger Group：保险赔付、ADL 覆盖登记、平台损失核销；
   - LS：Saga 状态和步骤编排。
8. Kafka 发送成功不代表业务步骤完成；必须获得权威结果。
9. 状态冲突、金额不一致、UNKNOWN 无法确认时进入 `BLOCKED`，不越过未确认步骤。
10. 状态流：
    `CREATED → INSURANCE_PENDING → INSURANCE_COMPLETED → ADL_PENDING → ADL_IN_PROGRESS → ADL_COMPLETED → PLATFORM_LOSS_PENDING → COMPLETED`
11. 异常可进入 `BLOCKED`。
12. `ADL_COMPLETED` 包含 ADL 已完成，或已得到可信的无法继续回收结论。

## 5.2 `RISK-RECOVERY-SAGA-EVENT-RELIABILITY-001` — Inbox / Outbox 可靠性

1. LS 使用 MySQL Inbox/Outbox 实现可靠事件和命令，不引入分布式事务。
2. 外部事件使用 `eventId` 幂等，先登记 `saga_inbox`。
3. Inbox 登记、Saga 状态更新、Saga Step 更新及下一步 Outbox 命令创建，必须在同一 MySQL 本地事务完成。
4. Outbox Publisher 异步发送 Kafka；失败可重试；不确定是否成功时允许重复投递。
5. 接收方使用稳定业务 ID 幂等。
6. 每个 Saga 有单调递增 `version`，状态转换校验当前状态和版本，禁止旧事件回退。
7. 未满足前置条件的事件可以持久化，但不能越过依赖步骤。
8. 非法状态转换和无法自动解决的事件冲突进入异常处理，不能强制覆盖状态。
9. Kafka 至少一次投递，不依赖端到端 Exactly Once。
10. 表结构基线：`saga_instance`、`saga_step`、`saga_inbox`、`saga_outbox`。

## 5.3 `RISK-RECOVERY-SAGA-WORKER-FENCING-001` — Saga Worker Fencing

1. 同一个 `sagaId` 同一时刻只能一个有效 Worker 推进。
2. MySQL Lease 负责竞争执行权。
3. 每次成功接管取得更大的单调递增 `fencingToken`。
4. 状态变更校验 `sagaId`、`fencingToken`、`version` 和预期状态。
5. 状态更新与 Outbox 创建在同一 MySQL 事务，事务内校验 Fencing Token。
6. 旧 Worker 失去执行权后不能推进。
7. 不同 Saga 可并行。
8. Saga Fencing 作用域为 `sagaId`；与 Liquidation Task Fencing 分开。
9. 底层 Lease 实现可以复用，但 Token 不混用。

## 5.4 `RISK-RECOVERY-SAGA-TIMEOUT-RETRY-001` — 超时、重试和 UNKNOWN

1. 命令超时：未收到响应进入 `UNKNOWN`。
2. 步骤超时：业务步骤长期未完成，触发恢复检查。
3. Saga 超时：整个流程长期未完成，告警/升级，不自动终止。
4. Insurance Fund 超时使用原 `bankruptcyId`、`insuranceClaimId`、`commandId` 查询或重投，不创建第二笔赔付。
5. ADL Recovery 超时使用原 `adlRecoveryId` 查询，不创建新 Recovery。
6. ADL 覆盖聚合超时使用原 `fillEventId` 和原凭证重试；登记/对账未完成不得最终核销。
7. Platform Loss 超时查询原核销记录；未查到时重投原 `commandId`，不得创建新命令。
8. 技术异常有界指数退避；业务拒绝先判断业务条件。
9. UNKNOWN 优先查询权威结果。
10. 达到重试限制进入 `BLOCKED`，不自动终止。
11. 人工介入只能查询、恢复、原命令重投或受控修复，不能改权威账务。
12. 长期 BLOCKED、服务故障和超时均不能作为平台损失核销理由。
13. 只有 ADL 合法终止、成交结算、覆盖登记和金额对账完成，才能平台损失核销。
14. 具体超时阈值、重试次数和退避参数留待验收/故障演练。

## 5.5 `RISK-RECOVERY-SAGA-OPERATIONS-001` — 人工介入与运维权限

允许操作：

- `QUERY_STATUS`：查询 Saga、Step 和权威账务状态。
- `RECONCILE`：触发 LS 与 Ledger 对账。
- `RETRY_COMMAND`：使用原 ID 和原请求重投。
- `REPLAY_EVENT`：幂等重放已有事件。
- `RESUME_SAGA`：异常解决后恢复 Saga。
- `PAUSE_SAGA`：暂停后续步骤，不改变业务事实。

禁止操作：

1. 直接修改 Bankruptcy、Insurance Fund Coverage、ADL Coverage、Platform Loss 等权威金额。
2. 手动把 Saga 改为 `COMPLETED`。
3. 绕过 ADL 终止条件进入平台损失核销。
4. 用新业务身份替代 UNKNOWN 的原赔付、ADL Recovery、平台核销命令。
5. 绕过 Fencing Token 推进 Saga。

角色：

- `Observer`：只读查询。
- `Operator`：对账、原命令重试、事件重放、暂停。
- `Approver`：审批恢复推进。
- `RESUME_SAGA` 必须双人审批；系统先核实权威结果再推进。

审计字段至少包括：`operationId`、`sagaId`、`bankruptcyId`、`operatorId`、操作类型、原因、前后状态、`fencingToken`、时间和结果。

人工只能改变执行控制，不能伪造或改写业务事实。

## 5.6 `RISK-RECOVERY-SAGA-COMPENSATION-POLICY-001` — 正向恢复，不自动回滚

1. 已完成经济事实不因后续步骤失败自动回滚。
2. Insurance Fund 已赔付不因 ADL 失败撤销。
3. 已完成 ADL 成交及仓位/余额变化保留，不因后续 ADL 失败恢复原仓位。
4. ADL 覆盖登记失败，重试原 `fillEventId` 凭证，不撤销 ADL 结算。
5. Platform Loss 超时查询原结果或重投原命令，不重复记账。
6. 技术异常通过幂等重试、权威对账和正向恢复处理；不能安全推进则 `BLOCKED`。
7. 真正账务错误走独立、可审计 Ledger 冲正/调整流程，产生新账务记录。
8. 禁止修改或删除历史 Posting 实现回滚。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
