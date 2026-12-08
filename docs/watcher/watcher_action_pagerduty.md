# PagerDuty 动作（PagerDuty action）

pagerduty 动作通过 PagerDuty 触发告警事件，可呼叫值班人员。

前置条件：在 PagerDuty 中创建服务并获取 integration key，把它配置到 Elasticsearch 的 `xpack.notification.pagerduty` 设置中。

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
    "compare": {"ctx.payload.hits.total": {"gt": 5}}
  },
  "actions": {
    "notify_pagerduty": {
      "pagerduty": {
        "account": "monitoring",
        "event_action": "trigger",
        "summary": "Found {{ctx.payload.hits.total}} errors",
        "source": "elasticsearch-watcher",
        "severity": "critical",
        "custom_details": {
          "index": "log-events"
        }
      }
    }
  }
}
```

常用参数：

- `account`：PagerDuty 账号配置名称；
- `event_action`：`trigger`、`resolve` 或 `acknowledge`；
- `summary`：事件摘要；
- `source`：事件来源；
- `severity`：`critical`、`error`、`warning`、`info`；
- `dedup_key`：去重键，便于后续 resolve 同一事件；
- `custom_details`：附加细节。

integration key 属于敏感信息，应妥善保存并可结合 Watcher 敏感数据加密。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-pagerduty.html)
