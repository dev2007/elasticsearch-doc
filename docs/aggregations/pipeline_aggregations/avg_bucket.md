# 平均桶聚合（Average bucket aggregation）

`avg_bucket` 是一个同级管道聚合（sibling pipeline aggregation），用于计算同级聚合中指定指标的平均值。

指定的指标必须是数值型，且同级聚合必须是多桶聚合（multi-bucket aggregation）。

## 语法

```json
"avg_bucket": {
  "buckets_path": "sales_per_month>sales",
  "gap_policy": "skip",
  "format": "#,##0.00;(#,##0.00)"
}
```

## 参数

- `buckets_path`

  （必需，字符串）指向要计算平均值的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会以 `value_as_string` 属性返回。

## 响应体

| 字段 | 类型 | 说明 |
|:--|:--|:--|
| `value` | float | `buckets_path` 指定指标的平均值 |
| `value_as_string` | string | 聚合的格式化输出值，仅当请求中指定了 `format` 时提供 |

## 示例

下面的 `avg_monthly_sales` 聚合使用 `avg_bucket` 计算每月平均销售额：

```bash
POST _search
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
    "avg_monthly_sales": {
      "avg_bucket": {
        "buckets_path": "sales_per_month>sales",
        "gap_policy": "skip",
        "format": "#,##0.00;(#,##0.00)"
      }
    }
  }
}
```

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
    "avg_monthly_sales": {
      "value": 328.33333333333333,
      "value_as_string": "328.33"
    }
  }
}
```

## 限制

- `avg_bucket` 是同级管道聚合，作用于同级的多桶聚合。
- 被平均的指标必须是数值型。
- 同级聚合必须是多桶聚合。
- `value_as_string` 只有在请求中指定 `format` 时才会返回。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-avg-bucket-aggregation.html)
