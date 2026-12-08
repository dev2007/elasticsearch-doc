# 过滤器聚合（Filters aggregation）

`filters` 是一个多桶聚合，每个桶包含匹配某个查询的文档。

## 命名过滤器示例

以下示例分析日志消息。聚合会构建两个桶：

- `errors`：包含 `body` 中出现 `error` 的日志
- `warnings`：包含 `body` 中出现 `warning` 的日志

写入示例数据：

```bash
PUT /logs/_bulk?refresh
{"index":{"_id":1}}
{"body":"warning: page could not be rendered"}
{"index":{"_id":2}}
{"body":"authentication error"}
{"index":{"_id":3}}
{"body":"warning: connection timed out"}
```

查询与聚合：

```bash
GET /logs/_search
{
  "size": 0,
  "aggs": {
    "messages": {
      "filters": {
        "filters": {
          "errors": {
            "match": {
              "body": "error"
            }
          },
          "warnings": {
            "match": {
              "body": "warning"
            }
          }
        }
      }
    }
  }
}
```

响应：

```json
{
  "took": 9,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "messages": {
      "buckets": {
        "errors": {
          "doc_count": 1
        },
        "warnings": {
          "doc_count": 2
        }
      }
    }
  }
}
```

## 匿名过滤器（Anonymous filters）

`filters` 字段也可以作为过滤器数组提供，这种形式称为匿名过滤器。

```bash
GET /logs/_search
{
  "size": 0,
  "aggs": {
    "messages": {
      "filters": {
        "filters": [
          {
            "match": {
              "body": "error"
            }
          },
          {
            "match": {
              "body": "warning"
            }
          }
        ]
      }
    }
  }
}
```

过滤后的桶会按照请求中提供的顺序返回。

响应：

```json
{
  "took": 4,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "messages": {
      "buckets": [
        {
          "doc_count": 1
        },
        {
          "doc_count": 2
        }
      ]
    }
  }
}
```

## Other 桶

可以设置 `other_bucket` 参数，在响应中增加一个桶，用于包含不匹配任何给定过滤器的所有文档。

`other_bucket` 参数取值：

| 值 | 说明 |
|:--|:--|
| `false` | 不计算 `other` 桶 |
| `true` | 返回 `other` 桶。如果使用命名过滤器，桶默认名为 `_other_`；如果使用匿名过滤器，则作为最后一个桶返回 |

`other_bucket_key` 用于设置 `other` 桶的 key，替代默认值 `_other_`。设置该参数会隐式地将 `other_bucket` 设置为 `true`。

以下示例将 `other` 桶命名为 `other_messages`。先写入额外文档：

```bash
PUT /logs/_doc/4?refresh
{"body":"info: user Bob logged out"}
```

```bash
GET /logs/_search
{
  "size": 0,
  "aggs": {
    "messages": {
      "filters": {
        "other_bucket_key": "other_messages",
        "filters": {
          "errors": {
            "match": {
              "body": "error"
            }
          },
          "warnings": {
            "match": {
              "body": "warning"
            }
          }
        }
      }
    }
  }
}
```

响应：

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "messages": {
      "buckets": {
        "errors": {
          "doc_count": 1
        },
        "warnings": {
          "doc_count": 2
        },
        "other_messages": {
          "doc_count": 1
        }
      }
    }
  }
}
```

## 非键控响应（Non-keyed response）

默认情况下，命名过滤器聚合会以对象形式返回桶。但在某些排序场景中，例如 `bucket sort`，JSON 不保证对象元素的顺序。可以使用 `keyed` 参数将桶指定为对象数组。

`keyed` 参数取值：

| 值 | 说明 |
|:--|:--|
| `true` | 默认值。以对象形式返回桶 |
| `false` | 以对象数组形式返回桶 |

该参数会被匿名过滤器忽略。

以下示例包含命名过滤器 `t-shirt` 和 `hat`、子聚合 `avg_price`，以及按 `avg_price` 升序排序桶的管道聚合 `sort_by_avg_price`：

```bash
POST /sales/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "the_filter": {
      "filters": {
        "keyed": false,
        "filters": {
          "t-shirt": {
            "term": {
              "type": "t-shirt"
            }
          },
          "hat": {
            "term": {
              "type": "hat"
            }
          }
        }
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        },
        "sort_by_avg_price": {
          "bucket_sort": {
            "sort": {
              "avg_price": "asc"
            }
          }
        }
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "the_filter": {
      "buckets": [
        {
          "key": "t-shirt",
          "doc_count": 3,
          "avg_price": {
            "value": 128.33333333333334
          }
        },
        {
          "key": "hat",
          "doc_count": 3,
          "avg_price": {
            "value": 150.0
          }
        }
      ]
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-filters-aggregation.html)
