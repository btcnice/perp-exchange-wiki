---
status: draft
owner: TBD
updated: 2026-12-31
---

# Security Control Plane（安全控制平面建议）

> 来源：开发规范与约束汇总 §5.3（安全架构建议，2026-12-31，待评审）。本页为建议架构，
> 不是已批准组件。相关：[../05-standards/exchange-security.md](../05-standards/exchange-security.md)、
> [../06-runbooks/security-incident.md](../06-runbooks/security-incident.md)。

## 1. 目标

统一安全策略、身份、风险规则、安全事件与审计，支持从互联网入口到资产层的纵深防御；
不参与正常撮合，不直接改资金。

## 2. 组成（建议）

```text
安全策略中心 / IAM / 风险规则 / 安全事件中心（Security Control Plane）
        ├── API Security       入口防护、接口权限、限流
        ├── Identity Security  用户、员工、服务身份
        ├── Transaction Security Ledger 规则、交易行为检测
        ├── Asset Security     提币、签名、钱包权限
        ├── Security Event Bus 安全事件、审计日志、异常行为、告警
        └── SIEM + Security Agent 关联分析、攻击链识别、应急响应
```

## 3. fail-closed 与单点故障

- 不能成为新单点故障；
- 交易核心的基础安全规则必须在 Ledger、提币审批、身份验证等执行边界本身强制执行；
- 安全控制平面不可用时，高风险操作 fail-closed，不得默认放行；
- 安全平面不参与正常撮合、不直接改资金；
- 可结合 OMS、Kafka、JRaft Matching、Ledger、TDengine、NATS 设计。

## 4. 权限边界

- Web 可查询账户，不能操作钱包私钥；
- OMS 只能提交订单意图；
- Matching 只产生成交事实；
- Ledger 决定账务变化，不能调用钱包签名密钥；
- 提币系统不能单独放行大额资产；
- 其他服务按最小权限/Service Account/mTLS/DB/K8s RBAC/Secret Manager/HSM 落地。

## 5. 待评审

- 安全平面是否独立服务/团队、部署形态、单点故障降级；
- 权限矩阵、mTLS/Service Account/RBAC/Secret Manager/HSM；
- 安全事件总线/SIEM/AI Agent 边界；
- 与 Ledger/提币/鉴权的调用关系与 fail-closed 实现；
- 安全平面自身的可用性/安全防护。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §5.3、§10 第 13/14/16/27 条。
