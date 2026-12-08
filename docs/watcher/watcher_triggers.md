# Watcher 触发器（Watcher triggers）

触发器决定监控何时执行。每个监控必须有且只有一个触发器。最常用的是基于时间的调度触发器。

## 触发器类型

- [Schedule trigger](./watcher_trigger_schedule)：按固定间隔或 cron 表达式触发；
- [Throttling](./watcher_throttling)：限制动作执行频率，避免重复告警；
- [Schedule types](./watcher_schedule_types)：可用的调度类型。

触发后，Watcher 会把触发时间写入执行上下文的 `ctx.trigger.scheduled_time`，实际执行时间写入 `ctx.execution_time`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trigger.html)
