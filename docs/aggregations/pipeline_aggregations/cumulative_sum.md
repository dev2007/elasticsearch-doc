# 累积和聚合（Cumulative sum aggregation）

`cumulative_sum` 是一个父级管道聚合，用于计算父级 `histogram`（或 `date_histogram`）聚合中指定指标的累积和。指定指标必须是数值型，并且外层 histogram 必须将 `min_doc_count` 设置为 `0`（这是 `histogram` 聚合的默认值）。

## 语法

```json
{
  "cumulative_sum": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要进行累积和计算的桶路径。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会在聚合的 `value_as_string` 属性中返回，默认为 `null`。

## 示例

以下示例计算每月总销售额 `sales` 的累积和：

```bash
POST /sales/_search
{
  "size": 0,
  "aggs": {
    "sales_per_month": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "sales": {
          "sum": {
            "field": "price"
          }
        },
        "cumulative_sales": {
          "cumulative_sum": {
            "buckets_path": "sales"
          }
        }
      }
    }
  }
}
```

`buckets_path` 指示该累积和聚合使用 `sales` 聚合的输出进行计算。

响应：

```json
{
  "took": 11,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "sales_per_month": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "sales": {
            "value": 550.0
          },
          "cumulative_sales": {
            "value": 550.0
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "sales": {
            "value": 60.0
          },
          "cumulative_sales": {
            "value": 610.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          },
          "cumulative_sales": {
            "value": 985.0
          }
        }
      ]
    }
  }
}
```

## 限制

- `cumulative_sum` 必须在父级 `histogram` 或 `date_histogram` 聚合中使用。
- `buckets_path` 指定的指标必须是数值型。
- 外层 histogram 必须将 `min_doc_count` 设置为 `0`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-cumulative-sum-aggregation.html)
