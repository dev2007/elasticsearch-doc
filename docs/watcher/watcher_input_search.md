# Search input（搜索输入）

搜索输入执行 Elasticsearch 搜索，并把结果加载到执行上下文的 `ctx.payload`。这是最常用的输入类型，因为大多数监控条件都基于索引中的数据。

```json
"input": {
  "search": {
    "request": {
      "indices": ["logs-*"],
      "body": {
        "query": {
          "bool": {
            "filter": [
              {
                "range": {
                  "@timestamp": {
                    "gte": "now-5m"
                  }
                }
              }
            ]
          }
        },
        "aggs": {
          "errors_by_service": {
            "terms": {
              "field": "service.keyword"
            }
          }
        }
      }
    }
  }
}
```

可以在条件中访问命中总数：

```json
"condition": {
  "compare": {
    "ctx.payload.hits.total": {
      "gt": 0
    }
  }
}
```

也可以访问聚合结果，例如 `ctx.payload.aggregations.errors_by_service.buckets`。

搜索输入支持完整 Elasticsearch 查询 DSL，包括聚合、排序和 `_source` 过滤。对于时间序列监控，通常用 `now-5m` 等相对时间范围检查最近数据。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/input-search.html)
