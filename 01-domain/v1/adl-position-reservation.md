---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / ADL Position Reservation
---

# V1 需求基线 · ADL 仓位减少预留

> 需求状态：**Frozen**。基线：2027-01-02。

# 6. ADL 仓位减少预留冻结需求

## 6.1 `ADL-CONCURRENT-RECOVERY-POSITION-RESERVATION-001` — 并发 Recovery 仓位预留

1. ADL Engine 负责候选选择和减仓数量计算。
2. User Ledger Shard 是仓位可减数量和预留数量的最终权威。
3. 请求至少携带：
   - `bankruptcyId`
   - `adlRecoveryId`
   - `adlOrderId`
   - `userId`
   - `symbol`
   - `positionSide`
   - `requestedQty`
4. Ledger Apply 校验实际仓位、方向、可减数量、已有预留、最小交易数量和精度。
5. 计算：`AvailableADLQty = PositionQty - ReservedADLQty`。
6. 计算：`AcceptedQty = min(RequestedQty, AvailableADLQty)`。
7. 接受数量不满足最小交易数量则拒绝。
8. 预留、ADL Engine Order 授权记录、幂等记录和 Outbox 在同一次 Apply 完成。
9. 成交按实际数量减少仓位并消耗对应预留；部分成交未成交部分继续预留。
10. 订单终态释放未成交剩余预留。
11. `adlOrderId` 幂等，不重复预留。
12. 普通用户平仓必须考虑 ADL 预留；按 User Ledger Shard 实际 Apply 顺序和仓位校验，禁止负仓位或意外反向开仓。
13. ADL 预留只防止数量冲突，不冻结资金、不直接改变仓位或账务。
14. 不引入跨 User Shard 分布式锁。

## 6.2 `ADL-REDUCE-ONLY-ORDER-RESERVATION-001` — 普通平仓与 ADL 共享预留

1. 同一用户、同一币对、同一持仓方向的所有减仓订单共享减仓容量。
2. 统一维护 `ReservedNormalCloseQty` 和 `ReservedADLQty`。
3. 计算：`AvailableReduceQty = PositionQty - ReservedNormalCloseQty - ReservedADLQty`。
4. 普通平仓订单被 Ledger 接受后建立未成交数量预留。
5. ADL 只能使用普通平仓预留后的剩余容量。
6. ADL 不自动抢占或取消已接受的普通平仓。
7. 普通平仓和 ADL 成交时按实际成交数量消耗预留；部分成交未成交部分继续预留。
8. 撤单成功释放剩余预留；完全成交后预留归零。
9. 所有预留更新在 User Ledger Shard 权威 StateMachine Apply 中完成。
10. 预留数量与对应订单剩余数量一致，禁止超额减仓。

## 6.3 `ADL-REDUCE-ONLY-RESERVATION-LIFECYCLE-001` — 减仓预留生命周期

1. Ledger 接受订单授权时，同一次 StateMachine Apply 完成订单授权记录、减仓预留、幂等记录和 Outbox。
2. `PENDING_MATCHING`、`ACCEPTED`、`PARTIALLY_FILLED` 保留未成交剩余数量。
3. `CANCEL_PENDING` 继续保留剩余数量。
4. `UNKNOWN` 保留预留，查询/重投原命令，不因超时释放。
5. `REJECTED` 只有 Ledger 确认 Matching 权威拒绝结果后释放全部未成交预留。
6. `CANCELED` 只有 Ledger 收到并处理 Matching 撤单终态、完成相关成交结算后释放剩余预留。
7. `FILLED` 全部成交完成 Ledger 结算后预留归零。
8. `EXPIRED` 只有确认 Matching 终态并完成必要结算后释放预留。
9. OMS、LS、Matching 不能单方面释放 Ledger 仓位预留。
10. 仓位减少预留与资金冻结独立，不直接改变余额或保证金。

## 来源

- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02）。
