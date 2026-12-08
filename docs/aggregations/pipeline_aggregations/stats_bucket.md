# 统计桶聚合（Stats bucket aggregation）

`stats_bucket` 是一个同级管道聚合，用于对同级聚合中指定指标的所有桶计算多种统计值。指定的指标必须是数值型，同级聚合必须是多桶聚合。

## 语法

```json
{
  "stats_bucket": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要计算统计信息的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会在聚合结果的 `value_as_string` 属性中返回，默认为 `null`。

## 示例

以下示例计算每月 `sales` 的统计信息：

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
        }
      }
    },
    "stats_monthly_sales": {
      "stats_bucket": {
        "buckets_path": "sales_per_month>sales"
      }
    }
  }
}
```

`buckets_path` 指示该 `stats_bucket` 聚合对 `sales_per_month` 日期直方图中 `sales` 聚合的结果计算统计信息。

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
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "sales": {
            "value": 60.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          }
        }
      ]
    },
    "stats_monthly_sales": {
      "count": 3,
      "min": 60.0,
      "max": 550.0,
      "avg": 328.3333333333333,
      "sum": 985.0
    }
  }
}
```

## 返回值

- `count`：参与统计的桶数量，示例中为 `3`。
- `min`：指标最小值，示例中为 `60.0`。
- `max`：指标最大值，示例中为 `550.0`。
- `avg`：指标平均值，示例中为 `328.3333333333333`。
- `sum`：指标总和，示例中为 `985.0`。
- 如果指定了 `format`，格式化后的值会在 `value_as_string` 中返回。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-stats-bucket-aggregation.html)
