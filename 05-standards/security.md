---
status: deprecated
owner: TBD
updated: 2026-12-31
---

# 应用安全规范（历史基线 + 修订建议）

> **deprecated（2026-12-31）**：历史 web/应用安全基线；当前安全标准见
> [exchange-security.md](exchange-security.md) 与 [rest-api-security.md](rest-api-security.md)，
> 本页保留历史。原文为 2018 年安全规范；部分要求偏弱或过时。
> 来源：开发规范与约束汇总 §5.1、§5.2、§10 第 7/8 条。**本页不复制任何凭据、明文密码
> 或内部 secret**。

## 1. 历史要求

### 1.1 密码

- 强制密码 6–8 位并包含大小写、数字、特殊字符，检测密码强度；
- 高安全环境登录密码可使用 RSA 公/私钥非对称加密；
- 使用 SHA-512 + salt 做 2 次以上 Hash；salt 单独存放；密码可由密钥中心统一生成/存储；
- 后台/低频高安全系统可用 Bcrypt；
- 高安全/敏感操作可二次验证（Google 验证码/短信/邮件）。

### 1.2 Web 安全

- XSS：前端/后端输出编码、输入过滤等；
- CSRF：Spring Security CSRF 等；
- Cookie：HttpOnly；按场景设置 Secure、Expires、Path、Domain；HTTPS 传输；
- HTTPS：全站使用；
- 安全 Header：参考 Spring Security headers/安全响应头；
- 服务端参数校验：Bean Validation / Spring Validation。

## 2. 必须修订/注意

- 6–8 位密码规则偏弱且已过时；建议按 OWASP/现代实践使用更长密码、Argon2id/bcrypt 等，
  由 ADR 定；
- 历史配置中的 `csrf.referer-pattern: all`、`/admin/**`、`/inner/**` 豁免、内部签名
  key/secret、明文开发密码等**不得照搬到生产**；密钥统一放 KMS/Secret Manager；
- 管理后台/内部接口必须有认证、授权、审计；不能以「内部」为由跳过；
- 鉴权不能只信任客户端传入的 userId/orderId/withdrawId；必须做对象级资源归属校验
  （见 [rest-api-security.md](rest-api-security.md)）；
- 错误响应不得暴露 SQL、堆栈、内部服务或签名信息；
- 日志不得打印密码、Token、私钥、签名 secret；
- 原始规范含示例凭据和内部地址，已脱敏，不进入 Wiki。

## 3. 待决策

- 密码长度/复杂度、哈希算法（Argon2id/bcrypt）、MFA 策略；
- 账号锁定、异常登录、会话/Token 撤销；
- CSRF/CORS/安全 Header 的生产配置；
- 密钥管理（KMS/HSM/Secret Manager）；
- 管理后台和内部服务认证/授权/审计；
- 安全基线评审与验收。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §5.1、§5.2、§10 第 7/8 条。
- 相关：[rest-api-security.md](rest-api-security.md)、[exchange-security.md](exchange-security.md)。
