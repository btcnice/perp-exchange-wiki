---
status: approved
owner: lead
updated: 2027-01-02
requirement_status: Frozen
requirement_source: V1_Frozen_Requirements_Baseline_2027-01-02.md
module: V1 / Overview
---

# V1 需求基线总览

> 需求基线：**V1 Frozen Requirements - 2027-01-02**
> 需求状态：**Frozen**（范围/架构/模块边界已冻结；未冻结项见 Open Items，不混入本文）
> 本项目只维护 V1 需求基线；历史方案不混入 V1 冻结基线。

## 模块页面

| 模块 | 页面 | 状态 |
|---|---|---|
| Matching | [matching.md](matching.md) | Frozen |
| Ledger | [ledger.md](ledger.md) | Frozen |
| Risk Engine | [risk-engine.md](risk-engine.md) | Frozen |
| Liquidation Service（2027-01-01 基线） | [liquidation-service.md](liquidation-service.md) | Partially Frozen |
| Liquidation Execution（2027-01-02） | [liquidation-execution.md](liquidation-execution.md) | Frozen |
| Bankruptcy / Insurance / ADL / Platform Loss | [bankruptcy-insurance-adl.md](bankruptcy-insurance-adl.md) | Frozen |
| Risk Recovery Saga | [risk-recovery-saga.md](risk-recovery-saga.md) | Frozen |
| 消息协议基础与协议异常 | [message-protocol.md](message-protocol.md) | Frozen |
| ID / Outbox / 幂等与恢复 | [message-id-outbox-idempotency.md](message-id-outbox-idempotency.md) | Frozen |
| 业务拒绝与错误码治理 | [message-error-governance.md](message-error-governance.md) | Frozen |
| Saga Step / Attempt | [saga-step-attempt.md](saga-step-attempt.md) | Frozen |
| Attempt 快照 / Outbox / Retry Policy | [saga-attempt-outbox-retry.md](saga-attempt-outbox-retry.md) | Frozen |
| ADL 仓位减少预留 | [adl-position-reservation.md](adl-position-reservation.md) | Frozen |
| ADL Symbol FIFO Scheduler | [adl-symbol-scheduler.md](adl-symbol-scheduler.md) | Frozen |
| Market Data / WebSocket / Kline | [market-data.md](market-data.md) | Frozen |
| Open Items | [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md) | Open / Partially Frozen |
| 需求 ID 索引 | [requirements-index.md](requirements-index.md) | Partially Frozen |
| 跨模块不变量 | [invariants.md](invariants.md) | Frozen |
| 版本记录 | [version-history.md](version-history.md) | Frozen |

## 需求冻结状态统计

| 项 | 数量/状态 |
|---|---|
| 显式需求 ID | 133 个（2027-01-02 Risk Recovery Saga 81 个 + 2027-01-02 基线 37 个 + 2027-01-01 历史 15 个，均已 Frozen） |
| Frozen 模块基线 | Matching、Ledger、Risk Engine、Liquidation Execution、Bankruptcy/Insurance/ADL、Risk Recovery Saga、消息协议/错误码治理、Saga Step/Attempt/Retry Policy、ADL Reservation、ADL Symbol Scheduler、Market Data/WS/Kline |
| Partially Frozen | Liquidation Service（2027-01-01 基线）及残留参数/验收项 |
| Open Items | 26 条（5 OPEN + 21 PARTIALLY_FROZEN），见 [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md) |
| 需求 ID 情况 | 2027-01-02 新增需求均有显式 ID；其他章节按标题/模块定位 |

## 最近更新版本

- 版本：**V1 Frozen Requirements - 2027-01-02**
- 更新日期：2027-01-02
- 本版新增：Liquidation Execution 13 项、Bankruptcy/Insurance/ADL/Platform Loss 6 项、Risk Recovery Saga 6 项、ADL 仓位预留 3 项、ADL Symbol FIFO Scheduler 9 项；另同步 Risk Recovery Saga 消息/Saga Step/Attempt/Retry Policy 81 项冻结需求。
- 版本记录：[version-history.md](version-history.md)

## 1. 系统范围与总体架构

### 1.1 V1 产品范围

-   V1 为中心化交易所（CEX）USDT 线性永续合约系统。
-   支持 Hedge Mode（双向持仓）。
-   支持 Cross Margin（全仓）与 Isolated Margin（逐仓）。
-   V1 仅支持 USDT 保证金资产；其他保证金资产暂不纳入 V1。
-   Wallet 与合约账户之间通过独立划转流程处理。
-   合约账户核心资金状态包括 Available、Order Frozen、Position
    Margin、Pending Settlement。
-   V1 不做动态分片扩容与用户迁移；先使用固定三用户分片。
-   不将尚未验证的性能目标写成系统已达到的性能承诺。

### 1.2 总体主链路

``` text
OMS / Order Service
    |
    v
ledger.user-command
    |
    v
Ledger User Shard
  - 权威校验
  - 资金冻结
  - 订单/仓位账务
    |
    v
ledger.matching-command
    |
    v
Matching Kafka Consumer
    |
    v
Symbol JRaft Group
  - 确定性撮合状态机
  - Raft 日志
  - Outbox
    |
    v
matching.execution-event
    |
    v
Ledger Settlement
  - 成交结算
  - 资金/仓位更新
    |
    +--------------------+
    |                    |
    v                    v
Market Data          Risk Engine
    |
    v
TDengine + NATS
    |
    v
WebSocket
```

### 1.3 权威边界

-   **Ledger**：资金、订单账务、仓位和相关账户状态的权威来源。
-   **Matching**：撮合顺序、订单簿状态和撮合执行事实的权威来源；不直接修改用户资金或仓位。
-   **Risk Engine**：风险发现和候选生成；不直接执行资金或仓位变更。
-   **Liquidation Service**：强平流程编排；不替代 Ledger
    的资金/仓位权威性。
-   **Insurance Fund Ledger**：保险基金独立账务状态的权威来源。
-   **MySQL**：历史数据、查询投影和服务编排数据存储；不是交易账务权威事实源。
-   **TDengine**：行情时序数据存储。
-   **NATS**：实时行情分发。
-   **WebSocket**：客户端实时推送通道。

------------------------------------------------------------------------

## 3. Kafka Topic 与消息路由基线

## 3. Kafka Topic 与消息路由基线

  -------------------------------------------------------------------------------------------
  Topic                          Kafka Key               用途
  ------------------------------ ----------------------- ------------------------------------
  `ledger.user-command`          `userId`                用户账户命令，包含强平任务创建命令

  `ledger.user-result`           `userId`                Ledger 用户命令处理结果

  `ledger.matching-command`      `symbol`                发往 Matching 的订单/撮合命令

  `matching.execution-event`     `symbol`                Matching 撮合执行事实

  `matching.depth`               `symbol`                深度数据

  `ledger.user-event`            `userId`                Ledger 用户业务事件

  `ledger.liquidation-event`     `userId`                Ledger 强平业务状态事件

  `market.mark-price`            `symbol`                Mark Price 行情

  `ledger.position-risk-event`   `userId` / User Shard   Ledger 权威风险快照事件
                                 路由

  `market.kline-event`           `symbol`                Kline 更新、收盘和修正事件
  -------------------------------------------------------------------------------------------

约束：

-   Kafka Partition 与 Ledger Group 的映射必须显式配置。
-   同一用户命令按序处理，同一用户在 Ledger 中串行 Apply。
-   同一 Ledger Group 默认按 Raft Apply
    顺序处理；不同用户不因此自动获得并行 Apply 能力。
-   Kafka Offset、Raft Commit Index、Raft Applied Index、Business Apply
    Offset 是不同概念，不能混用。
-   Kafka ACK 只代表 Broker 对消息的确认，不代表下游 Ledger 或 Matching
    已经完成业务 Apply。

------------------------------------------------------------------------

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01，sha256 `76dff5d54915c7e0a54d9a01a79398005e8352c9f004cbb85aa136da13b39d8f`）。
- V1 需求基线：`V1_Frozen_Requirements_Baseline_2027-01-02.md`（2027-01-02，sha256 `547d2a424f9ef8e738048ab21f64bc01cc36e2381765929d2c91d9dd145a233d`）。
- Risk Recovery Saga 需求基线：`Risk_Recovery_Saga_Frozen_Requirements_2027-01-02.md`（2027-01-02，sha256 `d96d6593376916ae1b9f8b54ac59915353dcbc9cf341c0f3ab9d83baaf359b34`）。
- 详细需求见各模块页面；Open Items 见 [09-open-questions/v1-open-items.md](../../09-open-questions/v1-open-items.md)。
