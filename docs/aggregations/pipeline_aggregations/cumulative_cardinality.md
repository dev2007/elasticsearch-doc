# 累积基数聚合（Cumulative cardinality aggregation）

`cumulative_cardinality` 是一个父级管道聚合，用于在父级 `histogram` 或 `date_histogram` 聚合中计算累积基数（Cumulative Cardinality）。

指定的指标必须是 `cardinality` 聚合，并且外层 histogram 必须将 `min_doc_count` 设置为 `0`（对于 `histogram` 聚合这是默认值）。

`cumulative_cardinality` 聚合用于查找“新增项目总数”，例如每天网站的新访客数量。普通的 `cardinality` 聚合可以告诉你每天有多少唯一访客，但不能区分“新访客”或“重复访客”。`cumulative_cardinality` 聚合可用于确定每天唯一访客中有多少是“新”的。

## 语法

```json
{
  "cumulative_cardinality": {
    "buckets_path": "my_cardinality_agg"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要进行累积基数计算的 `cardinality` 聚合路径。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会在聚合的 `value_as_string` 属性中返回。默认为 `null`。

## 示例：计算每日 users 的累积基数

```bash
GET /user_hits/_search
{
  "size": 0,
  "aggs": {
    "users_per_day": {
      "date_histogram": {
        "field": "timestamp",
        "calendar_interval": "day"
      },
      "aggs": {
        "distinct_users": {
          "cardinality": {
            "field": "user_id"
          }
        },
        "total_new_users": {
          "cumulative_cardinality": {
            "buckets_path": "distinct_users"
          }
        }
      }
    }
  }
}
```

`buckets_path` 指示该聚合使用 `distinct_users` 聚合的输出作为累积基数计算的输入。

响应：

```json
{
  "took": 11,
  "timed_out": false,
  "_shards": .../,
  "hits": ...,
  "aggregations": {
    "users_per_day": {
      "buckets": [
        {
          "key_as_string": "2019-01-01T00:00:00.000Z",
          "key": 1546300800000,
          "doc_count": 2,
          "distinct_users": {
            "value": 2
          },
          "total_new_users": {
            "value": 2
          }
        },
        {
          "key_as_string": "2019-01-02T00:00:00.000Z",
          "key": 1546387200000,
          "doc_count": 2,
          "distinct_users": {
            "value": 2
          },
          "total_new_users": {
            "value": 3
          }
        },
        {
          "key_as_string": "2019-01-03T00:00:00.000Z",
          "key": 1546473600000,
          "doc_count": 3,
          "distinct_users": {
            "value": 3
          },
          "total_new_users": {
            "value": 4
          }
        }
      ]
    }
  }
}
```

- 第二天 `2019-01-02T00:00:00.000Z` 有 2 个不同用户，但 `total_new_users` 只增加到 `3`。这意味着当天 2 个用户中只有 1 个是新用户，另一个在前一天已经出现过。
- 第三天 `2019-01-03T00:00:00.000Z` 同样只有 3 个用户中的 1 个是完全新用户。

## 增量累积基数（Incremental cumulative cardinality）

`cumulative_cardinality` 聚合显示的是从被查询时间段开始以来的总的不同值计数。

有时查看“增量”计数更有用，即每天新增多少用户，而不是累计总数。这可以通过添加 `derivative` 聚合来实现：

```bash
GET /user_hits/_search
{
  "size": 0,
  "aggs": {
    "users_per_day": {
      "date_histogram": {
        "field": "timestamp",
        "calendar_interval": "day"
      },
      "aggs": {
        "distinct_users": {
          "cardinality": {
            "field": "user_id"
          }
        },
        "total_new_users": {
          "cumulative_cardinality": {
            "buckets_path": "distinct_users"
          }
        },
        "incremental_new_users": {
          "derivative": {
            "buckets_path": "total_new_users"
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
    "users_per_day": {
      "buckets": [
        {
          "key_as_string": "2019-01-01T00:00:00.000Z",
          "key": 1546300800000,
          "doc_count": 2,
          "distinct_users": {
            "value": 2
          },
          "total_new_users": {
            "value": 2
          }
        },
        {
          "key_as_string": "2019-01-02T00:00:00.000Z",
          "key": 1546387200000,
          "doc_count": 2,
          "distinct_users": {
            "value": 2
          },
          "total_new_users": {
            "value": 3
          },
          "incremental_new_users": {
            "value": 1.0
          }
        },
        {
          "key_as_string": "2019-01-03T00:00:00.000Z",
          "key": 1546473600000,
          "doc_count": 3,
          "distinct_users": {
            "value": 3
          },
          "total_new_users": {
            "value": 4
          },
          "incremental_new_users": {
            "value": 1.0
          }
        }
      ]
    }
  }
}
```

首个 bucket `2019-01-01T00:00:00.000Z` 没有 `incremental_new_users` 值；从 `2019-01-02T00:00:00.000Z` 开始才出现增量值。

## 限制

- `cumulative_cardinality` 是父级管道聚合，必须位于父级 `histogram` 或 `date_histogram` 聚合内。
- `buckets_path` 指向的指标必须是 `cardinality` 聚合。
- 外层 histogram 必须设置 `min_doc_count: 0`。
- 如果需要“每天新增多少”，需要在 `cumulative_cardinality` 之上再添加 `derivative` 聚合。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-cumulative-cardinality-aggregation.html)
