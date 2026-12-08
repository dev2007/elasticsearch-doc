# 扩展统计桶聚合（Extended stats bucket aggregation）

`extended_stats_bucket` 是一个同级管道聚合，用于对一个同级多桶聚合中指定指标的所有桶计算多种统计值。指定指标必须是数值型，同级聚合必须是多桶聚合。

相比 `stats_bucket` 聚合，它提供更多统计信息，例如平方和、标准差等。

## 语法

```json
{
  "extended_stats_bucket": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要计算统计值的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会返回到聚合的 `value_as_string` 属性中，默认为 `null`。

- `sigma`

  （可选，浮点数）显示均值上下多少个标准差范围，默认 `2`。

## 示例

该示例计算按月销售桶的扩展统计值：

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
      "extended_stats_bucket": {
        "buckets_path": "sales_per_month>sales"
      }
    }
  }
}
```

`buckets_path` 指定该 `extended_stats_bucket` 聚合要对 `sales_per_month` 日期直方图里的 `sales` 聚合结果计算统计值。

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
         "sum": 985.0,
         "sum_of_squares": 446725.0,
         "variance": 41105.55555555556,
         "variance_population": 41105.55555555556,
         "variance_sampling": 61658.33333333334,
         "std_deviation": 202.74505063146563,
         "std_deviation_population": 202.74505063146563,
         "std_deviation_sampling": 248.3109609609156,
         "std_deviation_bounds": {
           "upper": 733.8234345962646,
           "lower": -77.15676792959795,
           "upper_population" : 733.8234345962646,
           "lower_population" : -77.15676792959795,
           "upper_sampling" : 824.9552552551645,
           "lower_sampling" : -168.28858858849787
         }
      }
   }
}
```

## 返回值

`extended_stats_bucket` 返回：

- `count`
- `min`
- `max`
- `avg`
- `sum`
- `sum_of_squares`
- `variance`
- `variance_population`
- `variance_sampling`
- `std_deviation`
- `std_deviation_population`
- `std_deviation_sampling`
- `std_deviation_bounds`：包含 `upper`、`lower`、`upper_population`、`lower_population`、`upper_sampling`、`lower_sampling`

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-extended-stats-bucket-aggregation.html)
