# Index 动作（Index action）

index 动作把数据写入 Elasticsearch 索引，常用于保存告警结果或把监控数据归档。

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
    "index_payload": {
      "index": {
        "index": "error-logs",
        "doc_type": "doc"
      }
    }
  }
}
```

常用参数：

- `index`：目标索引名，支持 mustache 模板，例如按日期命名；
- `doc_id`：可选文档 ID，支持模板；
- `op_type`：可选 `create`，避免覆盖已有文档；
- `refresh`：写入后是否刷新索引。

如果不指定 `doc_id`，Elasticsearch 会生成文档 ID。写入的数据来自当前执行上下文的 payload。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-index.html)
