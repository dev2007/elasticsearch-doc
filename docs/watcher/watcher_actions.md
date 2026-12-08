# Watcher 动作（Watcher actions）

当监控条件满足且未被节流时，就会执行动作。一个监控可以执行多个动作，动作逐个执行且相互独立。某个动作执行中的失败会记录在动作结果和监控历史中。

如果监控没有定义动作，则不会执行任何动作，但仍会向监控历史写入 watch_record。

动作可以访问执行上下文中的 payload，例如用 payload 作为邮件正文模板的数据模型。

Watcher 支持以下动作：

- email（邮件）
- webhook
- index（索引）
- logging（日志）
- slack
- pagerduty
- jira

## 确认与节流

条件满足后，Watcher 会逐个判断动作是否需要节流。节流的主要目的是防止同一监控的同一动作被过于频繁地执行。

例如某监控每 5 分钟检查一次最近一小时的错误日志，同一批错误可能在多个检查点重复触发通知。可以配置基于时间的节流周期限制动作执行频率：

```http
PUT _watcher/watch/error_logs_alert
{
  "metadata": {"color": "red"},
  "trigger": {"schedule": {"interval": "5m"}},
  "input": {
    "search": {
      "request": {
        "indices": "log-events",
        "body": {
          "size": 0,
          "query": {"match": {"status": "error"}}
        }
      }
    }
  },
  "condition": {
    "compare": {"ctx.payload.hits.total": {"gt": 5}}
  },
  "actions": {
    "email_administrator": {
      "throttle_period": "15m",
      "email": {
        "to": "sys.admino@host.domain",
        "subject": "Encountered {{ctx.payload.hits.total}} errors",
        "body": "Too many errors in the system, see attached data",
        "attachments": {
          "attached_data": {
            "data": {"format": "json"}
          }
        },
        "priority": "high"
      }
    }
  }
}
```

也可以在监控级别定义默认节流周期：

```http
PUT _watcher/watch/log_event_watch
{
  "trigger": {"schedule": {"interval": "5m"}},
  "input": {
    "search": {
      "request": {
        "indices": "log-events",
        "body": {
          "size": 0,
          "query": {"match": {"status": "error"}}
        }
      }
    }
  },
  "condition": {
    "compare": {"ctx.payload.hits.total": {"gt": 5}}
  },
  "throttle_period": "15m",
  "actions": {
    "email_administrator": {
      "email": {
        "to": "sys.admino@host.domain",
        "subject": "Encountered {{ctx.payload.hits.total}} errors",
        "body": "Too many errors in the system"
      }
    },
    "notify_pager": {
      "webhook": {
        "method": "POST",
        "host": "pager.service.domain",
        "port": 1234,
        "path": "/{{watch_id}}",
        "body": "Encountered {{ctx.payload.hits.total}} errors"
      }
    }
  }
}
```

如果动作和监控级别都没有定义节流周期，则使用全局默认值，初始为 5 秒。可通过 `xpack.watcher.execution.default_throttle_period` 修改：

```yaml
xpack.watcher.execution.default_throttle_period: 15m
```

Watcher 还支持基于确认（acknowledgement）的节流。可以用 ack watch API 确认某个动作，防止在条件持续为真时再次执行：

```http
POST _watcher/watch/<id>/_ack/<action_ids>
```

`<id>` 是监控 ID，`<action_ids>` 是要确认的动作 ID 列表（逗号分隔）。省略动作 ID 则确认全部动作。被确认的动作会保持 `acked` 状态，直到监控条件变为 false，届时状态变为 `awaits_successful_execution`。

## OpenJDK 与 SSL/TLS

不同的 OpenJDK 发行版可能包含不同的 CA 证书集，这会影响使用 TLS 的动作或输入，如 jira、pagerduty、slack 和 webhook。遇到 TLS 错误时，先升级到平台最新的 OpenJDK 发行版；如果仍不行，尝试升级到 Oracle JDK。

## 子页面

- [对数组每个元素执行动作](./watcher_action_foreach)
- [为动作添加条件](./watcher_action_conditions)
- [Email 动作](./watcher_action_email)
- [Webhook 动作](./watcher_action_webhook)
- [Index 动作](./watcher_action_index)
- [Logging 动作](./watcher_action_logging)
- [Slack 动作](./watcher_action_slack)
- [PagerDuty 动作](./watcher_action_pagerduty)
- [Jira 动作](./watcher_action_jira)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions.html)
