---
status: draft
owner: TBD
updated: 2026-12-27
---

# 事件 Schema（草案）

```json
{
  "eventId": "uuid",
  "seq": 101,
  "schemaVersion": 1,
  "type": "OrderAccepted",
  "symbol": "BTC-USDT-PERP",
  "timestamp": 1766800000000,
  "payload": {
    "orderId": "O1001",
    "userId": "U1001"
  }
}
```

待定：
- 事件类型全集与 payload 字段
- seq 的作用域（global / per symbol / per account）
- 幂等键与 offset 的关系
- 错误事件与拒绝原因码
