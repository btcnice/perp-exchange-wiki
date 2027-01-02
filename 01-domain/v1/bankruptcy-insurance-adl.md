---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / Bankruptcy / Insurance / ADL / Platform Loss
---

# V1 需求基线 · Bankruptcy / Insurance Fund / ADL / Platform Loss

> 需求状态：**Frozen**。基线：2027-01-02。

# 4. Bankruptcy / Insurance Fund / ADL / Platform Loss 冻结需求

## 4.1 `LIQUIDATION-RISK-RECOVERY-SAGA-OWNERSHIP-001` — Saga 模块归属

1. V1 不新增独立 Risk Recovery Orchestrator 服务。
2. Liquidation Service 内新增独立 Risk Recovery Saga 模块。
3. Saga 模块与原 Liquidation Execution Module 分离，各自独立业务状态机。
4. Execution Module 负责强平 Task、Execution、IOC、Completion Barrier、风险复核和穿仓确认。
5. Risk Recovery Saga Module 负责接收确认穿仓缺口、创建并推进 Saga，协调 Insurance Fund、ADL、平台损失和 Saga 完成。
6. LS 只编排，不直接修改余额、仓位或账务。
7. Insurance Fund Ledger Group 负责保险基金赔付。
8. 候选用户所属 Ledger Shard 负责 ADL 仓位和账务。
9. 平台损失通过明确账务命令记录。
10. 跨 Ledger Group 使用 Saga，不做跨 Raft Group 原子事务。

## 4.2 `BANKRUPTCY-RECORD-CREATION-001` — Bankruptcy 创建

1. Bankruptcy 只能由产生穿仓账务的 User Ledger Shard 创建。
2. LS 不自行计算或创建权威穿仓记录；Risk Engine、Insurance Fund Group 也无创建权。
3. Bankruptcy 与最终穿仓账务结果在同一次 User Ledger StateMachine Apply 持久化。
4. 至少包含：
   - `bankruptcyId`
   - `userId`
   - `symbol`
   - `positionSide`
   - `liquidationId`
   - `bankruptcyAmount`
   - `bankruptcyPrice`
   - `createdAt`
5. V1 使用 USDT，金额采用整数最小单位。
6. 原始金额确认后其他服务不能修改。
7. User Ledger Outbox 发布事件；LS 按 `bankruptcyId` 幂等创建 Saga。
8. 重复事件不创建第二个 Saga。
9. LS 可通过恢复扫描补齐，但不能重新创建 Bankruptcy。
10. `bankruptcyId` 标识穿仓事实，`sagaId` 标识恢复流程；一笔 Bankruptcy 对应一个 Recovery Saga。

## 4.3 `INSURANCE-FUND-BANKRUPTCY-COVERAGE-001` — Insurance Fund 赔付

1. LS 提交赔付申请；独立第 4 个 Insurance Fund Ledger Group 是赔付金额和资金变化的唯一权威。
2. 一笔 Bankruptcy 只产生一次 Insurance Fund Claim。
3. 定义：
   - `D`：原始穿仓金额；
   - `B`：Apply 时可用保险基金余额；
   - `P`：实际赔付；
   - `R`：剩余缺口。
4. 计算：`P = min(D, B)`；`R = D - P`。
5. V1 使用 USDT 整数最小货币单位，不透支、不允许负余额。
6. 同一次 StateMachine Apply 完成命令/Bankruptcy 幂等校验、是否已赔付检查、读取余额、决定金额、Posting、Claim、Outbox。
7. `bankruptcyId`、`insuranceClaimId`、`commandId` 各自承担不同身份职责。
8. 重复请求返回首次 Apply 结果，不重新计算赔付。
9. 不足额部分进入 ADL。
10. 已完成赔付不因 ADL 后续失败直接回滚。
11. 不为同一 Bankruptcy 自动追加第二笔赔付。

## 4.4 `ADL-BANKRUPTCY-RECOVERY-COORDINATION-001` — ADL Recovery 协同

1. LS Risk Recovery Saga 创建 ADL Recovery 请求并跟踪推进。
2. ADL Engine 负责候选选择、减仓数量计算及执行协调。
3. 候选用户所属 Ledger Shard 最终校验并创建 ADL Engine Order。
4. Matching 按正常订单簿规则撮合。
5. Ledger 确认实际 ADL 经济结算金额。
6. ADL 排名：同币对反向盈利仓，`score = P × L`，使用最新风险快照，Ledger 最终复核。
7. ADL Engine Order 由候选用户所属 Ledger Shard Outbox 创建，Matching 正常撮合。
8. 正常成交价格用于撮合；Bankruptcy Price 用于经济损失分摊。
9. `bankruptcyId` 标识原始穿仓；`adlRecoveryId` 标识逻辑 ADL Recovery。
10. 一笔 Bankruptcy 最多一个逻辑 ADL Recovery；一个 Recovery 可包含多个候选和多个 ADL Engine Order。
11. 重试复用原业务身份。
12. 覆盖金额只能依据 Ledger 已完成结算确认；不能凭候选选出、订单创建或 Matching 成交认定。
13. 使用 `fillEventId` 幂等；ADL 覆盖不得超过当前剩余缺口。
14. LS 不自行计算或修改覆盖金额。
15. 部分覆盖逐批更新剩余缺口；ADL 无法继续或达到安全限制时，剩余部分进入平台损失。
16. 已完成 ADL 结算不回滚。

## 4.5 `BANKRUPTCY-PLATFORM-LOSS-ACCOUNTING-001` — 平台承担剩余穿仓损失

1. V1 不新增第 5 个 Ledger JRaft Group。
2. 复用第 4 个 Insurance Fund Ledger Group，同时维护：
   - Insurance Fund 余额；
   - 独立 Platform Loss 账务账户；
   - Bankruptcy Recovery 最终核销记录。
3. Platform Loss 是独立账务分类账户，不从 Insurance Fund 余额扣款。
4. 定义：
   - `D`：原始穿仓；
   - `P`：保险基金赔付；
   - `A`：ADL 实际覆盖；
   - `L`：平台承担。
5. 公式：`L = D - P - A`；`D = P + A + L`；`L >= 0`。
6. 金额采用整数最小货币单位。
7. LS 提交最终核销申请；Insurance Fund Ledger Group 权威校验金额和账务。
8. 同一次 Apply 完成身份校验、保险赔付核验、ADL 已结算覆盖核验、剩余缺口计算、Platform Loss Posting、最终核销记录、Outbox。
9. 重复命令返回首次结果，不重复记账。
10. Saga `COMPLETED` 条件：保险赔付已确定；ADL 已完成或确认无法继续；所有 ADL 成交已 Ledger 结算；平台损失已入账；金额守恒。

## 4.6 `ADL-RECOVERY-COVERAGE-AGGREGATION-001` — ADL 覆盖金额跨 Shard 汇总

1. User Ledger Shard 在完成 ADL 成交账务结算的同一次 StateMachine Apply 中生成权威 `ADL Recovery Settlement Receipt`。
2. Receipt 至少包含：
   - `bankruptcyId`
   - `adlRecoveryId`
   - `fillEventId`
   - `userId`
   - `userShardId`
   - `coveredAmount`
   - `settlementId`
3. User Shard Outbox 发布结算确认事件。
4. LS 按 `fillEventId` 幂等汇总，不自行计算或推测覆盖金额。
5. LS 将凭证提交给 Insurance Fund Ledger Group，由其按 `fillEventId` 幂等登记。
6. 同一成交只能登记一次，累计 ADL 覆盖金额不得超过该 Bankruptcy 当前剩余缺口。
7. 平台损失核销只使用 Insurance Fund Ledger Group 已登记的 ADL 覆盖金额。
8. LS 汇总金额与 Insurance Fund Ledger Group 登记金额不一致时，暂停最终核销并对账；禁止直接修正累计金额。
9. 异步链路，不引入跨 Raft Group 原子事务。

# 8. 已冻结的 Liquidation / ADL 业务处理顺序

V1 穿仓损失恢复顺序：

```text
User Ledger Shard confirms Bankruptcy
  -> Liquidation Service Risk Recovery Saga
  -> Insurance Fund payout
  -> ADL Recovery
  -> Platform Loss accounting
  -> Saga COMPLETED
```

重要约束：

1. Bankruptcy 是 User Ledger Shard 产生的权威穿仓事实。
2. Insurance Fund 赔付由独立 Insurance Fund Ledger Group 决定。
3. ADL 成交由候选用户所属 User Ledger Shard 完成权威结算。
4. ADL 覆盖金额只认 Ledger Settlement Receipt，并由 Insurance Fund Ledger Group 登记。
5. 剩余缺口由 Platform Loss 账务记录。
6. 跨 Ledger Group 不做分布式原子事务，采用持久化 Saga、Inbox/Outbox、幂等和权威结果查询。
7. 已完成经济事实不自动回滚，采用 Forward Recovery。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
