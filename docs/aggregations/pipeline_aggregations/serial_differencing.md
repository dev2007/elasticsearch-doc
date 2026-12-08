# 序列差分聚合（Serial differencing aggregation）

序列差分是一种管道聚合，使用当前数据点与其他固定时间间隔的数据点之间的差异来计算结果。

该聚合使用简单公式：

```text
derivative(t) = value(t) - value(t-n)
```

其中 `n` 是 “lag period”（滞后周期）。

## 语法

```json
{
  "serial_diff": {
    "buckets_path": "the_sum",
    "lag": 7
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要计算序列差分的桶路径。

- `lag`

  （必需，整数）从当前桶往回看的间隔数量。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会在聚合的 `value_as_string` 属性中返回，默认为 `null`。

## 示例

以下示例先按天对销售数据建立 histogram，再按周 `lag` 计算序列差分；返回的差分值表示本周某一天与上周同一天的销售额差异。

```bash
POST /sales/_search
{
  "size": 0,
  "aggs": {
    "sales_per_day": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "day"
      },
      "aggs": {
        "sales": {
          "sum": {
            "field": "price"
          }
        },
        "sales_difference": {
          "serial_diff": {
            "buckets_path": "sales",
            "lag": 7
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
  "took": 11,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "sales_per_day": {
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
          "key_as_string": "2015/01/02 00:00:00",
          "key": 1420156800000,
          "doc_count": 2,
          "sales": {
            "value": 60.0
          }
        },
        {
          "key_as_string": "2015/01/03 00:00:00",
          "key": 1420243200000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          }
        },
        {
          "key_as_string": "2015/01/04 00:00:00",
          "key": 1420329600000,
          "doc_count": 2,
          "sales": {
            "value": 275.0
          }
        },
        {
          "key_as_string": "2015/01/05 00:00:00",
          "key": 1420416000000,
          "doc_count": 2,
          "sales": {
            "value": 300.0
          }
        },
        {
          "key_as_string": "2015/01/06 00:00:00",
          "key": 1420502400000,
          "doc_count": 2,
          "sales": {
            "value": 200.0
          }
        },
        {
          "key_as_string": "2015/01/07 00:00:00",
          "key": 1420588800000,
          "doc_count": 2,
          "sales": {
            "value": 100.0
          }
        },
        {
          "key_as_string": "2015/01/08 00:00:00",
          "key": 1420675200000,
          "doc_count": 2,
          "sales": {
            "value": 50.0
          },
          "sales_difference": {
            "value": -500.0
          }
        },
        {
          "key_as_string": "2015/01/09 00:00:00",
          "key": 1420761600000,
          "doc_count": 2,
          "sales": {
            "value": 200.0
          },
          "sales_difference": {
            "value": 140.0
          }
        },
        {
          "key_as_string": "2015/01/10 00:00:00",
          "key": 1420848000000,
          "doc_count": 2,
          "sales": {
            "value": 75.0
          },
          "sales_difference": {
            "value": -300.0
          }
        }
      ]
    }
  }
}
```

结果中：

- `2015/01/08` 的差分值为 `-500.0`，即 `50.0 - 550.0`，表示与 7 天前同一天的差值。
- `2015/01/09` 的差分值为 `140.0`，即 `200.0 - 60.0`。
- `2015/01/10` 的差分值为 `-300.0`，即 `75.0 - 375.0`。

注意：滞后周期为 7，因此前 7 个桶没有差分值。

## 限制

- `serial_diff` 会在连续桶上执行差分计算，但不支持稀疏磁盘上的桶。
- 通常最安全的方式是强制外层 histogram 的 `min_doc_count` 为 `0`，以确保不丢失桶。
- 若底层 histogram 缺少桶，会导致差分计算跳过空缺数据。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-serialdiff-aggregation.html)
