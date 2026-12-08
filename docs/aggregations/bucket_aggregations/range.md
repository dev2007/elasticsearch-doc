# 范围聚合（Range aggregation）

范围聚合是一种基于多桶值来源（values source）的聚合，允许用户定义一组范围，每个范围代表一个桶。在聚合过程中，会从每个文档中提取值，并检查该值是否匹配各个桶的范围，然后将相关文档归入对应桶。

注意：每个范围**包含 `from` 值，不包含 `to` 值**。

## 示例

```bash
GET sales/_search
{
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 100.0 },
          { "from": 100.0, "to": 200.0 },
          { "from": 200.0 }
        ]
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "price_ranges": {
      "buckets": [
        {
          "key": "*-100.0",
          "to": 100.0,
          "doc_count": 2
        },
        {
          "key": "100.0-200.0",
          "from": 100.0,
          "to": 200.0,
          "doc_count": 2
        },
        {
          "key": "200.0-*",
          "from": 200.0,
          "doc_count": 3
        }
      ]
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要执行范围聚合的字段，例如 `price`。

- `ranges`

  （必需，数组）范围数组，每个元素定义一个桶。

  - `from`：范围下界，包含该值。
  - `to`：范围上界，不包含该值。
  - `key`：可为某个范围自定义 key，常用于 `keyed: true` 场景。

- `keyed`

  （可选，布尔值）设为 `true` 时，会为每个桶关联唯一字符串 key，并以哈希而非数组形式返回范围。

## 键控响应（Keyed response）

将 `keyed` 标志设为 `true`，会为每个桶关联一个唯一字符串 key，并将范围作为哈希返回，而不是数组。

```bash
GET sales/_search
{
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "keyed": true,
        "ranges": [
          { "to": 100 },
          { "from": 100, "to": 200 },
          { "from": 200 }
        ]
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "price_ranges": {
      "buckets": {
        "*-100.0": {
          "to": 100.0,
          "doc_count": 2
        },
        "100.0-200.0": {
          "from": 100.0,
          "to": 200.0,
          "doc_count": 2
        },
        "200.0-*": {
          "from": 200.0,
          "doc_count": 3
        }
      }
    }
  }
}
```

也可以为每个范围自定义 key。

```bash
GET sales/_search
{
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "keyed": true,
        "ranges": [
          { "key": "cheap", "to": 100 },
          { "key": "average", "from": 100, "to": 200 },
          { "key": "expensive", "from": 200 }
        ]
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "price_ranges": {
      "buckets": {
        "cheap": {
          "to": 100.0,
          "doc_count": 2
        },
        "average": {
          "from": 100.0,
          "to": 200.0,
          "doc_count": 2
        },
        "expensive": {
          "from": 200.0,
          "doc_count": 3
        }
      }
    }
  }
}
```

## 使用运行时字段

如果文档中的数据与希望聚合的数据不完全一致，可以使用运行时字段。例如，应用特定货币换算率。

```bash
GET sales/_search
{
  "runtime_mappings": {
    "price.euros": {
      "type": "double",
      "script": {
        "source": """
          emit(doc['price'].value * params.conversion_rate)
        """,
        "params": {
          "conversion_rate": 0.835526591
        }
      }
    }
  },
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price.euros",
        "ranges": [
          { "to": 100 },
          { "from": 100, "to": 200 },
          { "from": 200 }
        ]
      }
    }
  }
}
```

## 子聚合（Sub aggregations）

下面的示例不仅将文档分桶到不同价格区间，还计算每个价格区间内价格的统计信息。

```bash
GET sales/_search
{
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 100 },
          { "from": 100, "to": 200 },
          { "from": 200 }
        ]
      },
      "aggs": {
        "price_stats": {
          "stats": { "field": "price" }
        }
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "price_ranges": {
      "buckets": [
        {
          "key": "*-100.0",
          "to": 100.0,
          "doc_count": 2,
          "price_stats": {
            "count": 2,
            "min": 10.0,
            "max": 50.0,
            "avg": 30.0,
            "sum": 60.0
          }
        },
        {
          "key": "100.0-200.0",
          "from": 100.0,
          "to": 200.0,
          "doc_count": 2,
          "price_stats": {
            "count": 2,
            "min": 150.0,
            "max": 175.0,
            "avg": 162.5,
            "sum": 325.0
          }
        },
        {
          "key": "200.0-*",
          "from": 200.0,
          "doc_count": 3,
          "price_stats": {
            "count": 3,
            "min": 200.0,
            "max": 200.0,
            "avg": 200.0,
            "sum": 600.0
          }
        }
      ]
    }
  }
}
```

## 直方图字段（Histogram fields）

对直方图字段执行范围聚合时，会计算每个配置范围的计数总和。该过程不会在直方图字段值之间进行插值。因此，某个范围可能位于两个直方图值之间，此时该范围桶的 `doc_count` 为 `0`。

假设 `metrics_index` 存储了不同网络的预聚合延迟直方图数据，单位为毫秒。创建索引：

```bash
PUT metrics_index
{
  "mappings": {
    "properties": {
      "network": {
        "properties": {
          "name": {
            "type": "keyword"
          }
        }
      },
      "latency_histo": {
         "type": "histogram"
      }
    }
  }
}
```

写入文档 1：

```bash
PUT metrics_index/_doc/1?refresh
{
  "network.name" : "net-1",
  "latency_histo" : {
      "values" : [1, 3, 8, 12, 15],
      "counts" : [3, 7, 23, 12, 6]
   }
}
```

写入文档 2：

```bash
PUT metrics_index/_doc/2?refresh
{
  "network.name" : "net-2",
  "latency_histo" : {
      "values" : [1, 6, 8, 12, 14],
      "counts" : [8, 17, 8, 7, 6]
   }
}
```

范围聚合查询：

```bash
GET metrics_index/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "latency_ranges": {
      "range": {
        "field": "latency_histo",
        "ranges": [
          {"to": 2},
          {"from": 2, "to": 3},
          {"from": 3, "to": 10},
          {"from": 10}
        ]
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "latency_ranges": {
      "buckets": [
        {
          "key": "*-2.0",
          "to": 2.0,
          "doc_count": 11
        },
        {
          "key": "2.0-3.0",
          "from": 2.0,
          "to": 3.0,
          "doc_count": 0
        },
        {
          "key": "3.0-10.0",
          "from": 3.0,
          "to": 10.0,
          "doc_count": 55
        },
        {
          "key": "10.0-*",
          "from": 10.0,
          "doc_count": 31
        }
      ]
    }
  }
}
```

范围聚合会对每个范围基于直方图的 `values` 计算 `counts` 总和并返回。

:::warning 警告
范围聚合是桶聚合，它将文档划分到桶中，而不是像指标聚合那样计算字段指标。每个桶表示一组文档，可以在其上运行子聚合。而直方图字段是预聚合字段，表示单个字段内的多个值：数值桶以及每个桶对应的项 / 文档计数。范围聚合期望输入的是原始文档，而直方图字段提供的是摘要信息，二者输入预期不匹配，因此对直方图字段执行范围聚合时，结果仅限于每个桶的 `doc_count`，且不允许使用子聚合。
:::

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-range-aggregation.html)
