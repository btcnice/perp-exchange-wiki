---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0015
---

# ADR-0015: Q10/Q32 Matching Gateway 与 `ledger.matching-command`

## Context

V1/V2 曾把 Matching Consumer 与 JRaft Leader 的关系（Q10）留为 open；V2 又出现
`ledger.order-ready` / `ledger.cancel-ready` 两个 Topic（Q32），同一 symbol 的 OrderReady/
CancelReady 跨 Topic 顺序没有保证。

2026-12-31 架构决策记录明确：

- Q10：采用 **Matching Gateway** 方案；Kafka Consumer 不直接承担 JRaft Leader 角色；
- Q32：合并 Ledger 发往 Matching 的命令为 `ledger.matching-command`，Key=`symbol`；
- 状态：Q10 方向已确定，ACK/fencing 待冻结；Q32 方向已确定，多 Ledger Group 汇聚顺序
  待冻结。

## Options

- **方案 A（采用）**：Matching Gateway 消费 `ledger.matching-command`，按 symbol 路由到
  JRaft Group，管理提交、确认、Offset；统一命令 Topic。
- **方案 B（不采用）**：Leader-only Consumer 与 Raft 生命周期强绑定；或 OrderReady/CancelReady
  分 Topic。
- **方案 C（不采用）**：依赖默认 Kafka 跨 Topic 全局顺序。

## Decision

1. 采用 Matching Gateway：Kafka Consumer 负责消费/分区分配/拉取；Gateway 按 symbol 路由到
   目标 JRaft Group并管理提交、确认、Offset；JRaft Leader 负责 Raft 提交和状态机 Apply；
2. Ledger → Matching 统一为 `ledger.matching-command`，Key=`symbol`，`commandType` 至少包括
   `PLACE_ORDER`、`CANCEL_ORDER`、`LIQUIDATION_ORDER`、`REDUCE_ONLY_ORDER`；
3. 命令至少包含 `commandId`、`commandType`、`userId`、`symbol`、`orderId`、`ledgerGroupId`、
   `ledgerIndex`、`userSequence`、`orderVersion`/`expectedOrderVersion`、`routeVersion`；
4. Gateway 校验 routeVersion/symbol 映射，路由到目标 Group；Group Leader 提交；满足约定 ACK
   条件后 Gateway 才提交 Kafka Offset；
5. Rebalance/切换时使用 Consumer generation/assignment epoch、处理租约或等价 fencing token；
   旧 Consumer 失去分区后不得继续推进 Offset；命令带唯一 `commandId`，状态机幂等拒绝/返回
   既有结果；
6. 同一 symbol 的命令输入顺序 = Kafka Partition 实际追加顺序，不以 Ledger 的 `userSequence`
   推导跨用户全局顺序；如果业务要求跨用户严格全局序号，必须额外引入 symbol sequencer/路由
   协调层；
7. Ledger Outbox Publisher：同一 Ledger Group 内同一 symbol 按 `ledgerIndex`/`userSequence`
   顺序扫描，同一目标 Partition 使用有序发送队列，命令携带 orderVersion，Matching 校验版本
   并按 commandId 幂等。

**未冻结**：ACK 精确语义（请求被 Gateway 接收 / Leader 接收 / Raft committed / Apply /
结果进入 outbox 哪一个阶段）、Offset 提交时机、租约/fencing 协议、多 Ledger Group 向同一
symbol 汇聚的发布顺序/重试/幂等规则（Q10/Q32 剩余项）。

## Consequences

- V2 的 `ledger.order-ready`/`ledger.cancel-ready` 拆 Topic 方案被取代；
- 需要统一 Gateway/Producer/Consumer 的 routeVersion、命令 Schema、ACK 协议、fencing；
- Matching 需要处理重复 commandId、orderVersion 校验、跨 Ledger Group 汇聚顺序；
- Gateway 崩溃/提交前后/Apply 前后/Offset 前/重复投递需要故障注入测试；
- 需要更新 Kafka Topic、事件 Schema、matching-cluster、runbook 与测试清单。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §1、§4、§8、§9、§11.2、§12、§14。
- 用户更新：2026-12-31。
- 相关：ADR-0014、ADR-0016；V2 架构重构稿 §8、§19。
