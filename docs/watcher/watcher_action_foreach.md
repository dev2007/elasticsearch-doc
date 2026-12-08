# 对数组每个元素执行动作（Running an action for each element in an array）

可以在动作中使用 `foreach` 字段，为数组中的每个元素触发一次配置好的动作。

为防止监控长时间运行，可以用 `max_iterations` 限制每次监控执行的最大迭代次数；达到上限时会优雅停止。未设置时默认 100。

```http
PUT _watcher/watch/log_event_watch
{
  "trigger": {"schedule": {"interval": "5m"}},
  "input": {
    "search": {
      "request": {
        "indices": "log-events",
        "body": {
          "query": {"match": {"status": "error"}}
        }
      }
    }
  },
  "condition": {
    "compare": {"ctx.payload.hits.total": {"gt": 0}}
  },
  "actions": {
    "log_hits": {
      "foreach": "ctx.payload.hits.hits",
      "max_iterations": 500,
      "logging": {
        "text": "Found id {{ctx.payload._id}} with field {{ctx.payload._source.my_field}}"
      }
    }
  }
}
```

上例中，日志语句会对每个返回的搜索命中执行一次。在 foreach 内部，当前元素会作为 `ctx.payload` 暴露给动作模板。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/action-foreach.html)
