# 桶排序聚合（Bucket sort aggregation）

`bucket_sort` 是一个父级管道聚合，用于对父级多桶聚合的桶进行排序。

可以指定零个或多个排序字段，并为每个字段指定对应的排序顺序。每个桶可以基于以下对象排序：

- `_key`
- `_count`
- 子聚合（sub-aggregations）

此外，可以设置 `from` 和 `size` 参数来截断返回的桶。

`bucket_sort` 与所有管道聚合一样，会在所有其他非管道聚合执行完成后才执行。这意味着排序只作用于父聚合已经返回的桶。

例如，如果父聚合是 `terms`，且其 `size` 设置为 `10`，那么 `bucket_sort` 只会对这 10 个返回的 term 桶进行排序。

## 语法

```json
{
  "bucket_sort": {
    "sort": [
      { "sort_field_1": { "order": "asc" } },
      { "sort_field_2": { "order": "desc" } },
      "sort_field_3"
    ],
    "from": 1,
    "size": 3
  }
}
```

这里，`sort_field_1` 是要用作主排序依据的 bucket path，排序顺序为升序。

`sort` 是一个字段列表，可包含多个排序键。排序按键在数组中的顺序生效：

- `sort_field_1` 是主排序字段，示例中为 `asc`
- `sort_field_2` 是后续排序字段，示例中为 `desc`
- `sort_field_3` 以字符串形式给出，作为 bucket path 使用

排序字段可以是 `_key`、`_count` 或子聚合路径。

## 参数

- `sort`

  （可选，数组）用于排序的字段列表。

- `from`

  （可选，整数）指定位置之前的桶将被截断，默认 `0`。

- `size`

  （可选，整数）要返回的桶数量。默认返回父聚合的所有桶。

- `gap_policy`

  （可选，字符串）数据中遇到空缺时应用的策略，默认 `skip`。

## 示例：按总销售额降序返回前 3 个月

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
        "sales_bucket_sort": {
          "bucket_sort": {
            "sort": [
              { "total_sales": { "order": "desc" } }
            ],
            "size": 3
          }
        }
      }
    }
  }
}
```

可能的响应：

```json
{
   "took": 82,
   "timed_out": false,
   "_shards": .../,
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
            },
            {
               "key_as_string": "2015/02/01 00:00:00",
               "key": 1422748800000,
               "doc_count": 2,
               "total_sales": {
                   "value": 60.0
               }
            }
         ]
      }
   }
}
```

## 示例：不排序，仅截断结果

也可以只使用 `bucket_sort` 截断结果，而不进行排序。方法是只使用 `from` 和 / 或 `size`，不指定 `sort`。

以下示例只返回第二个桶：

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
        "bucket_truncate": {
          "bucket_sort": {
            "from": 1,
            "size": 1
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
   "_shards": .../,
   "hits": ...,
   "aggregations": {
      "sales_per_month": {
         "buckets": [
            {
               "key_as_string": "2015/02/01 00:00:00",
               "key": 1422748800000,
               "doc_count": 2
            }
         ]
      }
   }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-bucket-sort-aggregation.html)
