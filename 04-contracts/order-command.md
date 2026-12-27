---
status: draft
owner: TBD
updated: 2026-12-27
---

# 订单命令与请求模型（Order Command）

> 本页整理架构基线 V1.1 §4.1 的订单请求模型、Hedge Mode 语义和撤单命令流。
> 订单领域规则见 [`../01-domain/orders-and-matching.md`](../01-domain/orders-and-matching.md)。

## 1. 订单请求字段（源文档）

架构基线 §4.1 的建议字段：

| 字段 | 类型/取值 | 说明 |
|---|---|---|
| `userId` | Long | 用户 |
| `symbol` | String | 币对 |
| `side` | BUY / SELL | 买卖方向 |
| `orderType` | LIMIT / MARKET | 订单类型 |
| `positionSide` | LONG / SHORT | 要操作的仓位方向 |
| `positionAction` | OPEN / CLOSE | 开仓或平仓 |
| `marginMode` | CROSS / ISOLATED | 保证金模式 |
| `price` | BigDecimal | 价格 |
| `quantity` | BigDecimal | 数量 |
| `leverage` | Integer | 杠杆 |
| `timeInForce` | GTC / IOC / FOK / POST_ONLY | 有效期/撮合策略 |
| `clientOrderId` | String | 客户端幂等键 |

源文档强调：`side`、`positionSide`、`positionAction` 三者不能混成一个字段。

## 2. Hedge Mode 四种业务动作

| 业务动作 | side | positionSide | positionAction |
|---|---|---|---|
| 开多 | BUY | LONG | OPEN |
| 平多 | SELL | LONG | CLOSE |
| 开空 | SELL | SHORT | OPEN |
| 平空 | BUY | SHORT | CLOSE |

## 3. 命令类型

- 架构基线 §1.1 确认支持 LIMIT、MARKET 订单类型及 GTC/IOC/FOK/PostOnly；
- 架构基线 §4.4 定义撤单必须经过撮合；
- **2026-12-27 用户决议 Q8**：下单与撤单合并到同一个命令流（Topic 暂名
  `contract-order-command`），同一 symbol 分区，用 `commandType` 区分（见
  [ADR-0008](../03-decisions/ADR-0008-command-stream-and-order-partitions.md)）；
- 架构基线 §5.2 的下单/撤单双 Topic 方案不再采用。

> `commandType` 的最终枚举、是否支持 `CANCEL_ALL`/`AMEND`/批量下单，仍待接口评议；
> 命令流 Consumer/Leader 绑定见 Q10。`NEW / CANCEL / CANCEL_ALL / AMEND` 是评审建议的命令
> 类型集合，不是最终契约。

## 4. 撤单语义

架构基线 §4.4：

```text
Cancel Request
   -> OMS/Cancel API
   -> Kafka cancel command
   -> 对应 JRaft Group
   -> 状态机 Apply 撤单
   -> Cancel Confirm Event
   -> OMS/资金流程释放未成交部分 Reservation
```

- 不能在客户端刚提交撤单请求时就释放资金；
- 撤单与成交可能竞争，订单可能在撤单生效前已经成交；
- 撤单请求成功响应不等于释放资金；必须收到撮合侧撤单确认，再按未成交剩余量释放 Reservation。

## 5. 请求幂等与校验

- 幂等键：`userId + clientOrderId`（架构基线 §14.1）；
- 校验顺序见 [`../01-domain/order-validation.md`](../01-domain/order-validation.md)；
- 用户全币对活动挂单 200 笔；
- 配置版本随订单保存；
- OMS 事务成功后 Outbox 发布，Kafka ACK 不代表撮合成功。

## 6. 接口路径与响应

源文档没有给出下单/撤单的 REST/WS 路径、请求/响应 envelope、错误码和限流规则。
这些属于待定义项；评审 §三 也把账户 API 列为产品缺口。

## 7. 待决策

- 命令类型全集（CANCEL_ALL、AMEND、批量下单等）；
- 命令流 Consumer/Leader 绑定（Q10）；
- `clientOrderId` 长度/格式/作用域；
- 请求/响应协议与错误码；
- 撤单优先级、撤单确认事件字段；
- reduce-only、STP、条件单字段；
- 订单状态与接受/拒绝结果的事件定义。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.1、§2.3、§4.1、§4.4、§14.1。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P1、§三。
- 用户决议：2026-12-27（Q8，ADR-0008：下单/撤单合并同一命令流）。
