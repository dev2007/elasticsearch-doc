# 最大值聚合（Max aggregation）

`max` 是一个单值指标聚合，用于跟踪并返回从聚合文档中提取出的数值中的最大值。

`min` 和 `max` 聚合基于数据的 `double` 表示进行计算。因此，当运行在绝对值大于 `2^53` 的 long 类型值上时，结果可能是近似值。

## 计算所有文档中的最大价格

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "max_price": {
      "max": {
        "field": "price"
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
    "max_price": {
      "value": 200.0
    }
  }
}
```

如响应所示，聚合名称（上例中的 `max_price`）也是从返回结果中检索该聚合结果的 key。

## 脚本 / 运行时字段

如果需要获取比单个字段更复杂的值的最大值，可对一个运行时字段运行聚合。

```bash
POST /sales/_search
{
  "size": 0,
  "runtime_mappings": {
    "price.adjusted": {
      "type": "double",
      "script": """
        double price = doc['price'].value;
        if (doc['promoted'].value) {
          price *= 0.8;
        }
        emit(price);
      """
    }
  },
  "aggs": {
    "max_price": {
      "max": {
        "field": "price.adjusted"
      }
    }
  }
}
```

该示例定义了一个 `price.adjusted` 运行时字段：读取 `price`，如果 `promoted` 为 true，则价格乘以 `0.8`，然后通过 `emit(price)` 输出；`max` 聚合再基于 `price.adjusted` 计算最大值。

## 缺失值（Missing value）

`missing` 参数定义缺少值的文档应如何被处理。默认情况下它们会被忽略，也可以将其视作具有某个值。

```bash
POST /sales/_search
{
  "aggs": {
    "grade_max": {
      "max": {
        "field": "grade",
        "missing": 10
      }
    }
  }
}
```

缺少 `grade` 字段值的文档将与具有值 `10` 的文档一起处理。

## 直方图字段（Histogram fields）

当 `max` 在 histogram 字段上计算时，聚合结果是 `values` 数组中所有元素的最大值。注意，histogram 的 `counts` 数组会被忽略。

例如，以下索引存储了不同网络的预聚合 latency histograms。创建索引：

```bash
PUT /metrics_index
{
  "mappings": {
    "properties": {
      "latency_histo": {
        "type": "histogram"
      }
    }
  }
}
```

写入文档 1：

```bash
PUT /metrics_index/_doc/1?refresh
{
  "network.name": "net-1",
  "latency_histo": {
    "values": [0.1, 0.2, 0.3, 0.4, 0.5],
    "counts": [3, 7, 23, 12, 6]
  }
}
```

写入文档 2：

```bash
PUT /metrics_index/_doc/2?refresh
{
  "network.name": "net-2",
  "latency_histo": {
    "values": [0.1, 0.2, 0.3, 0.4, 0.5],
    "counts": [8, 17, 8, 7, 6]
  }
}
```

计算最大 latency：

```bash
POST /metrics_index/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "max_latency": {
      "max": {
        "field": "latency_histo"
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "max_latency": {
      "value": 0.5
    }
  }
}
```

`max` 聚合会返回所有 histogram 字段中的最大值，本例为 `0.5`。

## 参数

- `field`

  （必需，字符串）指定要从中提取数值并计算最大值的字段，例如 `price`、`grade` 或 histogram 字段 `latency_histo`。

- `missing`

  （可选）定义缺少值的文档应如何处理。默认忽略缺值文档；指定一个值后，缺失文档按该值参与聚合，例如 `"missing": 10`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-max-aggregation.html)
