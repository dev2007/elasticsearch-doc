# 速率聚合（Rate aggregation）

`rate` 指标聚合只能用在 `date_histogram` 或 `composite` 聚合内部。它用于计算每个桶中文档或字段的变化率 / 比率。字段值可以从文档中的数值字段或 histogram 字段中提取。

对于 `composite` 聚合，要使 `rate` 聚合可用，必须恰好有一个 `date_histogram` source。

## 语法

```json
{
  "rate": {
    "unit": "month",
    "field": "requests"
  }
}
```

## 示例 1：按月份分桶，转换为年度销售率

直方图按月份分组，rate 转换为年度 rate。由于一年有 12 个月，年度 rate 会自动按月 rate 乘以 12 计算。

```bash
GET sales/_search
{
  "size": 0,
  "aggs": {
    "by_date": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "my_rate": {
          "rate": {
            "unit": "year"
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
  "aggregations": {
    "by_date": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "my_rate": {
            "value": 36.0
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "my_rate": {
            "value": 24.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "my_rate": {
            "value": 24.0
          }
        }
      ]
    }
  }
}
```

## 示例 2：按月份分桶，计算总销售额并转换为平均每日销售额

```bash
GET sales/_search
{
  "size": 0,
  "aggs": {
    "by_date": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "avg_price": {
          "rate": {
            "field": "price",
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
  "aggregations": {
    "by_date": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "avg_price": {
            "value": 17.741935483870968
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "avg_price": {
            "value": 2.142857142857143
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "avg_price": {
            "value": 12.096774193548388
          }
        }
      ]
    }
  }
}
```

## 示例 3：使用 composite 聚合计算每种商品每月的平均每日销售价格

`composite` 聚合包含一个 `date_histogram` source（按月份）和一个 `terms` source（按商品类型），并在其上计算 rate。

```bash
GET sales/_search?filter_path=aggregations&size=0
{
  "aggs": {
    "buckets": {
      "composite": {
        "sources": [
          {
            "month": {
              "date_histogram": {
                "field": "date",
                "calendar_interval": "month"
              }
            }
          },
          {
            "type": {
              "terms": {
                "field": "type"
              }
            }
          }
        ]
      },
      "aggs": {
        "avg_price": {
          "rate": {
            "field": "price",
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
  "aggregations": {
    "buckets": {
      "after_key": {
        "month": 1425168000000,
        "type": "t-shirt"
      },
      "buckets": [
        {
          "key": {
            "month": 1420070400000,
            "type": "bag"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 4.838709677419355
          }
        },
        {
          "key": {
            "month": 1420070400000,
            "type": "hat"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 6.451612903225806
          }
        },
        {
          "key": {
            "month": 1420070400000,
            "type": "t-shirt"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 6.451612903225806
          }
        },
        {
          "key": {
            "month": 1422748800000,
            "type": "hat"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 1.7857142857142858
          }
        },
        {
          "key": {
            "month": 1422748800000,
            "type": "t-shirt"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 0.35714285714285715
          }
        },
        {
          "key": {
            "month": 1425168000000,
            "type": "hat"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 6.451612903225806
          }
        },
        {
          "key": {
            "month": 1425168000000,
            "type": "t-shirt"
          },
          "doc_count": 1,
          "avg_price": {
            "value": 5.645161290322581
          }
        }
      ]
    }
  }
}
```

## 示例 4：使用 mode: value_count

将计算从默认的 sum 改为字段值数量：

```bash
GET sales/_search
{
  "size": 0,
  "aggs": {
    "by_date": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "avg_number_of_sales_per_year": {
          "rate": {
            "field": "price",
            "unit": "year",
            "mode": "value_count"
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
  "aggregations": {
    "by_date": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "avg_number_of_sales_per_year": {
            "value": 36.0
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "avg_number_of_sales_per_year": {
            "value": 24.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "avg_number_of_sales_per_year": {
            "value": 24.0
          }
        }
      ]
    }
  }
}
```

## 脚本 / 运行时字段

如果需要基于未索引的值运行聚合，可以在运行时字段上运行聚合。下面示例在聚合前将价格乘以 `0.9` 进行调整：

```bash
GET sales/_search
{
  "size": 0,
  "runtime_mappings": {
    "price.adjusted": {
      "type": "double",
      "script": {
        "source": "emit(doc['price'].value * params.adjustment)",
        "params": {
          "adjustment": 0.9
        }
      }
    }
  },
  "aggs": {
    "by_date": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "avg_price": {
          "rate": {
            "field": "price.adjusted"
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
  "aggregations": {
    "by_date": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "avg_price": {
            "value": 495.0
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "avg_price": {
            "value": 54.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "avg_price": {
            "value": 337.5
          }
        }
      ]
    }
  }
}
```

## 参数

- `field`

  （可选，字符串）用于计算 rate 的字段，可来自数值字段或 histogram 字段。如果不指定，rate 聚合基于文档数量计算，即使用每个桶中的文档数。

- `unit`

  （可选，字符串）rate 的时间单位，取值为 `second`、`minute`、`hour`、`day`、`week`、`month`、`quarter`、`year`。默认使用外层 `date_histogram` 的 interval。

  rate 需要与 `date_histogram` 的 interval 兼容：

  | rate unit | 兼容的 date_histogram calendar interval |
  |:--|:--|
  | `second`、`minute`、`hour`、`day`、`week` | 所有 interval |
  | `month` | 仅 `month`、`quarter`、`year` |
  | `quarter` | 仅 `month`、`quarter`、`year` |
  | `year` | 仅 `month`、`quarter`、`year` |

  如果 `date_histogram` 不是 rate 聚合的直接父级，则 rate interval 与 histogram interval 必须属于同一组：`[second, minute, hour, day, week]` 或 `[month, quarter, year]`。

- `mode`

  （可选，字符串）计算模式。默认 `sum`，计算字段所有值的总和；`value_count` 使用字段值的数量。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-rate-aggregation.html)
