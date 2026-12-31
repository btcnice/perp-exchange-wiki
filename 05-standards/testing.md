---
status: deprecated
owner: TBD
updated: 2026-12-31
---

# 测试规范（P1-9）

> **deprecated（2026-12-31）**：通用六层测试规范；当前 V2 测试/验收以
> [testing-and-acceptance.md](testing-and-acceptance.md) 为准，本页保留历史。
> 来源：开发规范与约束汇总 §8A P1-9（工程规范升级建议，2026-12-31，待评审）。

## 1. 六层测试

1. Unit；
2. Integration；
3. Property；
4. Fault Injection；
5. Load；
6. Security。

## 2. 金融不变量测试

- 用户总权益 = 可用余额 + 冻结余额 + 未实现盈亏（**按实际账户模型定义，不是所有账户通用固定
  等式**）；
- 买方成交数量 = 卖方成交数量；
- 订单累计成交 ≤ 原始数量；
- 撤单释放冻结 ≤ 该订单剩余冻结；
- 重复消费同一 Fill 不得重复记账；
- 资金守恒/Reservation/Position/Ledger/投影/对账。

## 3. 自动化要求

- 核心公式、状态机、边界条件、消息重复/超时/节点宕机/网络分区必须有自动化验证，不能只靠
  人工检查；
- 状态机回放、确定性、事件 ID、幂等、跨模块金融计算一致性；
- 故障注入/极限行情/热点用户/热点 symbol；
- 安全测试/越权/API Key/签名/限流。

## 4. 验收门槛

- 量化覆盖率/通过门槛待定；
- 与 [testing-and-acceptance.md](testing-and-acceptance.md) 和
  `06-runbooks/fault-injection-drills.md` 对齐；
- 与 CI/CD（`ci-cd-security.md`）门禁对齐。

## 5. 待决策

- 测试覆盖/性能验收量化门槛；
- 金融不变量与实际账户模型；
- Property-based 测试范围；
- 安全测试工具/授权范围；
- 测试环境/数据脱敏。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P1-9、§10 第 24 条。
- 现有 Wiki：`05-standards/testing-and-acceptance.md`、`01-domain/trading-state-machines.md`。
