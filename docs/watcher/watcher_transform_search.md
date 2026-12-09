# Search payload transform（搜索 payload 转换）

search payload transform 在集群上执行搜索，并用返回的搜索响应替换监控执行上下文中的当前 payload。

```http
PUT _watcher/watch/my_watch
{
  "transform": {
    "search": {
      "request": {
        "body": {
          "query": {"match_all": {}}
        }
      }
    }
  }
}
```

和所有基于搜索的构造一样，可以使用 Elasticsearch 支持的完整搜索 API。例如搜索所有 `events-*` 索引中 priority 为 error 的事件：

```http
PUT _watcher/watch/my_watch
{
  "transform": {
    "search": {
      "request": {
        "indices": ["events-*"],
        "body": {
          "size": 0,
          "query": {"match": {"priority": "error"}}
        }
      }
    }
  }
}
```

## 设置

| 名称 | 必需 | 默认 | 描述 |
|---|---|---|---|
| `request.search_type` | 否 | `query_then_fetch` | 搜索类型。 |
| `request.indices` | 否 | 所有索引 | 要搜索的一个或多个索引。 |
| `request.body` | 否 | `match_all` | 请求体，结构与 REST `_search` 请求相同，可包含 mustache 模板。 |
| `request.indices_options.expand_wildcards` | 否 | `open` | 如何展开索引通配符，可选 `open`、`closed`、`hidden`、`none`、`all`。 |
| `request.indices_options.ignore_unavailable` | 否 | `true` | 是否宽松忽略不可用索引。 |
| `request.indices_options.allow_no_indices` | 否 | `true` | 没有解析到索引时是否宽松返回空结果。 |
| `request.template` | 否 | - | 搜索模板的请求体。 |
| `timeout` | 否 | 30s | 等待搜索 API 返回的超时时间。 |

## 模板支持

search payload transform 支持 mustache 模板，可在请求体中直接使用，或引用已有模板（文件或 Elasticsearch 中存储的脚本）。

下例使用监控的计划时间作为查询条件：

```http
PUT _watcher/watch/my_watch
{
  "transform": {
    "search": {
      "request": {
        "indices": ["logstash-*"],
        "body": {
          "size": 0,
          "query": {
            "bool": {
              "must": {"match": {"priority": "error"}},
              "filter": [
                {
                  "range": {
                    "@timestamp": {
                      "gte": "{{ctx.trigger.scheduled_time}}||-30s",
                      "lte": "{{ctx.trigger.triggered_time}}"
                    }
                  }
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

模板模型是 `template.params` 与标准监控执行上下文模型的并集。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-search.html)
