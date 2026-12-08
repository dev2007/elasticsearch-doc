# Schedule trigger（调度触发器）

调度触发器按时间间隔或 cron 表达式触发监控。

## 固定间隔

```json
"trigger": {
  "schedule": {
    "interval": "10s"
  }
}
```

每隔 10 秒触发一次。可以使用 ms、s、m、h、d 等单位。

## Cron 表达式

```json
"trigger": {
  "schedule": {
    "cron": "0 0 12 * * ?"
  }
}
```

每天中午 12 点触发。Watcher 使用 Quartz 风格的 cron 表达式，支持秒、分、时、日、月、星期和年字段。

## 调度类型

Watcher 支持以下调度类型：

- `interval`：固定时间间隔；
- `cron`：cron 表达式；
- `daily`、`weekly`、`monthly`、`yearly`：按日历周期；
- `once`：只触发一次。

执行上下文中 `ctx.trigger.scheduled_time` 是计划触发时间，`ctx.execution_time` 是实际执行时间。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trigger-schedule.html)
