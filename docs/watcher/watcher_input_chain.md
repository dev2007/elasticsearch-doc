# Chain input（链式输入）

链式输入允许按顺序执行多个输入，并把它们的结果合并到执行上下文的 `ctx.payload` 中。适合需要同时从多个来源加载数据的监控。

```json
"input": {
  "chain": {
    "inputs": [
      {
        "first": {
          "search": {
            "request": {
              "indices": ["logs"],
              "body": {
                "query": {
                  "match": {
                    "message": "error"
                  }
                }
              }
            }
          }
        }
      },
      {
        "second": {
          "http": {
            "request": {
              "host": "example.com",
              "path": "/api/status"
            }
          }
        }
      }
    ]
  }
}
```

每个输入的结果按名称放入 `ctx.payload`：

- `ctx.payload.first` 包含搜索结果；
- `ctx.payload.second` 包含 HTTP 响应。

链式输入可用于组合 Elasticsearch 数据与外部系统数据，并在同一条件或动作中同时使用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/input-chain.html)
