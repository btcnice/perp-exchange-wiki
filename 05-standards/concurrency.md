---
status: draft
owner: TBD
updated: 2026-12-31
---

# 并发与线程安全规范（P1-6）

> 来源：开发规范与约束汇总 §8A P1-6（工程规范升级建议，2026-12-31，待评审）。

## 1. 核心路径

- 核心撮合/账务路径禁止不受控创建线程；
- 线程池参数明确；禁止无界队列承载核心交易事件；
- 关键事件路径禁止不可控阻塞 IO；
- 共享可变状态需明确并发保护；
- 不允许依靠 Redis 分布式锁代替 Ledger 内部业务串行机制；
- 定义超时、背压、过载保护；
- 异步回调处理异常/取消；
- JVM 停机时任务收敛与资源释放。

## 2. 组件并发原则

- Matching：同一 Symbol 按确定性顺序执行；
- Ledger：同一用户的资金/订单/仓位变更串行；
- Market：按 Symbol 分区；
- WebSocket：连接级隔离、慢消费者背压；
- Projector：可并行但目标数据幂等/有序；
- Kafka Consumer：Rebalance/Fencing/幂等。

## 3. 验收

- 无界队列/线程泄漏检查；
- 核心路径阻塞 IO 检查；
- 背压/过载/超时测试；
- 并发压力/热点用户/热点 symbol；
- 线程池/队列监控；
- 与 `06-runbooks/fault-injection-drills.md` 对齐。

## 4. 待决策

- 线程池/队列模型与参数；
- 背压/过载策略；
- 热点用户/热点 symbol 隔离；
- 与 Kafka/Raft/Projector 并发模型的边界。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P1-6、§10 第 23 条。
- 相关：V2 §6.4、§25、`05-standards/testing-and-acceptance.md`。
