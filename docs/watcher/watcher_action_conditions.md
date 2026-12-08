# 为动作添加条件（Adding conditions to actions）

可以为单个动作附加条件，使动作只有在自身条件也满足时才执行。监控级条件决定是否进入动作阶段，动作级条件进一步决定每个动作是否执行。

动作级条件可以使用与监控条件相同的语法，如 compare、array_compare、script，也可以引用 `ctx.payload`。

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
    "log_error": {
      "condition": {
        "compare": {"ctx.payload.hits.total": {"gt": 10}}
      },
      "logging": {
        "text": "Found {{ctx.payload.hits.total}} errors"
      }
    },
    "notify_admin": {
      "condition": {
        "script": {
          "source": "return ctx.payload.hits.total > 100"
        }
      },
      "email": {
        "to": "admin@example.com",
        "subject": "Critical error count",
        "body": "Found {{ctx.payload.hits.total}} errors"
      }
    }
  }
}
```

如果动作条件为假，该动作不会执行，但其他动作仍可能执行。动作条件的结果会记录在监控历史中。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/action-conditions.html)
