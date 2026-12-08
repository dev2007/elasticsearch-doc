# 最小值聚合（Min aggregation）

`min` 是一种单值指标聚合，用于跟踪并返回从聚合文档中提取出的数值中的最小值。

`min` 和 `max` 聚合基于数据的 `double` 表示形式运行。因此，当运行在绝对值大于 `2^53` 的 `long` 值上时，结果可能是近似值。

## 计算所有文档中的最低价格

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "min_price": { "min": { "field": "price" } }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "min_price": {
      "value": 10.0
    }
  }
}
```

聚合名称 `min_price` 也作为从返回结果中检索该聚合结果的 key。

## 脚本 / 运行时字段

如果需要对比单个字段更复杂的值求最小值，应在运行时字段上运行聚合。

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
    "min_price": {
      "min": { "field": "price.adjusted" }
    }
  }
}
```

该示例通过 `runtime_mappings` 定义了运行时字段 `price.adjusted`，`min` 聚合在该运行时字段上计算最小值。

## 缺失值（Missing value）

`missing` 参数定义缺少值的文档应如何被处理。默认情况下，这些文档会被忽略；也可以将它们视为具有某个值。

```bash
POST /sales/_search
{
  "aggs": {
    "grade_min": {
      "min": {
        "field": "grade",
        "missing": 10
      }
    }
  }
}
```

缺少 `grade` 字段值的文档将被视为具有值 `10`，与 `grade` 为 `10` 的文档落在同一处理逻辑中。

## 直方图字段（Histogram fields）

当 `min` 用于直方图字段时，聚合结果是 `values` 数组中所有元素的最小值。需要注意，`counts` 数组会被忽略。

例如，以下索引存储不同网络的预聚合直方图 latency 指标。创建索引：

```bash
PUT metrics_index
{
  "mappings": {
    "properties": {
      "latency_histo": { "type": "histogram" }
    }
  }
}
```

索引文档 1：

```bash
PUT metrics_index/_doc/1?refresh
{
  "network.name" : "net-1",
  "latency_histo" : {
      "values" : [0.1, 0.2, 0.3, 0.4, 0.5],
      "counts" : [3, 7, 23, 12, 6]
   }
}
```

索引文档 2：

```bash
PUT metrics_index/_doc/2?refresh
{
  "network.name" : "net-2",
  "latency_histo" : {
      "values" :  [0.1, 0.2, 0.3, 0.4, 0.5],
      "counts" : [8, 17, 8, 7, 6]
   }
}
```

执行最小值聚合：

```bash
POST /metrics_index/_search?size=0&filter_path=aggregations
{
  "aggs" : {
    "min_latency" : { "min" : { "field" : "latency_histo" } }
  }
}
```

响应：

```json
{
  "aggregations": {
    "min_latency": {
      "value": 0.1
    }
  }
}
```

`min` 聚合会返回所有直方图字段中的最小值。

## 参数

- `field`

  （必需，字符串）指定用于提取数值并计算最小值的字段，例如 `price`、`grade`、`latency_histo`。

- `missing`

  （可选）定义缺少字段值的文档如何处理。默认忽略；指定一个值后，缺值文档按该值参与聚合，例如 `"missing": 10`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-min-aggregation.html)
