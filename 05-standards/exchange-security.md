---
status: draft
owner: TBD
updated: 2026-12-31
---

# 交易所安全架构（新增建议稿，待评审）

> **当前安全架构标准**；[security.md](security.md) 已 deprecated（历史 web/应用安全基线），
> 应用/API 安全细则见 [rest-api-security.md](rest-api-security.md)。
> 来源：开发规范与约束汇总 §5.3（另一份安全架构建议稿，2026-12-31，尚未评审）。
> 本页拆自安全 upgrade 建议；全部内容 draft，需安全/架构/产品评审。

## 1. 背景判断

AI Agent 时代安全的核心变化不是新攻击手段，而是漏洞发现、攻击链组合、自动化验证、持续尝试
的成本大幅下降。对交易所而言，风险不仅是 Web 被攻破，而是攻击者能否从一个普通 Web 漏洞
逐步进入交易、账户、资金、管理后台和基础设施。

## 2. 两个安全体系（缺一不可）

1. **网络与应用安全**：防止攻击者进入系统、取得权限、横向移动；
2. **交易与资金安全**：即使攻击者进入部分系统，也不能轻易转走用户资产、篡改账本或操纵撮合。

原则：某个服务被攻破 ≠ 整个交易所失守；攻击者突破一层不应突破资金边界。

## 3. 五个安全域

| 安全域 | 代表系统 |
|---|---|
| 互联网暴露层 | Web / App / API Gateway / WAF / CDN |
| 业务服务层 | OMS / 用户服务 / 账户查询 / 行情 / WebSocket |
| 交易核心层 | Ledger / Matching / Liquidation / Settlement |
| 资产安全层 | 提币审批 / 热钱包 / MPC 或 HSM / 冷钱包 |
| 审计与监控层 | SIEM / 安全告警 / 不可篡改审计 / 应急响应 |

## 4. 核心权限边界（最小权限）

- Web 服务可查询账户，不能直接操作钱包私钥；
- OMS 可提交订单意图，不能直接修改 Ledger 余额；
- Matching 可产生成交事实，不能直接修改用户资金；
- Ledger 可决定资金账务变化，不能直接调用钱包签名密钥；
- 提币系统可发起资产转移，但不能单独决定大额资产是否放行；
- OMS 只能提交用户订单命令；Matching Gateway 只能投递撮合命令；Market 读取成交事件/计算
  行情；Withdrawal 走提币审批流程；WebSocket 只订阅授权数据。

## 5. 六道防线

1. **互联网入口**：API Gateway 统一鉴权/限流/请求大小/接口权限；WAF 持续更新；API 越权、
   对象级权限、参数篡改、重复请求检查；持续发现公网资产/测试环境/遗留服务；SAST/DAST/
   依赖/镜像扫描；管理员与员工 MFA，关键操作重新认证。API 越权示例：把请求中的 userId
   改成他人时必须失败，不能只验证登录态。
2. **身份与权限（Zero Trust + 最小权限）**：服务间 mTLS；独立 Service Account；数据库账号
   按表/操作/服务隔离；K8s RBAC 限制，生产容器无 K8s 管理权限；密钥放 Secret Manager/HSM；
   管理员临时授权、定期复核，禁止永久高权限。
3. **交易核心（Ledger 是资金安全边界）**：Ledger 把规则做成状态机内确定性校验——余额不足
   拒绝冻结；重复下单按 commandId 幂等；重复成交按 eventId/fillId 去重；撤单校验订单状态/
   版本；成交数量不得超订单剩余；仓位超风险限额拒绝/限制；账务不平告警+对账；异常资金变更
   完整事件/操作者审计。三条铁律：① 资金变更必须有合法业务来源；② 资金事件可追溯、可去重、
   可重放；③ 数据库投影不能成为资金权威。
4. **提币系统必须独立于交易系统（最高优先级）**：用户申请 → 风险引擎 → 提币策略审批 →
   独立签名服务（HSM/MPC）→ 广播/链上确认。Web/OMS/Ledger 不能直接取得私钥；签名有独立
   授权策略；大额多方审批；新地址/大额/异常设备冷静期/额外验证；热钱包上限、单笔/单日限额；
   地址白名单修改需独立验证并延迟生效。目标：即使一个管理员账号被盗，也不能单独提走资产。
5. **监控与应急**：监控登录异常、API 扫描/枚举、OMS 大量建撤单、Ledger 资金异常/不平/重复、
   Matching 异常成交、Withdrawal 地址/金额/频率异常、K8s 非授权容器/权限变更/Exec、CI/CD
   未授权发布/镜像变化/密钥访问。自动化动作：冻结异常用户提币、禁止新增地址、撤销异常管理员
   会话/令牌、暂停高风险操作、隔离异常 Pod/节点、保留日志/Raft 日志/审计证据。**不要检测到
   异常就关闭整个 Ledger 或全站交易**；按风险等级局部熔断。
6. **AI Agent 时代的安全 Agent（P2 起步）**：初期只做分析/发现型 Agent（资产发现、漏洞分析、
   攻击链分析、日志分析、应急整理）；AI 分析与发现，确定性策略引擎执行规则，高风险动作由人
   审批。

## 6. Security Control Plane（建议架构）

```text
安全策略中心 / IAM / 风险规则 / 安全事件中心（Security Control Plane）
        ├── API Security       入口防护、接口权限、限流
        ├── Identity Security  用户、员工、服务身份
        ├── Transaction Security Ledger 规则、交易行为检测
        ├── Asset Security     提币、签名、钱包权限
        ├── Security Event Bus 安全事件、审计日志、异常行为、告警
        └── SIEM + Security Agent 关联分析、攻击链识别、应急响应
```

- 不能成为新单点故障：交易核心的基础安全规则必须在 Ledger、提币审批、身份验证等执行边界
  本身强制执行；安全控制平面不可用时，高风险操作 fail-closed，不得默认放行；
- 安全平面不参与正常撮合、不直接改资金；可结合 OMS、Kafka、JRaft Matching、Ledger、
  TDengine、NATS 设计。

## 7. 建设顺序（建议）

| 优先级 | 建设事项 | 目标 |
|---|---|---|
| P0 | 钱包私钥隔离、提币多重审批 | 防止资产直接被盗 |
| P0 | Ledger 资金不变量、幂等、审计 | 防止非法资金变化 |
| P0 | 管理员 MFA、服务权限隔离 | 防止权限横向扩散 |
| P1 | 外部攻击面持续扫描 | 尽早发现入口漏洞 |
| P1 | API 越权检测、漏洞扫描 | 防止账户/业务数据被攻破 |
| P1 | SIEM、日志关联、应急预案 | 尽早发现并控制攻击 |
| P2 | AI 漏洞分析 Agent | 提高漏洞发现速度 |
| P2 | AI 攻击链分析 Agent | 发现多漏洞组合后的系统性风险 |

> AI 加速漏洞发现后，按月/季度扫描不够；应把公网资产持续发现、漏洞优先级排序、快速修复
> 纳入日常研发流程。

## 8. 安全验收指标

| 指标 | 验收目标 |
|---|---|
| 资金越权变更 | 任何非授权来源都无法改变 Ledger 资金 |
| 提币密钥暴露 | 普通业务服务无法读取签名密钥 |
| 管理员高危操作 | 强认证、审批和完整审计 |
| 关键漏洞修复时间 | 按严重程度设置明确 SLA |
| 异常提币检测 | 能识别并阻断预定义异常场景 |
| 账务对账 | 能发现 Ledger 与外部资产、链上资产不一致 |
| 安全事件响应 | 有经过演练的隔离、止损、恢复流程 |

## 9. 至少三类演练

1. 应用被攻破：假设 OMS/API Gateway 已被攻击，验证能否横向进入 Ledger；
2. 管理员账号被盗：验证能否修改提币地址/风控策略/发布恶意版本；
3. 钱包签名权限泄露：验证能否撤销授权、暂停签名、隔离热钱包控制损失。

须在授权的测试环境或明确授权的生产测试范围进行。

## 10. 攻击链核心风险

不是直接攻破 Ledger，而是攻破一个权限看似不高的服务，利用内部服务过大的信任关系逐级进入：
`Web API 被攻破 → 获取 OMS 凭证 → 滥用内部服务调用权限 → 伪造订单/资金业务事件 → 影响
Ledger → 尝试触发提币`。每个阶段都要有独立权限校验和业务校验。

## 11. 三个优先专题

1. 账户与服务身份安全（用户/员工/微服务/管理员如何认证授权）；
2. Ledger 资金安全（资金只能通过合法业务事件变化）；
3. 钱包与提币安全（独立签名、多方审批、限额、应急冻结）。
   三个专题打牢后，再设计 AI Security Agent。

## 12. 参考来源（外部资料，待核实）

- 澳大利亚网络安全中心：Careful adoption of agentic AI services
  https://www.cyber.gov.au/publication/careful-adoption-of-agentic-ai-services
- Google Cloud：Vulnerability management with AI
  https://docs.cloud.google.com/docs/security/vuln-management-ai
- CERT-EU：AI is changing the economics of vulnerability discovery
  https://cert.europa.eu/blog/ai-vulnerability-discovery-defenders-must-adapt

## 13. 待评审

- 是否采纳五个安全域、六道防线、Security Control Plane、P0–P2 顺序；
- 安全平面是否独立服务/团队、其故障降级；
- 权限矩阵、mTLS/Service Account/DB/K8s RBAC/Secret Manager/HSM 落地；
- 提币/钱包 MPC/HSM、限额、多方审批、冷静期、白名单延迟、应急冻结；
- 安全 Agent 边界与人工审批；
- 验收指标阈值与演练计划。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §5.3、§10 第 13–17、27 条。
- 相关：[security.md](security.md)、[rest-api-security.md](rest-api-security.md)、
  [../02-architecture/security-control-plane.md](../02-architecture/security-control-plane.md)、
  [../06-runbooks/security-incident.md](../06-runbooks/security-incident.md)。
