---
status: draft
owner: TBD
updated: 2026-12-31
---

# BUG 术语与流程

> 来源：开发规范与约束汇总 §8。原文含股票/游戏语境，迁移时改为交易/后端系统语境；
> 交易事故分级/SLA/复盘为升级建议，待评审。所有内容 draft。

## 1. 优先级（Priority）

| 值 | 说明 |
|---|---|
| Highest | 最先解决，对应严重性最高 |
| High | 尽快解决，对应紧要/严重 bug |
| Normal | 一般缺陷 |
| Low | 次要/不重要 |
| Lowest | 建议性 |

## 2. 严重性（Importance / Severity）

| 值 | 说明 |
|---|---|
| blocker | 有妨碍，需立即修复；阻碍开发/测试 |
| critical | 紧要，需立即修复；重大异常中断、崩溃、死机、丢数据、OOM 等 |
| major | 严重，需立即修复；核心需求未实现、影响模块测试、响应过长、假死等 |
| normal | 一般功能缺陷，不影响其他模块测试 |
| minor | UI 错误引导/乱码、可用性差等轻微缺陷 |
| trivial | 系统影响小，如 UI 不规范 |
| enhancement | 易用性建议/意见 |

## 3. 状态（Report Status）

`New` → `Assigned` → `Reopened` → `Resolved` → `Verified` → `Closed`。

## 4. 处理意见（Resolution）

`Fixed`、`invalid`、`Won't fix`、`Duplicate`（填原 bug id）、`Works for me`、`Delay`。

## 5. 解决优先级（Resolved Priority）

`Resolve Immediately`、`Normal Queue`、`Not Urgent`。

## 6. 升级建议（待评审）

- 增加交易事故分级：资金损失、账务不平、撮合异常、行情失真、提币异常等；
- 定义修复 SLA、发布阻断条件、复盘模板；
- 与安全事件/故障演练流程衔接；
- 原文「游戏/玩家」等语境改为交易/后端语境。

## 7. 待决策

- 交易事故分级与 SLA；
- 资金/账务/撮合/行情/提币事故的通知、升级、复盘要求；
- 与 [../06-runbooks/security-incident.md](../06-runbooks/security-incident.md)、
  [../06-runbooks/incident drills](../06-runbooks/fault-injection-drills.md) 的关系。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8、§10 第 12、25 条。
