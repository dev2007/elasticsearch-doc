# Logging 动作（Logging action）

logging 动作把消息写入 Elasticsearch 日志，适合调试监控或记录简单告警。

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
      "logging": {
        "text": "Found {{ctx.payload.hits.total}} errors"
      }
    }
  }
}
```

`text` 支持 mustache 模板，可引用执行上下文中的任何字段。日志消息以 WARN 级别写入 Elasticsearch 应用日志。

logging 动作常与 `foreach` 配合，对 payload 数组的每个元素记录一条消息。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-logging.html)
