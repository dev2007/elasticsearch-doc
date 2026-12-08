# 求和聚合（Sum aggregation）

`sum` 是一个单值指标聚合，用于对从聚合文档中提取出的数值进行求和。这些值可以从指定的数值字段或直方图字段中提取。

假设数据由表示销售记录的文档组成，可以用下面的方式汇总所有帽子销售的价格：

```bash
POST /sales/_search?size=0
{
  "query": {
    "constant_score": {
      "filter": {
        "match": { "type": "hat" }
      }
    }
  },
  "aggs": {
    "hat_prices": { "sum": { "field": "price" } }
  }
}
```

结果示例：

```json
{
  ...
  "aggregations": {
    "hat_prices": {
      "value": 450.0
    }
  }
}
```

聚合名称（上例中的 `hat_prices`）也作为从返回结果中检索该聚合结果的 key。

## 脚本 / 运行时字段

如果需要获得比单个字段更复杂的求和结果，请在运行时字段上执行聚合。

```bash
POST /sales/_search?size=0
{
  "runtime_mappings": {
    "price.weighted": {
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
  "query": {
    "constant_score": {
      "filter": {
        "match": { "type": "hat" }
      }
    }
  },
  "aggs": {
    "hat_prices": {
      "sum": {
        "field": "price.weighted"
      }
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下，缺少该值的文档会被忽略；也可以将它们视为具有某个值。

例如，下面将没有 `price` 的帽子销售记录视为价格为 `100`：

```bash
POST /sales/_search?size=0
{
  "query": {
    "constant_score": {
      "filter": {
        "match": { "type": "hat" }
      }
    }
  },
  "aggs": {
    "hat_prices": {
      "sum": {
        "field": "price",
        "missing": 100
      }
    }
  }
}
```

## 直方图字段（Histogram fields）

当在直方图字段上计算 `sum` 时，聚合结果是：`values` 数组中的每个元素乘以 `counts` 数组中相同位置的数量后的总和。

例如，下面的索引存储了不同网络的预聚合直方图延迟指标：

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

```bash
POST /metrics_index/_search?size=0&filter_path=aggregations
{
  "aggs" : {
    "total_latency" : { "sum" : { "field" : "latency_histo" } }
  }
}
```

对于每个直方图字段，`sum` 聚合都会将 `values` 数组中的每个数字乘以其在 `counts` 数组中的对应数量。最终，它会将所有直方图中的所有值相加并返回结果：

```json
{
  "aggregations": {
    "total_latency": {
      "value": 28.8
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要进行求和的字段，可以是数值字段或直方图字段，例如 `price`、`latency_histo`。

- `missing`

  （可选）定义如何处理缺少值的文档。默认忽略缺值文档；也可以将它们视为具有某个值，例如 `"missing": 100`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-sum-aggregation.html)
