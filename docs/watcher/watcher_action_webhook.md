# Webhook 动作（Webhook action）

webhook 动作向外部 HTTP 或 HTTPS 服务发送请求，可把告警推送到第三方系统。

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
  "actions": {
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

常用参数：

- `scheme`：`http` 或 `https`；
- `host`、`port`、`path`、`query_params`：目标 URL；
- `method`：HTTP 方法；
- `headers`：请求头；
- `body`：请求体，支持 mustache 模板；
- `auth`：基本认证凭据；
- `proxy`：代理配置；
- `connection_timeout`、`read_timeout`：超时时间；
- `ssl`：TLS 配置，如证书和信任库。

webhook 的响应会记录在动作结果和监控历史中。如果启用了 Watcher 敏感数据加密，认证凭据会以密文形式保存。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-webhook.html)
