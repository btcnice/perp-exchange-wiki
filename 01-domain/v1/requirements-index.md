---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Partially Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / Requirements Index
---

# V1 需求 ID 索引

> 说明：保留所有稳定需求 ID；2027-01-02 新增 37 个显式 ID，2027-01-01 历史 15 个 ID 继续保留。
> 未冻结/部分冻结的项见 [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md)。

## 1. 2027-01-02 冻结需求 ID（37 个）

| 需求 ID | 名称 | 详细文档 |
|---|---|---|
| `LIQUIDATION-EXECUTION-COMMAND-IDEMPOTENCY-001` | 强平执行命令幂等 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-ORDER-AUTHORIZATION-001` | 强平订单创建与授权 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-MATCHING-ORDER-EVENT-PROTOCOL-001` | 强平订单事件协议 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-ORDER-UNKNOWN-RESULT-001` | 提交超时与 UNKNOWN | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-CANCEL-FILL-RACE-001` | 撤单与成交竞态 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-EXECUTION-COMPLETION-BARRIER-001` | Execution 完成屏障 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-TASK-EXECUTION-BLOCKED-001` | Task 与 Execution 分离 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-WORKER-FENCING-001` | LS 多实例 Fencing | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-EXECUTION-SCHEDULING-001` | 强平执行调度 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-POST-EXECUTION-RISK-RECHECK-001` | 成交后风险复核 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-FAILURE-RETRY-POLICY-001` | 失败分类与重试 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-LEDGER-MATCHING-RECONCILIATION-001` | Ledger / Matching 对账 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-SERVICE-STARTUP-RECOVERY-001` | LS 启动恢复 | [liquidation-execution.md](liquidation-execution.md) |
| `LIQUIDATION-RISK-RECOVERY-SAGA-OWNERSHIP-001` | Saga 模块归属 | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) |
| `BANKRUPTCY-RECORD-CREATION-001` | Bankruptcy 创建 | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) |
| `INSURANCE-FUND-BANKRUPTCY-COVERAGE-001` | Insurance Fund 赔付 | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) |
| `ADL-BANKRUPTCY-RECOVERY-COORDINATION-001` | ADL Recovery 协同 | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) |
| `BANKRUPTCY-PLATFORM-LOSS-ACCOUNTING-001` | 平台承担剩余穿仓损失 | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) |
| `ADL-RECOVERY-COVERAGE-AGGREGATION-001` | ADL 覆盖金额跨 Shard 汇总 | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) |
| `RISK-RECOVERY-SAGA-STATE-MACHINE-001` | Saga 状态机与持久化恢复 | [risk-recovery-saga.md](risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-EVENT-RELIABILITY-001` | Inbox / Outbox 可靠性 | [risk-recovery-saga.md](risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-WORKER-FENCING-001` | Saga Worker Fencing | [risk-recovery-saga.md](risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-TIMEOUT-RETRY-001` | 超时、重试和 UNKNOWN | [risk-recovery-saga.md](risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-OPERATIONS-001` | 人工介入与运维权限 | [risk-recovery-saga.md](risk-recovery-saga.md) |
| `RISK-RECOVERY-SAGA-COMPENSATION-POLICY-001` | 正向恢复，不自动回滚 | [risk-recovery-saga.md](risk-recovery-saga.md) |
| `ADL-CONCURRENT-RECOVERY-POSITION-RESERVATION-001` | 并发 Recovery 仓位预留 | [adl-position-reservation.md](adl-position-reservation.md) |
| `ADL-REDUCE-ONLY-ORDER-RESERVATION-001` | 普通平仓与 ADL 共享预留 | [adl-position-reservation.md](adl-position-reservation.md) |
| `ADL-REDUCE-ONLY-RESERVATION-LIFECYCLE-001` | 减仓预留生命周期 | [adl-position-reservation.md](adl-position-reservation.md) |
| `ADL-SYMBOL-RECOVERY-SCHEDULING-001` | Symbol FIFO 调度 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-FENCING-001` | Symbol 级调度执行权 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-BLOCKED-HEAD-OF-LINE-001` | 队首阻塞 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-QUEUE-ENQUEUE-IDEMPOTENCY-001` | FIFO 入队原子性与幂等 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-QUEUE-START-ATOMICITY-001` | 队首启动原子性 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-QUEUE-COMPLETION-ADVANCEMENT-001` | 完成与队列释放 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-SAGA-CONSISTENCY-001` | Scheduler / Saga 状态一致性 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-SCHEDULER-RECONCILIATION-001` | Scheduler / Saga 对账 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |
| `ADL-SYMBOL-LEASE-LIFECYCLE-001` | Lease 生命周期、续租与接管 | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) |

## 2. 2027-01-01 历史冻结需求 ID（15 个，保留）

| 需求 ID | 名称 | 详细文档 |
|---|---|---|
| `LIQUIDATION-WORKFLOW-STATE-MACHINE-001` | 职责边界与工作流 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-TASK-UNIQUENESS-001` | 强平任务唯一性 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-CANDIDATE-INBOX-001` | 候选 Inbox | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-STATE-OWNERSHIP-001` | 状态归属 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-PERSISTENCE-MODEL-001` | LS 持久化模型 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-ID-GENERATION-001` | ID 体系 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-REQUEST-IDEMPOTENCY-001` | requestId 幂等 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-COMMAND-CHANNEL-001` | Ledger 命令通道 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-RESULT-CATEGORY-001` | Ledger 命令结果类别 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-AUTHORITATIVE-RECHECK-001` | Ledger 权威风险复核 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-LEDGER-MARK-PRICE-INGRESS-001` | Ledger Mark Price Ingress | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-CROSS-PRICE-SNAPSHOT-001` | Cross 多币对价格快照 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-CROSS-SNAPSHOT-VERSION-BINDING-001` | Cross 账户/仓位版本绑定 | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-MARK-PRICE-FRESHNESS-VALIDATION-001` | Mark Price Freshness Validation | [liquidation-service.md](liquidation-service.md) |
| `LIQUIDATION-EXECUTION-PRICE-REVALIDATION-001` | Mark Price Admission 与执行前重新校验 | [liquidation-service.md](liquidation-service.md) |

## 3. Open / Partially Frozen ID

- 未冻结和部分冻结的 ID、状态、已冻结/未冻结部分见
  [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md)。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
