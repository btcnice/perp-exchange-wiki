---
status: approved
owner: lead
updated: 2027-01-01
requirement_status: Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Ledger
---

# V1 需求基线 · Ledger

> 需求状态：**Frozen**。V1 需求基线；Ledger 是资金/订单账务/仓位权威。

### 2.2 Ledger

-   V1 固定 3 个 User Shards。
-   每个 User Shard 对应独立 Ledger JRaft Group。
-   用户路由：`hash(userId) % 3`。
-   Java 实现使用 `Math.floorMod(hash, 3)`，避免负数取模得到负分片。
-   userId 规范化编码和哈希算法必须在所有服务保持一致。
-   V1 不做动态扩容、在线迁移或重平衡。
-   Insurance Fund 使用独立的第 4 个 Ledger Group。
-   因此 V1 Ledger 总计 4 个 Group：3 个 User Groups + 1 个 Insurance
    Fund Group。

## 5. Ledger 账务、资金与仓位

### 5.1 账务权威与记账

-   所有资金变化必须通过 Journal / Posting 记账。
-   Available、Order Frozen、Position Margin、Pending Settlement
    等余额是账务派生或物化状态。
-   禁止绕过账务流水直接修改余额。
-   Journal、Posting、Balance、幂等记录和 Outbox 在同一次 Ledger
    StateMachine Apply 中保持原子一致。
-   MySQL 是查询投影；MySQL 投影事务应包含 Journal / Posting / Balance /
    Checkpoint，并按 eventId 幂等。
-   MySQL 不能作为 Ledger 事实源进行 Raft 恢复。

### 5.2 金额精度与资金守恒

-   金额、价格、数量不得使用 `float` / `double`。
-   使用整数最小单位或明确的定点数表示。
-   中间计算使用足够高精度；最终 Posting 时按明确规则量化。
-   必须有舍入规则、溢出保护和金额边界校验。
-   多币种分别平衡；V1 当前只启用 USDT。
-   用户余额不得因普通业务操作产生非授权负数。
-   风险负债、穿仓等特殊负值必须进入显式风险负债账户，不允许隐式破坏资金守恒。

### 5.3 资金冻结与订单生命周期

-   下单时冻结初始保证金与手续费预留。
-   部分成交时按成交分配，将相应冻结金额转为仓位保证金并结算手续费。
-   撤单释放未使用冻结资金。
-   多次部分成交的分配累计必须与最终总额一致，尾差必须有明确处理方式。
-   手续费按实际成交逐笔计算。
-   正手续费向上取整；负手续费 rebate
    按绝对值向下取整，并受最终精确金额约束。

### 5.4 仓位与保证金

-   V1 支持 Hedge Mode，LONG 与 SHORT 独立管理。
-   支持 Cross 与 Isolated。
-   Cross 仓位共享 Cross Account 权益。
-   Isolated 仓位保证金隔离。
-   Wallet 与合约账户之间的转入/转出由独立流程处理。
-   反向订单先平已有方向仓位，再按剩余数量开反方向仓位。
-   入场价使用加权平均规则。
-   UPnL 使用 Mark Price；平仓产生 RPnL。
-   Cross Equity = Cross Wallet + 全部 Cross 仓位 UPnL。
-   Cross 维持保证金与费用预留求和，不做 MM 抵扣。
-   Cross 触发条件：Equity \<= Sum(MM + FeeReserve)。
-   Isolated Equity = Isolated Wallet + 对应仓位 UPnL。
-   Isolated 触发条件：Equity \<= MM + FeeReserve。
-   维持保证金按风险档位计算：
    -   Notional = Mark Price × abs(position quantity)
    -   MM = Notional × MMR − Maintenance Amount Deduction
-   风险档位之间必须连续，不能在档位边界产生不合理跳变。
-   最大杠杆、费率、最小数量、tick
    size、最小名义价值、订单数量限制等属于产品配置；已讨论过的示例参数不能未经确认就视为全市场统一最终配置。

### 5.5 Ledger Snapshot 与恢复

-   Ledger Snapshot 包含：
    -   Balance；
    -   账户配置；
    -   幂等记录；
    -   Business Apply watermark；
    -   Outbox；
    -   Published Cursor；
    -   Snapshot index / term。
-   Snapshot 不包含全量 Journal / Posting 历史。
-   恢复路径为 Snapshot + committed Raft logs。
-   MySQL 投影不能作为权威状态恢复源。
-   Ledger Group 恢复完成前不得对外提供交易服务。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
