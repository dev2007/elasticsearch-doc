# 移动百分位聚合（Moving percentiles aggregation）

给定一组有序的 percentiles，`moving_percentiles` 聚合会在这些 percentiles 上滑动一个窗口，并允许计算累积百分位数。

这在概念上与移动函数管道聚合非常相似，不同之处在于：它处理的是 **percentiles sketches**，而不是实际的桶值。

## 语法

```json
{
  "moving_percentiles": {
    "buckets_path": "the_percentile",
    "window": 10
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）指向目标 percentile 的路径。

- `window`

  （必需，整数）在 histogram 上滑动的窗口大小。

- `shift`

  （可选，整数）窗口位置的偏移量，默认 `0`。

## 示例

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_percentile": {
          "percentiles": {
            "field": "price",
            "percents": [ 1.0, 99.0 ]
          }
        },
        "the_movperc": {
          "moving_percentiles": {
            "buckets_path": "the_percentile",
            "window": 10
          }
        }
      }
    }
  }
}
```

Moving percentiles 的构建方式：

1. 先在某个字段上指定 `histogram` 或 `date_histogram`；
2. 在该 histogram 内部添加 `percentiles` 指标；
3. 将 `moving_percentiles` 嵌入到该 histogram 中；
4. 使用 `buckets_path` 参数指向 histogram 内部的 percentiles 聚合。

响应：

```json
{
   "took": 11,
   "timed_out": false,
   "_shards": ...,
   "hits": ...,
   "aggregations": {
      "my_date_histo": {
         "buckets": [
             {
                 "key_as_string": "2015/01/01 00:00:00",
                 "key": 1420070400000,
                 "doc_count": 3,
                 "the_percentile": {
                     "values": {
                       "1.0": 151.0,
                       "99.0": 200.0
                     }
                 }
             },
             {
                 "key_as_string": "2015/02/01 00:00:00",
                 "key": 1422748800000,
                 "doc_count": 2,
                 "the_percentile": {
                     "values": {
                       "1.0": 10.4,
                       "99.0": 49.6
                     }
                 },
                 "the_movperc": {
                   "values": {
                     "1.0": 151.0,
                     "99.0": 200.0
                   }
                 }
             },
             {
                 "key_as_string": "2015/03/01 00:00:00",
                 "key": 1425168000000,
                 "doc_count": 2,
                 "the_percentile": {
                    "values": {
                      "1.0": 175.25,
                      "99.0": 199.75
                    }
                 },
                 "the_movperc": {
                    "values": {
                      "1.0": 11.6,
                      "99.0": 200.0
                    }
                 }
             }
         ]
      }
   }
}
```

`moving_percentiles` 的输出格式继承自其所引用的 percentiles 聚合的格式。

## shift 参数

默认情况下，也就是 `shift = 0` 时，用于计算的窗口是**最后 n 个值，不包含当前桶**。将 `shift` 增加 1，会将窗口的起始位置向右移动 1 位。

- 要将当前桶包含在窗口中，使用 `shift = 1`
- 要居中对齐，即当前桶前后各有 `n / 2` 个值，使用 `shift = window / 2`
- 要右对齐，即当前桶之后的 `n` 个值，使用 `shift = window`

如果任一窗口边界超出数据序列边界，窗口会收缩，仅包含可用值。

## 限制

- `moving_percentiles` 必须嵌入在 `histogram` 或 `date_histogram` 聚合中。
- `buckets_path` 必须指向 histogram 内部的 percentiles 聚合。
- 它处理的是 percentiles sketches，而不是实际桶值。
- 输出格式继承自所引用的 percentiles 聚合。
- 始终使用 `skip` gap policy。
- 如果窗口边界超出数据边界，窗口会自动收缩为可用值范围。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-moving-percentiles-aggregation.html)
