# HTTP input（HTTP 输入）

HTTP 输入向外部 HTTP 或 HTTPS 服务发起请求，并把响应加载到执行上下文的 `ctx.payload`。适合把第三方系统的数据或状态纳入监控条件。

```json
"input": {
  "http": {
    "request": {
      "host": "example.com",
      "port": 80,
      "path": "/api/status",
      "method": "get",
      "headers": {
        "Content-Type": "application/json"
      }
    }
  }
}
```

请求结果以结构化形式保存在 payload 中，可在条件中检查响应状态码或内容，例如：

```json
"condition": {
  "compare": {
    "ctx.payload._status_code": {
      "gte": 400
    }
  }
}
```

HTTP 输入支持：

- `host`、`port`、`path`、`method`、`headers`、`params`；
- `scheme`：`http` 或 `https`；
- `auth`：基本认证凭据；
- `proxy`：代理设置；
- `connection_timeout`、`read_timeout`：连接和读取超时。

如果启用了 Watcher 敏感数据加密，认证凭据会以密文形式保存。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/input-http.html)
