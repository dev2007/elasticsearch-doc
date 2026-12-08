# 过滤器聚合（Filter aggregation）

过滤器聚合是一个单桶聚合，用于将文档集合缩小为匹配某个查询的文档。

## 示例

下面的示例同时计算所有 sales 的平均价格，以及所有 T-shirt sales 的平均价格：

```bash
POST /sales/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "avg_price": { "avg": { "field": "price" } },
    "t_shirts": {
      "filter": { "term": { "type": "t-shirt" } },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } }
      }
    }
  }
}
```

其中 `t_shirts` 桶通过 `filter` 限定为 `type: t-shirt`，并包含子聚合 `avg_price`，用于计算该过滤集合内的平均价格。

响应：

```json
{
  "aggregations": {
    "avg_price": { "value": 140.71428571428572 },
    "t_shirts": {
      "doc_count": 3,
      "avg_price": { "value": 128.33333333333334 }
    }
  }
}
```

## 使用顶层查询限制所有聚合

如果要限制搜索中**所有聚合**所基于的文档集合，应使用顶层的 `query`。这比使用单个过滤器聚合并嵌套子聚合更快。

推荐这样写：

```bash
POST /sales/_search?size=0&filter_path=aggregations
{
  "query": { "term": { "type": "t-shirt" } },
  "aggs": {
    "avg_price": { "avg": { "field": "price" } }
  }
}
```

而不是这样：

```bash
POST /sales/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "t_shirts": {
      "filter": { "term": { "type": "t-shirt" } },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } }
      }
    }
  }
}
```

## 多个过滤器时使用 filters 聚合

如果要使用多个过滤器对文档进行分组，应使用 `filters` 聚合。它比多个过滤器聚合更快。

推荐这样写：

```bash
POST /sales/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "f": {
      "filters": {
        "filters": {
          "hats": { "term": { "type": "hat" } },
          "t_shirts": { "term": { "type": "t-shirt" } }
        }
      },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } }
      }
    }
  }
}
```

该示例使用 `filters` 聚合生成两个过滤桶：`hats` 和 `t_shirts`，并在每个桶下执行子聚合 `avg_price`。

而不是这样：

```bash
POST /sales/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "hats": {
      "filter": { "term": { "type": "hat" } },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } }
      }
    },
    "t_shirts": {
      "filter": { "term": { "type": "t-shirt" } },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-filter-aggregation.html)
