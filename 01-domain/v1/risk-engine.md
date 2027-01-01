---
status: approved
owner: lead
updated: 2027-01-01
requirement_status: Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Risk Engine
---

# V1 需求基线 · Risk Engine

> 需求状态：**Frozen**。V1 需求基线；Risk Engine 只产生候选，不直接执行。

### 2.3 风险服务分片

-   Risk Engine 使用 3 个分片。
-   每个 Risk Engine 分片只负责对应 User Shard 的用户风险状态。
-   每个 Risk Engine 分片消费全市场 Mark
    Price，以便重估自己负责用户的所有相关仓位。

------------------------------------------------------------------------

## 6. Risk Engine（已冻结）

### 6.1 双路径风险发现

-   使用实时增量计算 + 定时全量校验的双路径。
-   Risk Engine 只生成风险候选，不直接修改账户、资金或仓位。
-   全量扫描发现的问题也进入同一候选工作流，不能直接绕过 Liquidation
    Service / Ledger。

### 6.2 输入与状态归属

-   所有 Risk Engine 分片消费全部 `market.mark-price`。
-   每个 Symbol 维护 sequence 连续性；发生 gap 时对应 Symbol
    数据失效，不能继续基于不完整行情生成可靠候选。
-   Ledger 风险事件按 User Shard 路由。
-   每个 Risk Engine 分片只处理其负责的用户。
-   对用户某一 Mark Price 更新，需要重估该用户所有相关 Cross
    仓位，而不只是更新的单一币对。

### 6.3 Ledger 风险快照

-   Ledger 在风险相关权威状态变化时，输出用户完整风险快照。
-   快照包含完整账户风险字段和全部有效仓位。
-   Risk Engine
    以完整快照原子替换本地用户状态；拒绝旧版本，重复事件幂等。
-   Account Version 与 Position Version 必须构成一致版本对。
-   Mark Price 更新不要求 Ledger 产生风险快照。
-   风险相关触发变化包括成交/仓位变化、保证金变化、资金费率、风险相关余额变化、强平和
    ADL。

### 6.4 风险快照版本

-   `riskSnapshotVersion` 在 Ledger StateMachine Apply
    中递增，并与风险快照 Outbox 原子生成。
-   快照至少包含：
    -   `userId`
    -   `userShardId`
    -   `riskSnapshotVersion`
    -   `sourceLedgerRaftIndex`
    -   `accountVersion`
    -   `positionVersion`
    -   `positions`
    -   `accountRiskState`
-   Risk Engine 只接受更高版本；版本可跳跃。
-   `sourceLedgerRaftIndex` 用于追踪，不代替风险快照版本。

### 6.5 Risk Engine 恢复

-   恢复顺序：本地 Snapshot + Kafka Replay + Mark Price 恢复/sequence
    连续性确认 + Ledger 全量校验。
-   完成 Ledger 全量校验前不得发出强平候选。
-   本地 RocksDB 状态与 Topic/Partition checkpoint 在同一个 WriteBatch
    原子更新。
-   WAL sync 后才提交 Kafka Offset。
-   Checkpoint 每 5 分钟保存，保留最近 3 份。
-   从 checkpoint 恢复后继续 replay，并在重新通过 Ledger
    全量校验前保持候选输出关闭。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
