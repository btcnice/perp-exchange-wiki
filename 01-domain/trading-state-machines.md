---
status: draft
owner: TBD
updated: 2026-12-31
---

# 交易状态机规范

> 来源：开发规范与约束汇总 §8A P0-4（工程规范升级建议，2026-12-31，待评审）。
> 领域实现细节仍以 `orders-and-matching.md`、`margin-and-liquidation.md`、
> `accounts-and-settlement.md` 为准；本页只定义跨领域的状态机规范。

## 1. 目标

统一定义订单、成交、仓位、资金、强平、提币、资金划转等核心对象的状态与转换；每个状态
定义允许操作、可撤单条件、部分成交/重复成交处理、版本递增、非法转换拒绝、失败记录。

## 2. 生命周期必须分开

- 订单生命周期；
- 成交生命周期；
- 仓位生命周期；
- 资金/账务生命周期；
- 提币/划转生命周期；
- 强平/ADL Case 生命周期。

订单 `FILLED` ≠ 资金结算完成、历史投影完成、WebSocket 推送完成；每个生命周期独立记录状态、
版本、事件。

## 3. 订单状态示例（以领域文档为准）

```text
NEW -> ACCEPTED -> PARTIALLY_FILLED -> FILLED
                         |
                         +-> CANCELED / EXPIRED
NEW/ACCEPTED -> REJECTED
```

> 这是示意；最终状态机以 `orders-and-matching.md` 与接口契约评审为准。V2 中 Ledger Order
> State 与 Matching Order State 分开维护（V2 §8.4）。

## 4. 每个状态必须定义

- 允许操作（下单/撤单/改单/平仓/强平/ADL 等）；
- 可撤单条件/部分成交后撤单/撤单竞争；
- 重复成交/重复事件处理；
- 版本递增与过期事件识别；
- 非法转换拒绝与错误结果；
- 失败记录/重试/人工处理；
- 幂等键/事件 ID；
- 与账务/Ledger 的对应关系。

## 5. 不变量

- 非法状态转换必须拒绝；
- 同一成交不得重复结算；
- 订单累计成交量不得超过原始数量；
- 部分成交后撤单，已成交部分仍需结算，剩余部分释放；
- 订单/成交/仓位/资金生命周期不得混为一个状态；
- 状态转换可回放、可审计。

## 6. 待决策

- 各对象最终状态集合/转换条件；
- 订单 `EXPIRED`、`CANCEL_PENDING` 等状态；
- 资金/提币/强平/ADL 状态机；
- 版本字段、事件类型、错误码；
- 与 Ledger/MySQL Projection/WebSocket 的一致性边界。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P0-4、§10 第 21 条。
- 现有 Wiki：`01-domain/orders-and-matching.md`、`margin-and-liquidation.md`、
  `accounts-and-settlement.md`、`02-architecture/kafka-topics.md`。
