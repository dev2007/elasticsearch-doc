# 百分位桶聚合（Percentiles bucket aggregation）

`percentiles_bucket` 是一种同级管道聚合，用于计算指定同级聚合中某个指标在所有桶上的百分位数。

要求：

- 指定的指标必须是数值型。
- 同级聚合必须是多桶聚合。

## 语法

```json
{
  "percentiles_bucket": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）指向要计算百分位数的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会在聚合的 `value_as_string` 属性中返回，默认为 `null`。

- `percents`

  （可选，数组）要计算的百分位数列表，默认 `[1, 5, 25, 50, 75, 95, 99]`。

- `keyed`

  （可选，布尔值）控制是否以哈希 / 对象形式返回结果（而不是键值对数组），默认 `true`。

## 示例

以下示例计算每月 `sales` 桶总销售额的百分位数：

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
    "percentiles_monthly_sales": {
      "percentiles_bucket": {
        "buckets_path": "sales_per_month>sales",
        "percents": [25.0, 50.0, 75.0]
      }
    }
  }
}
```

`buckets_path` 告诉 `percentiles_bucket` 聚合对 `sales_per_month` 日期直方图中的 `sales` 聚合计算百分位数；`percents` 指定要计算的第 25、50、75 百分位数。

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
    "percentiles_monthly_sales": {
      "values": {
        "25.0": 375.0,
        "50.0": 375.0,
        "75.0": 550.0
      }
    }
  }
}
```

默认情况下 `keyed: true`，结果以对象 / 哈希形式放在 `values` 中。如果设置 `keyed: false`，则返回键值对数组形式。

## 实现与限制

- `percentiles_bucket` 计算的是**精确百分位数**，不是近似值，这与 Percentiles 指标聚合不同。
- 实现会在内存中维护一个排序后的数据列表来计算百分位数，计算完成后再丢弃数据。如果在单个 `percentiles_bucket` 中对数百万个数据点计算百分位数，可能遇到内存压力问题。
- Percentile Bucket 返回的是最接近请求百分位数的输入数据点，**不会在数据点之间进行插值**。
- 索引计算向正无穷方向取整。例如有 8 个数据点，请求第 50 百分位数，会返回第 4 个数据点，因为 `ROUND_UP(.50 * (8-1))` 为 `4`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-percentiles-bucket-aggregation.html)
