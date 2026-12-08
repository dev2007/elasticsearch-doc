# 桶脚本聚合（Bucket script aggregation）

`bucket_script` 是一个父级管道聚合，执行脚本对父级多桶聚合中指定指标进行逐桶计算。指定指标必须是数值型，脚本也必须返回数值。

## 语法

```json
{
  "bucket_script": {
    "buckets_path": {
      "my_var1": "the_sum",
      "my_var2": "the_value_count"
    },
    "script": "params.my_var1 / params.my_var2"
  }
}
```

其中，`my_var1` 是该 `buckets_path` 在脚本中使用的变量名，`the_sum` 是该变量所使用的指标路径。

## 参数

- `script`

  （必需）此聚合要执行的脚本，可以是 inline、file 或 indexed 脚本。

- `buckets_path`

  （必需，对象）脚本变量到桶路径的映射，即脚本变量与希望用作该变量的桶 / 指标路径的关联关系。路径可使用 `>` 引用嵌套聚合指标，例如 `t-shirts>sales`。

- `gap_policy`

  （可选，字符串）当数据中出现空缺（gap）时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 DecimalFormat 模式。如果指定，格式化后的值会在聚合结果的 `value_as_string` 属性中返回。默认为 `null`。

## 示例

以下示例计算每月 T-shirt 销售额相对于总销售额的百分比：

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
        "t-shirts": {
          "filter": {
            "term": {
              "type": "t-shirt"
            }
          },
          "aggs": {
            "sales": {
              "sum": {
                "field": "price"
              }
            }
          }
        },
        "t-shirt-percentage": {
          "bucket_script": {
            "buckets_path": {
              "tShirtSales": "t-shirts>sales",
              "totalSales": "total_sales"
            },
            "script": "params.tShirtSales / params.totalSales * 100"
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
               },
               "t-shirts": {
                   "doc_count": 1,
                   "sales": {
                       "value": 200.0
                   }
               },
               "t-shirt-percentage": {
                   "value": 36.36363636363637
               }
            },
            {
               "key_as_string": "2015/02/01 00:00:00",
               "key": 1422748800000,
               "doc_count": 2,
               "total_sales": {
                   "value": 60.0
               },
               "t-shirts": {
                   "doc_count": 1,
                   "sales": {
                       "value": 10.0
                   }
               },
               "t-shirt-percentage": {
                   "value": 16.666666666666664
               }
            },
            {
               "key_as_string": "2015/03/01 00:00:00",
               "key": 1425168000000,
               "doc_count": 2,
               "total_sales": {
                   "value": 375.0
               },
               "t-shirts": {
                   "doc_count": 1,
                   "sales": {
                       "value": 175.0
                   }
               },
               "t-shirt-percentage": {
                   "value": 46.666666666666664
               }
            }
         ]
      }
   }
}
```

## 限制

- `bucket_script` 是父级管道聚合，作用于父级多桶聚合中的每个桶。
- `buckets_path` 引用的指标必须是数值型；`script` 必须返回数值型结果。
- `script` 与 `buckets_path` 都是必填参数。
- 脚本中通过 `params.<变量名>` 访问 `buckets_path` 中定义的变量。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-bucket-script-aggregation.html)
