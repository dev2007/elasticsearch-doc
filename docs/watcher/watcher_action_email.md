# Email 动作（Email action）

email 动作用来发送电子邮件通知。需要配置 Elasticsearch 的邮件设置（如 SMTP 主机）后才能使用。

```http
PUT _watcher/watch/error_logs_alert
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
  "actions": {
    "email_administrator": {
      "email": {
        "to": "sys.admino@host.domain",
        "subject": "Encountered {{ctx.payload.hits.total}} errors",
        "body": "Too many errors in the system, see attached data",
        "priority": "high",
        "attachments": {
          "attached_data": {
            "data": {"format": "json"}
          }
        }
      }
    }
  }
}
```

常用参数：

- `to`、`cc`、`bcc`、`from`、`reply_to`：邮件地址；
- `subject`、`text`/`body`：主题和正文，支持 mustache 模板；
- `priority`：优先级，如 `high`、`normal`、`low`；
- `attachments`：附件，可附加 payload 数据或搜索结果，支持 json、yaml、txt、csv 等格式；
- `html`：HTML 正文。

邮件内容可以使用 `{{ctx.*}}` 引用执行上下文中的字段。敏感凭据（如 SMTP 密码）应存放在 Elasticsearch keystore 中，并可结合 Watcher 敏感数据加密。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-email.html)
