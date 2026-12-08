# 桶选择器聚合（Bucket selector aggregation）

`bucket_selector` 是一个父级管道聚合，执行脚本决定当前桶是否保留在其父级多桶聚合中。指定指标必须是数值型，脚本必须返回布尔值。如果脚本语言是 `expression`，则允许返回数值：此时 `0.0` 被视为 `false`，其他所有值被视为 `true`。

`bucket_selector` 与所有管道聚合一样，会在所有其他兄弟聚合执行完成后才执行。这意味着使用 `bucket_selector` 过滤响应中的桶并**不会节省**聚合执行时间。

## 语法

```json
{
  "bucket_selector": {
    "buckets_path": {
      "my_var1": "the_sum",
      "my_var2": "the_value_count"
    },
    "script": "params.my_var1 > params.my_var2"
  }
}
```

其中，`my_var1` 是该 `buckets_path` 在脚本中使用的变量名，`the_sum` 是该变量所使用的指标路径。

## 参数

- `script`

  （必需）此聚合要执行的脚本，可以是 inline、file 或 indexed 脚本。

- `buckets_path`

  （必需，对象）脚本变量到桶路径的映射，即脚本变量与希望用作该变量的桶 / 指标路径的关联关系。

- `gap_policy`

  （可选，字符串）当数据中出现空缺时应用的策略，默认 `skip`。

## 示例

以下示例只保留每月总销售额大于 `200` 的桶：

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
        "total_sales": {
          "sum": {
            "field": "price"
          }
        },
        "sales_bucket_filter": {
          "bucket_selector": {
            "buckets_path": {
              "totalSales": "total_sales"
            },
            "script": "params.totalSales > 200"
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
    "sales_per_month": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "total_sales": {
            "value": 550.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "total_sales": {
            "value": 375.0
          }
        }
      ]
    }
  }
}
```

`2015/02/01 00:00:00` 的桶因总销售额低于 `200` 而被移除。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-bucket-selector-aggregation.html)
