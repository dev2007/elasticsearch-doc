# Throttling（节流）

节流限制监控在指定时间窗口内执行动作的次数，避免同一条件持续为真时反复发送告警。

可以为每个动作单独配置节流：

```json
"actions": {
  "send_email": {
    "throttle_period": "5m",
    "email": {
      "to": "admin@example.com",
      "subject": "Error threshold exceeded",
      "body": "Found {{ctx.payload.hits.total}} errors"
    }
  }
}
```

上例中，即使监控每 10 秒执行一次且条件持续为真，邮件动作每 5 分钟最多执行一次。

也可以在监控级别设置默认节流周期：

```json
"throttle_period_in_millis": 300000
```

节流状态保存在监控历史中。如果某次动作因节流被跳过，执行历史仍会记录监控执行，但动作结果会显示被跳过。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/_throttling.html)
