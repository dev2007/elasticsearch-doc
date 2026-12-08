# 最小桶聚合（Min bucket aggregation）

`min_bucket` 是一个同级管道聚合，用于在同级聚合中查找某个指定指标值最小的桶，并输出该桶的值以及 key。

- 指定的指标必须是数值类型。
- 同级聚合必须是多桶聚合。
- 最小值可能出现在多个桶中，因此返回的 `keys` 是数组。

## 语法

```json
{
  "min_bucket": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）指向要查找最小值的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会返回到聚合的 `value_as_string` 属性中，默认为 `null`。

## 示例

以下示例计算每月销售总额中的最小值：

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
    "min_monthly_sales": {
      "min_bucket": {
        "buckets_path": "sales_per_month>sales"
      }
    }
  }
}
```

`buckets_path` 指示该 `min_bucket` 聚合：希望在 `sales_per_month` 日期直方图的 `sales` 聚合里寻找最小值。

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
      "min_monthly_sales": {
          "keys": ["2015/02/01 00:00:00"],
          "value": 60.0
      }
   }
}
```

## 返回值

- `keys`：最小值所在桶的 key 数组，示例中为 `["2015/02/01 00:00:00"]`。因为最小值可能同时存在于多个桶中，所以 `keys` 是数组。
- `value`：找到的最小指标值，示例中为 `60.0`。
- 如果设置了 `format`，格式化后的值会出现在 `value_as_string` 中。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-min-bucket-aggregation.html)
