# 直方图聚合（Histogram aggregation）

`histogram` 是一种多桶、基于值来源（values source）的聚合，可应用于从文档中提取的**数值**或**数值范围**。它会基于值动态构建固定大小的桶，即 interval。

例如，文档中有价格字段 `price`，可以配置 `interval: 50`，表示按 50 为一个价格区间分桶。执行聚合时，每个文档的 `price` 会被向下取整到最近的桶。比如价格 `32`、桶大小 `5`，会被归入 key 为 `30` 的桶。

桶 key 的取整公式：

```text
bucket_key = Math.floor((value - offset) / interval) * interval + offset
```

对于**范围值**，一个文档可能落入多个桶：

- 第一个桶由范围下界按同样规则计算；
- 最后一个桶由范围上界按同样规则计算；
- 该范围会计入中间所有桶，包括首尾两个桶。

`interval` 必须是正的十进制数；`offset` 必须是 `[0, interval)` 范围内的十进制数，即大于等于 0 且小于 `interval`。

## 示例

按 `price` 每 50 一个区间分桶：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "prices": {
      "histogram": {
        "field": "price",
        "interval": 50
      }
    }
  }
}
```

可能的响应：

```json
{
  "...": "...",
  "aggregations": {
    "prices": {
      "buckets": [
        {
          "key": 0.0,
          "doc_count": 1
        },
        {
          "key": 50.0,
          "doc_count": 1
        },
        {
          "key": 100.0,
          "doc_count": 0
        },
        {
          "key": 150.0,
          "doc_count": 2
        },
        {
          "key": 200.0,
          "doc_count": 3
        }
      ]
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要进行直方图分桶的字段。可以是数值字段、数值范围字段，也可以是直方图字段（histogram field）。

- `interval`

  （必需，整数）桶大小，必须是正的十进制数。

- `offset`

  （可选，整数）桶边界偏移量，必须是 `[0, interval)` 内的十进制数。默认桶从 0 开始，设置后会平移边界。

- `min_doc_count`

  （可选，整数）控制返回桶的最小文档数。默认会填充空桶；设置为 `1` 时只返回至少 1 个文档的桶。

- `extended_bounds`

  （可选，对象）强制直方图从指定 `min` 到 `max` 构建桶，即使没有文档。仅当 `min_doc_count` 为 `0` 时有意义。它不会过滤桶。

- `hard_bounds`

  （可选，对象）限制直方图返回的桶范围；超出范围的桶会被省略，即使结果中有文档落入这些桶。对开放式数据范围特别有用。

- `order`

  （可选，字符串 / 对象）控制桶排序。默认按 `key` 升序；支持与词条聚合相同的排序功能。

- `keyed`

  （可选，布尔值）设为 `true` 时，响应中的桶从数组改为以桶 key 为键的哈希。

- `missing`

  （可选）定义缺失值文档如何处理。默认忽略；可以设置成某个值，使缺失字段的文档落入对应桶。对直方图字段不支持。

## Interval

默认情况下，桶 key 从 0 开始，并按 `interval` 等间隔递增。例如 `interval: 10` 时，前三个桶为：

- `[0, 10)`
- `[10, 20)`
- `[20, 30)`

通过 `offset` 可以平移边界。例如：

- 10 个文档值在 `5` 到 `14` 之间；
- 使用 `interval: 10` 时，会得到两个桶，每个 5 个文档；
- 使用 `offset: 5` 后，只会得到一个桶 `[5, 15)`，包含全部 10 个文档。

## 最小文档数（Minimum document count）

上面的响应中，`[100, 150)` 范围内没有文档。默认情况下，直方图会用空桶填充区间中的空缺。

可以通过 `min_doc_count` 设置更高的最小文档数：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "prices": {
      "histogram": {
        "field": "price",
        "interval": 50,
        "min_doc_count": 1
      }
    }
  }
}
```

响应：

```json
{
  "...": "...",
  "aggregations": {
    "prices": {
      "buckets": [
        {
          "key": 0.0,
          "doc_count": 1
        },
        {
          "key": 50.0,
          "doc_count": 1
        },
        {
          "key": 150.0,
          "doc_count": 2
        },
        {
          "key": 200.0,
          "doc_count": 3
        }
      ]
    }
  }
}
```

默认情况下，直方图返回的桶范围由数据本身决定：最小桶由最小文档值决定，最大桶由最大文档值决定。请求空桶时，这在数据被过滤的情况下容易造成困惑。

例如，请求筛选 `0` 到 `500` 的价格，并用 `interval: 50` 分桶，同时设置 `min_doc_count: 0` 以返回所有空桶。如果所有产品价格都高于 `100`，返回的第一个桶会是 key 为 `100` 的桶，而不是 `0`。

## extended_bounds

`extended_bounds` 可以强制直方图从指定 `min` 开始构建桶，并持续到指定 `max`，即使这些桶中没有文档。

注意：

- `extended_bounds` 仅当 `min_doc_count` 为 `0` 时有意义；
- 如果 `min_doc_count > 0`，空桶不会被返回；
- `extended_bounds` 不是过滤条件；
- 如果 `extended_bounds.min` 高于文档中的值，文档仍会决定第一个桶；
- 如果 `extended_bounds.max` 低于文档中的值，文档仍会决定最后一个桶；
- 若要过滤桶，应将直方图聚合嵌套在带有合适 `from` / `to` 的范围过滤器聚合下。

示例：

```bash
POST /sales/_search?size=0
{
  "query": {
    "constant_score": {
      "filter": {
        "range": {
          "price": {
            "lte": "500"
          }
        }
      }
    }
  },
  "aggs": {
    "prices": {
      "histogram": {
        "field": "price",
        "interval": 50,
        "extended_bounds": {
          "min": 0,
          "max": 500
        }
      }
    }
  }
}
```

聚合范围字段时，桶基于返回文档中的值计算。因此响应中可能包含超出查询范围的桶。

例如：

- 查询查找大于 `100` 的值；
- 某文档的范围是 `50` 到 `150`；
- interval 为 `50`；

该文档会落入 3 个桶：`50`、`100`、`150`。

一般应将查询与聚合视为独立步骤：查询选择文档集合，聚合再对这些文档分桶，不考虑这些文档是如何被选中的。

## hard_bounds

`hard_bounds` 是 `extended_bounds` 的对应参数，用于限制直方图的桶范围。它特别适用于开放式数据范围，因为这类范围可能产生非常多的桶。

示例：

```bash
POST /sales/_search?size=0
{
  "query": {
    "constant_score": {
      "filter": {
        "range": {
          "price": {
            "lte": "500"
          }
        }
      }
    }
  },
  "aggs": {
    "prices": {
      "histogram": {
        "field": "price",
        "interval": 50,
        "hard_bounds": {
          "min": 100,
          "max": 200
        }
      }
    }
  }
}
```

此例中，虽然查询的范围到 `500`，直方图只会有两个桶：`100` 和 `150`。其他桶会被省略，即使结果中存在本应落入这些桶的文档。

## 排序（Order）

默认返回的桶按 `key` 升序排序。可以通过 `order` 设置控制排序行为，它支持与词条聚合相同的排序功能。

## 偏移量（Offset）

默认情况下，桶 key 从 0 开始，然后按 `interval` 等间隔递增。例如 `interval: 10` 时，前三个桶是 `[0, 10)`、`[10, 20)`、`[20, 30)`。

可以通过 `offset` 平移桶边界。例如，10 个文档的值在 `5` 到 `14` 之间，使用 `interval: 10` 会得到两个桶，每个 5 个文档；如果使用 `offset: 5`，则只有一个桶 `[5, 15)`，包含全部 10 个文档。

## 响应格式（Response format）

默认情况下，桶作为有序数组返回。也可以请求以哈希形式返回，按桶 key 作为键：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "prices": {
      "histogram": {
        "field": "price",
        "interval": 50,
        "keyed": true
      }
    }
  }
}
```

响应：

```json
{
  "...": "...",
  "aggregations": {
    "prices": {
      "buckets": {
        "0.0": {
          "key": 0.0,
          "doc_count": 1
        },
        "50.0": {
          "key": 50.0,
          "doc_count": 1
        },
        "100.0": {
          "key": 100.0,
          "doc_count": 0
        },
        "150.0": {
          "key": 150.0,
          "doc_count": 2
        },
        "200.0": {
          "key": 200.0,
          "doc_count": 3
        }
      }
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下，缺少字段值的文档会被忽略。也可以将其视为具有某个值。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "quantity": {
      "histogram": {
        "field": "quantity",
        "interval": 10,
        "missing": 0
      }
    }
  }
}
```

没有 `quantity` 字段值的文档会与 `quantity` 为 `0` 的文档落入同一个桶。

## 直方图字段（Histogram fields）

对直方图字段执行直方图聚合时，会按 interval 计算每个区间中的 count 总和。

假设索引中存储了不同网络的预聚合延迟直方图数据，单位为毫秒。创建索引：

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

索引文档 1：

```bash
PUT metrics_index/_doc/1?refresh
{
  "network.name": "net-1",
  "latency_histo": {
    "values": [1, 3, 8, 12, 15],
    "counts": [3, 7, 23, 12, 6]
  }
}
```

索引文档 2：

```bash
PUT metrics_index/_doc/2?refresh
{
  "network.name": "net-2",
  "latency_histo": {
    "values": [1, 6, 8, 12, 14],
    "counts": [8, 17, 8, 7, 6]
  }
}
```

对 `latency_histo` 执行直方图聚合：

```bash
POST metrics_index/_search?size=0
{
  "aggs": {
    "latency_buckets": {
      "histogram": {
        "field": "latency_histo",
        "interval": 5
      }
    }
  }
}
```

响应：

```json
{
  "...": "...",
  "aggregations": {
    "latency_buckets": {
      "buckets": [
        {
          "key": 0.0,
          "doc_count": 18
        },
        {
          "key": 5.0,
          "doc_count": 48
        },
        {
          "key": 10.0,
          "doc_count": 25
        },
        {
          "key": 15.0,
          "doc_count": 6
        }
      ]
    }
  }
}
```

直方图聚合会基于 `values` 计算每个 interval，并将对应的 `counts` 求和。

:::warning 警告
直方图聚合是桶聚合，它将文档划分到桶中，而不是像指标聚合那样计算字段指标。每个桶表示一组文档，可以在桶上运行子聚合。但直方图字段是预聚合字段，表示单个字段中的多个值：数值数据桶以及每个桶的计数。直方图聚合期望输入是原始文档，而直方图字段提供的是摘要信息。这种输入不匹配导致：对直方图字段执行直方图聚合时，结果只能得到每个桶的文档计数。因此，对直方图字段执行直方图聚合时，不允许子聚合，`missing` 参数也不支持。
:::

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-histogram-aggregation.html)
