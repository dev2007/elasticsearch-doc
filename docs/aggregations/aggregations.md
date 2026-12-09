# 聚合（Aggregations）

聚合把数据汇总为指标、统计或其他分析。聚合可以帮助你回答如下问题：

- 我网站的平均加载时间是多少？
- 基于交易量，谁是我最有价值的客户？
- 在我的网络上，多大的文件可以算作大文件？
- 每个商品类别分别有多少商品？

Elasticsearch 把聚合分为三类：

- **指标聚合**：从字段值计算指标，例如总和或平均值。
- **桶聚合**：根据字段值、范围或其他标准把文档分组到桶中。
- **管道聚合**：以其他聚合的输出（而非文档或字段）作为输入。

## 运行聚合

可以在[搜索](/search/search_your_data/search)中通过 search API 的 `aggs` 参数运行聚合。以下搜索对 `my-field` 运行词条聚合：

```http
GET /my-index-000001/_search
{
  "aggs": {
    "my-agg-name": {
      "terms": {
        "field": "my-field"
      }
    }
  }
}
```

聚合结果位于响应的 `aggregations` 对象中：

```json
{
  "took": 78,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 5,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [...]
  },
  "aggregations": {
    "my-agg-name": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": []
    }
  }
}
```

以上是 `my-agg-name` 聚合的结果。

## 更改聚合的作用范围

使用 `query` 参数限制聚合运行的文档范围：

```http
GET /my-index-000001/_search
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-1d/d",
        "lt": "now/d"
      }
    }
  },
  "aggs": {
    "my-agg-name": {
      "terms": {
        "field": "my-field"
      }
    }
  }
}
```

## 只返回聚合结果

默认情况下，包含聚合的搜索同时返回搜索命中和聚合结果。要只返回聚合结果，把 `size` 设为 `0`：

```http
GET /my-index-000001/_search
{
  "size": 0,
  "aggs": {
    "my-agg-name": {
      "terms": {
        "field": "my-field"
      }
    }
  }
}
```

## 运行多个聚合

可以在同一请求中指定多个聚合：

```http
GET /my-index-000001/_search
{
  "aggs": {
    "my-first-agg-name": {
      "terms": {
        "field": "my-field"
      }
    },
    "my-second-agg-name": {
      "avg": {
        "field": "my-other-field"
      }
    }
  }
}
```

## 运行子聚合

桶聚合支持桶或指标子聚合。例如带平均值子聚合的词条聚合，会为每个文档桶计算平均值。子聚合的嵌套层级和深度没有限制：

```http
GET /my-index-000001/_search
{
  "aggs": {
    "my-agg-name": {
      "terms": {
        "field": "my-field"
      },
      "aggs": {
        "my-sub-agg-name": {
          "avg": {
            "field": "my-other-field"
          }
        }
      }
    }
  }
}
```

响应把子聚合结果嵌套在父聚合之下：

```json
{
  "aggregations": {
    "my-agg-name": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "foo",
          "doc_count": 5,
          "my-sub-agg-name": {
            "value": 75.0
          }
        }
      ]
    }
  }
}
```

- 父聚合 `my-agg-name` 的结果。
- `my-agg-name` 的子聚合 `my-sub-agg-name` 的结果。

## 添加自定义元数据

使用 `meta` 对象把自定义元数据关联到聚合：

```http
GET /my-index-000001/_search
{
  "aggs": {
    "my-agg-name": {
      "terms": {
        "field": "my-field"
      },
      "meta": {
        "my-metadata-field": "foo"
      }
    }
  }
}
```

响应原样返回 `meta` 对象：

```json
{
  "aggregations": {
    "my-agg-name": {
      "meta": {
        "my-metadata-field": "foo"
      },
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": []
    }
  }
}
```

## 返回聚合类型

默认情况下，聚合结果只包含聚合名称，不包含类型。要返回聚合类型，使用 `typed_keys` 查询参数：

```http
GET /my-index-000001/_search?typed_keys
{
  "aggs": {
    "my-agg-name": {
      "histogram": {
        "field": "my-field",
        "interval": 1000
      }
    }
  }
}
```

响应把聚合类型作为聚合名称的前缀返回：

```json
{
  "aggregations": {
    "histogram#my-agg-name": {
      "buckets": []
    }
  }
}
```

以上是聚合类型 `histogram`，后接 `#` 分隔符和聚合名称 `my-agg-name`。

> **重要**：某些聚合返回的聚合类型与请求中的类型不同。例如 terms、significant terms 和 percentiles 聚合会根据聚合字段的数据类型返回不同的聚合类型。

## 在聚合中使用脚本

当字段与所需的聚合不完全匹配时，应基于运行时字段聚合：

```http
GET /my-index-000001/_search?size=0
{
  "runtime_mappings": {
    "message.length": {
      "type": "long",
      "script": "emit(doc['message.keyword'].value.length())"
    }
  },
  "aggs": {
    "message_length": {
      "histogram": {
        "interval": 10,
        "field": "message.length"
      }
    }
  }
}
```

脚本动态计算字段值，这会给聚合带来少量开销。除了计算时间，某些聚合（如 terms 和 filters）在运行时字段上无法使用部分优化。使用运行时字段的性能开销因聚合而异。

## 聚合缓存

为了加快响应，Elasticsearch 把经常运行的聚合结果缓存到分片请求缓存中。要获得缓存结果，每次搜索使用相同的 `preference` 字符串。如果不需要搜索命中，把 `size` 设为 `0`，避免填满缓存。

Elasticsearch 把具有相同 preference 字符串的搜索路由到相同分片。如果分片数据在多次搜索之间没有变化，分片就会返回缓存的聚合结果。

## long 值的限制

运行聚合时，Elasticsearch 使用 `double` 值保存和表示数值数据。因此，对大于 2⁵³ 的 `long` 数值的聚合是近似值。

## 子页面

- [桶聚合](./bucket_aggregations/terms)（共 34 篇）
- [指标聚合](./metrics_aggregations/avg)（共 25 篇）
- [管道聚合](./pipeline_aggregations/avg_bucket)（共 21 篇）

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations.html)
