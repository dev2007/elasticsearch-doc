# 最大桶聚合（Max bucket aggregation）

`max_bucket` 是一个同级管道聚合，用于在同级聚合中查找指定指标值最大的桶，并输出该桶的值以及桶的 key(s)。

要求：

- 指定的指标必须是数值型。
- 同级聚合必须是多桶聚合。

## 语法

```json
{
  "max_bucket": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）指向需要查找最大值的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会返回在聚合的 `value_as_string` 属性中，默认为 `null`。

## 示例

以下示例查找每月销售总额 `sales` 中的最大值：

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
    "max_monthly_sales": {
      "max_bucket": {
        "buckets_path": "sales_per_month>sales"
      }
    }
  }
}
```

`buckets_path` 指示 `max_bucket` 聚合查找 `sales_per_month` 日期直方图聚合中 `sales` 聚合的最大值。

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
    "max_monthly_sales": {
      "keys": [
        "2015/01/01 00:00:00"
      ],
      "value": 550.0
    }
  }
}
```

## 返回值

- `value`：指定指标在所有桶中的最大值，示例中为 `550.0`。
- `keys`：具有最大值的桶 key 数组，示例中为 `["2015/01/01 00:00:00"]`。`keys` 是数组，因为最大值可能同时存在于多个桶中。
- 如果设置了 `format` 参数，还会返回 `value_as_string`，即格式化后的最大值字符串。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-max-bucket-aggregation.html)
