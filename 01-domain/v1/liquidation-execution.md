---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / Liquidation Execution
---

# V1 需求基线 · Liquidation Execution

> 需求状态：**Frozen**。基线：2027-01-02。

# 3. Liquidation Execution（强平执行）冻结需求

> 本章是原 Liquidation Execution 模块的冻结基线。Risk Recovery Saga 是后续独立模块，见第 4 章。

## 3.1 `LIQUIDATION-EXECUTION-COMMAND-IDEMPOTENCY-001` — 强平执行命令幂等

1. 区分 Task、Execution、Command 三层身份：
   - `liquidationId`：Ledger 生成的强平 Task ID；
   - `executionId`：LS 生成的一次独立 IOC 执行尝试 ID；
   - `commandId`：LS 生成的一次具体操作命令 ID，同一动作重试复用；
   - `clientOrderId`：LS 生成的 Matching 客户端订单 ID；
   - `exchangeOrderId`：Matching 生成的正式订单 ID；
   - `fillEventId`：Matching 单笔成交事实 ID。
2. Matching 负责订单创建幂等。
3. Ledger 负责 `fillEventId` 成交账务幂等。
4. LS 不自行结算成交。
5. ID 最终编码、数据库唯一索引、保留周期仍待实现设计。

## 3.2 `LIQUIDATION-ORDER-AUTHORIZATION-001` — 强平订单创建与授权

1. LS 不直接创建有交易效力的 Matching 强平订单。
2. LS 通过 `ledger.user-command` 请求 Ledger 创建强平订单。
3. Ledger StateMachine Apply 校验任务、执行身份和业务状态。
4. Ledger Outbox 发布 `ledger.matching-command`。
5. Matching 只执行 Ledger 授权订单。
6. 订单来源标记为 `orderSource=LIQUIDATION`。
7. Matching 事实经 `matching.execution-event` 返回；Ledger 负责结算并向 LS 发布业务结果。

## 3.3 `LIQUIDATION-MATCHING-ORDER-EVENT-PROTOCOL-001` — 强平订单事件协议

1. Matching 订单状态事件与成交事实事件分开表达。
2. 使用现有 `matching.execution-event`，不新建 Topic。
3. 事件携带 `liquidationId`、`executionId`、`commandId`、`clientOrderId`、`exchangeOrderId`。
4. 每条事件有唯一 `eventId`，每笔成交有唯一 `fillEventId`。
5. 同 Symbol `symbolSequence` 单调递增。
6. Ledger 消费 Matching 事件并完成成交结算。
7. 同一次 Raft Apply 产生的事件进入 Outbox，按序发布；不能部分发布就确认整个 Apply。
8. 建议事件类型包括 `ORDER_ACCEPTED`、`ORDER_REJECTED`、`FILL`、`ORDER_CANCELED`、`ORDER_FILLED`、`ORDER_EXPIRED`；最终 Schema 仍待确定。
9. Fill 字段候选包括 tradeId、fillPrice、fillQty、fee、feeCurrency、liquidityRole。
10. 终态事件字段候选包括 originalQty、cumulativeFilledQty、remainingQty、terminalReason。
11. `FILL_SETTLED` 仅在 Ledger 已完成结算后产生。

## 3.4 `LIQUIDATION-ORDER-UNKNOWN-RESULT-001` — 提交超时与 UNKNOWN

1. 命令提交超时进入 `UNKNOWN`，不能直接视为业务失败。
2. LS 持久化原命令及关联 ID，包括 `commandId`、`executionId`、`clientOrderId`。
3. 优先按原 `commandId` 查询 Ledger 命令结果。
4. 查询不到时只允许原 `commandId`、原请求内容重投。
5. Ledger StateMachine 持久化命令幂等记录并纳入 Snapshot。
6. 重复命令返回原结果，不重复产生经济效果。
7. Ledger 命令成功不等于 Matching 接受订单。
8. Matching 接受、成交、Ledger 结算、订单终态分别确认。
9. UNKNOWN 未解决前，不允许创建下一次 IOC。

## 3.5 `LIQUIDATION-CANCEL-FILL-RACE-001` — 撤单与成交竞态

1. 撤单经 `LS → Ledger → Outbox → Matching` 授权链路。
2. 使用独立 `cancelCommandId`，同一撤单重试复用。
3. Matching 在对应 Symbol JRaft Group 内串行处理撮合与撤单。
4. 按实际 Apply 顺序决定成交和撤单结果。
5. 撤单结果携带 `exchangeOrderId`、`cumulativeFilledQty`、`remainingQty`。
6. 撤单成功只代表剩余数量取消，不代表此前没有成交。
7. 所有 Fill 独立进入 Ledger 结算。
8. LS 等待订单终态及相关 Fill Ledger 结算确认。
9. 撤单 UNKNOWN 时，不允许创建下一次 IOC。
10. Ledger 为撤单持久化命令幂等记录，并通过 Outbox 发布 Matching 撤单命令。

## 3.6 `LIQUIDATION-EXECUTION-COMPLETION-BARRIER-001` — Execution 完成屏障

Execution 完成必须同时满足：

1. Matching 订单终态已确认。
2. 所有成交事实已完成 Ledger 结算。
3. Matching 累计成交数量与 Ledger 已结算成交数量一致。

其他规则：

- Matching 终态经 Ledger 处理后通知 LS。
- LS 按 `fillEventId` 追踪每笔成交结算。
- 数量使用整数最小交易单位比较，禁止浮点比较。
- 数量守恒校验失败进入异常待处理，不得启动下一次 IOC。
- LS 持久化终态、成交明细和结算进度。
- Kafka 重复或乱序不能导致 Execution 提前完成。
- 数量关系示例：`OriginalQty = CumulativeFilledQty + CanceledQty`，且 Ledger settled fill 集合与数量必须和 Matching 累计成交量一致。

## 3.7 `LIQUIDATION-TASK-EXECUTION-BLOCKED-001` — Task 与 Execution 分离

1. Execution 是一次订单尝试；Liquidation Task 是完整强平义务。
2. 单次 Execution 失败、拒绝或超时，不自动终止 Task。
3. `EXECUTION_BLOCKED` 是 LS 本地编排状态，不是 Ledger 业务状态。
4. BLOCKED 时强平保护继续有效，不恢复普通交易。
5. 恢复前确认原 Execution 订单状态及全部成交结算状态。
6. Task 是否 COMPLETED 由 Ledger 权威复核确认。
7. 破产缺口按 Insurance Fund → ADL → 平台损失顺序处理。
8. 不新增 Kafka Topic，不增加 Ledger 强平业务状态。

## 3.8 `LIQUIDATION-WORKER-FENCING-001` — LS 多实例 Fencing

1. MySQL Lease 负责 Worker 竞争；单调递增 Fencing Token 标识执行权代际；Ledger StateMachine 是最终安全边界。
2. 同一 Task 同时仅一个有效 Lease 持有者。
3. 每次接管取得更大的 Token。
4. 新 Worker 获得 Lease 后，先向 User Shard 提交 `ACQUIRE_LIQUIDATION_WORKER`，Ledger Apply 持久化当前 Token。
5. Ledger 确认后新 Worker 才能发起新的强平业务命令。
6. 可能改变强平执行进度的命令携带 Token；旧 Token 返回 `STALE_FENCING_TOKEN`。
7. 覆盖创建订单、撤单、下一次 IOC、恢复 BLOCKED 等操作。
8. 已进入 Matching 的旧订单不会因换 Worker 自动撤销；仍按 Matching 真实状态和 Ledger 结算处理。
9. Lease 时长、续租和 Token 具体字段仍待实现设计。

## 3.9 `LIQUIDATION-EXECUTION-SCHEDULING-001` — 强平执行调度

1. 同一 Task 串行执行，同一时刻最多一个未完成 Execution。
2. 分批 IOC，不一次性提交全部数量。
3. 下一笔 IOC 必须等待上一笔 Completion Barrier。
4. 每笔 IOC 不超过当前剩余目标。
5. 新 IOC 前检查有效 Mark Price、盘口和滑点保护。
6. 每笔 Execution 完成后重新评估账户风险并重新计算剩余目标，不沿用 Task 创建时固定数量。
7. IOC 未成交数量不算成交。
8. 停止条件：强平完成、风险恢复、Mark/book 无效、Execution UNKNOWN/BLOCKED、执行安全限制触发。
9. 执行次数、时长和单笔数量算法数值待验收。

## 3.10 `LIQUIDATION-POST-EXECUTION-RISK-RECHECK-001` — 成交后风险复核

1. Ledger 最终裁决，LS 编排，Risk Engine 只做候选发现和辅助计算。
2. 每笔 Execution 通过 Completion Barrier 后请求 Ledger 风险复核。
3. Ledger 返回：
   - `LIQUIDATION_REQUIRED`：仍需强平，重新计算目标；
   - `LIQUIDATION_RECOVERED`：恢复，停止并完成 Task；
   - `RISK_DATA_INVALID`：暂停新 IOC，进入 BLOCKED。
4. 触发阈值 `healthRatio <= 1`。
5. 恢复阈值 `healthRatio >= 1 + BufferRatio`。
6. BufferRatio 数值待回测。

## 3.11 `LIQUIDATION-FAILURE-RETRY-POLICY-001` — 失败分类与重试

1. 技术暂时失败：有界退避重试。
2. 业务拒绝：不盲目重试，判断是否需要新执行计划。
3. 正常 IOC 结果（包括零成交）：Completion Barrier 后风险复核。
4. UNKNOWN：查询或重投原命令，不能创建替代命令。
5. 同命令重试复用 `commandId` 和原请求内容。
6. 重试前校验 Fencing Token。
7. 超时不释放强平保护。
8. 限制分命令级、Execution 级、Task 级；具体数值和退避参数待确定。
9. 达到限制进入 BLOCKED，不自动终止 Task。
10. 恢复时核实原订单及结算状态，再做 Ledger 风险复核。

## 3.12 `LIQUIDATION-LEDGER-MATCHING-RECONCILIATION-001` — Ledger / Matching 对账

1. 事件驱动核对 + 定期全量核对。
2. Matching 是订单和成交事实权威；Ledger 是结算账务权威；LS 只编排。
3. 使用 `liquidationId`、`executionId`、`exchangeOrderId`、`fillEventId` 关联。
4. Matching 有 Fill 而 Ledger 无结算：按原 fillEventId 恢复消费。
5. Ledger 已结算而 LS 未确认：查询或重取原结果。
6. 数量不一致：BLOCKED。
7. 终态缺失：查询 Matching。
8. 关联 ID 或成交内容冲突：严重异常，禁止自动修正。
9. 差异未解决前禁止下一笔 IOC 和 Task 完成。
10. 对账幂等；MySQL 投影不是权威。

## 3.13 `LIQUIDATION-SERVICE-STARTUP-RECOVERY-001` — LS 启动恢复

1. LS 重启不立即执行强平。
2. 先加载本地 Task、Execution、Command。
3. 查询 Ledger Task、Token、Matching 订单和 Fills，并核对结算状态。
4. 不一致进入 BLOCKED。
5. 状态一致后竞争 MySQL Lease，取得新 Token，并通过 Ledger `ACQUIRE_LIQUIDATION_WORKER`。
6. 原 Execution 未完成不得创建新 IOC。
7. 原订单仍活动则恢复跟踪；UNKNOWN 查询/重投原命令；未结算 Fill 恢复原结算。
8. 恢复期间保持强平保护。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
