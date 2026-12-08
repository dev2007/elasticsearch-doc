# Slack 动作（Slack action）

slack 动作通过 Slack incoming webhook 发送消息到指定频道。

前置条件：在 Slack 中为工作区创建 incoming webhook，并把 webhook URL 配置到 Elasticsearch 的 `xpack.notification.slack` 设置中。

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
    "notify_slack": {
      "slack": {
        "account": "monitoring",
        "message": {
          "text": "Found {{ctx.payload.hits.total}} errors in log-events",
          "username": "elasticsearch-watcher"
        }
      }
    }
  }
}
```

常用参数：

- `account`：Slack 账号配置名称；
- `message.text`：消息文本，支持模板；
- `message.username`、`message.icon_emoji`、`message.icon_url`：消息外观；
- `message.attachments`：Slack 附件；
- `proxy`：代理配置。

Slack webhook URL 属于敏感信息，应妥善保存在 Elasticsearch 配置中，并可结合 Watcher 敏感数据加密。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-slack.html)
