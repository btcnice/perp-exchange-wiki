---
status: draft
owner: TBD
updated: 2026-12-31
---

# API 安全与接口契约规范（P1-7）

> 来源：开发规范与约束汇总 §4.5、§8A P1-7（工程规范升级建议，2026-12-31，待评审）。
> REST 设计见 `04-contracts/rest-api.md`；业务安全见 `05-standards/security.md`。

## 1. 认证与授权

- 明确 Token 类型、签发方、受众、过期、撤销；
- 服务端校验用户对资源的访问权限（对象级授权），不能只信任前端传入的 userId/orderId/
  withdrawId；
- API Key：权限范围、IP 白名单、有效期、撤销；
- 管理员/内部接口必须有认证、授权、审计。

## 2. 签名与防重放

- 明确签名算法、时间戳、Nonce、防重放；
- 请求签名/防重放机制；开放 API 不能只靠登录 Token；
- 密钥/证书轮换与撤销。

## 3. 幂等、限流、输入

- 下单、撤单、转账等写操作定义幂等键（如 `Idempotency-Key`）；
- 用户、IP、API Key、接口维度限流；
- 参数校验/对象级权限/资源归属；
- `If-Match` 并发控制；
- CORS 可信 Origin 白名单，禁止任意来源。

## 4. 敏感信息与错误

- 不通过 URL、错误信息或日志泄露密码、Token、私钥、签名 secret；
- 错误响应不暴露 SQL、堆栈、内部服务信息；
- 审计日志脱敏；
- 文件下载/流式/WebSocket 的响应 Envelope 单独定义。

## 5. 验收

- 越权测试（改他人 userId/orderId/withdrawId）；
- API Key 权限/IP/有效期/撤销测试；
- 签名/时间戳/Nonce/重放测试；
- 幂等/限流/CORS 测试；
- 敏感信息泄露扫描；
- 错误响应检查。

## 6. 待决策

- Token 类型/签发/撤销；
- 签名算法、时间戳/Nonce 窗口；
- API Key 权限模型；
- 限流策略/阈值；
- 幂等键接口；
- CORS/Origin 白名单；
- 开放 API SDK/契约。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §4.5、§8A P1-7、§10 第 4/14 条。
- 相关：`04-contracts/rest-api.md`、`05-standards/security.md`、`05-standards/exchange-security.md`。
