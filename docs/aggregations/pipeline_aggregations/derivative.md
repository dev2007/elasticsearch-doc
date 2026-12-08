# 导数聚合（Derivative aggregation）

导数聚合是一个父管道聚合，用于计算父 `histogram`（或 `date_histogram`）聚合中指定指标的导数。指定指标必须是数值型，并且外层 histogram 必须设置 `min_doc_count` 为 `0`（这是 `histogram` 聚合的默认值）。

## 语法

```json
{
  "derivative": {
    "buckets_path": "the_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要计算导数的桶路径。

- `gap_policy`

  （可选，字符串）数据中出现空缺时应用的策略，默认 `skip`。

- `format`

  （可选，字符串）输出值的 `DecimalFormat` 模式。如果指定，格式化后的值会在聚合的 `value_as_string` 属性中返回，默认为 `null`。

- `unit`

  （可选，字符串）导数计算的 x 轴单位。指定后会返回额外的 `normalized_value` 字段。

## 一阶导数

以下示例计算每月总销售额 `sales` 的导数：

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
        },
        "sales_deriv": {
          "derivative": {
            "buckets_path": "sales"
          }
        }
      }
    }
  }
}
```

`buckets_path` 指示该 derivative 聚合使用 `sales` 聚合的输出来计算导数。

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
          },
          "sales_deriv": {
            "value": -490.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          },
          "sales_deriv": {
            "value": 315.0
          }
        }
      ]
    }
  }
}
```

- 第一个桶没有导数，因为计算导数至少需要两个数据点。
- 导数隐式使用 `sales` 聚合和父 histogram 的单位；本例中若 `price` 字段单位为美元，则单位为 `$/month`。

## 二阶导数

可以通过将一个 derivative 管道聚合链接到另一个 derivative 管道聚合的结果上来计算二阶导数。以下示例同时计算每月总销售额的一阶导数和二阶导数：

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
        },
        "sales_deriv": {
          "derivative": {
            "buckets_path": "sales"
          }
        },
        "sales_2nd_deriv": {
          "derivative": {
            "buckets_path": "sales_deriv"
          }
        }
      }
    }
  }
}
```

二阶导数的 `buckets_path` 指向一阶导数的名称，即 `sales_deriv`。

响应：

```json
{
  "took": 50,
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
          },
          "sales_deriv": {
            "value": -490.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          },
          "sales_deriv": {
            "value": 315.0
          },
          "sales_2nd_deriv": {
            "value": 805.0
          }
        }
      ]
    }
  }
}
```

前两个桶没有二阶导数，因为计算二阶导数至少需要两个一阶导数数据点。

## 单位（Units）

`derivative` 聚合允许指定导数值的单位。这会额外返回一个 `normalized_value` 字段，用于报告按指定 x 轴单位换算后的导数值。

以下示例计算每月总销售额的导数，但要求按“每天销售额”的单位返回：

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
        },
        "sales_deriv": {
          "derivative": {
            "buckets_path": "sales",
            "unit": "day"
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
  "took": 50,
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
          },
          "sales_deriv": {
            "value": -490.0,
            "normalized_value": -15.806451612903226
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          },
          "sales_deriv": {
            "value": 315.0,
            "normalized_value": 11.25
          }
        }
      ]
    }
  }
}
```

- `value` 仍按原始单位报告，即 `per month`。
- `normalized_value` 按指定单位报告，即 `per day`。

## 限制

- 导数聚合必须在父 `histogram` 或 `date_histogram` 聚合内使用，`buckets_path` 指向的指标必须是数值型。
- 外层 histogram 必须设置 `min_doc_count` 为 `0`。
- 一阶导数至少需要两个数据点，因此第一个桶不会返回导数；二阶导数至少需要两个一阶导数数据点，因此前两个桶不会返回二阶导数。
- 指定 `unit` 会在结果中增加 `normalized_value`，但 `value` 仍保持原始单位。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-derivative-aggregation.html)
