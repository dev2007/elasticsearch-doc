# 平均值聚合（Avg aggregation）

`avg` 是一个单值指标聚合，用于计算从聚合文档中提取出的数值的平均值。这些值可以来自文档中的特定数值字段，也可以来自 histogram 字段。

## 基本用法

假设数据由表示学生考试成绩（0 到 100）的文档组成，可以使用以下请求计算平均成绩：

```bash
POST /exams/_search?size=0
{
  "aggs": {
    "avg_grade": { "avg": { "field": "grade" } }
  }
}
```

上述聚合会计算所有文档的平均成绩。聚合类型是 `avg`，`field` 设置指定要计算平均值的数值字段。

返回示例：

```json
{
  ...
  "aggregations": {
    "avg_grade": {
      "value": 75.0
    }
  }
}
```

聚合名称 `avg_grade` 同时也是从返回结果中检索该聚合结果的 key。

## 脚本 / 运行时字段用法

如果考试难度过高，需要应用成绩修正，可以平均一个运行时字段来得到修正后的平均值。

```bash
POST /exams/_search?size=0
{
  "runtime_mappings": {
    "grade.corrected": {
      "type": "double",
      "script": {
        "source": "emit(Math.min(100, doc['grade'].value * params.correction))",
        "params": {
          "correction": 1.2
        }
      }
    }
  },
  "aggs": {
    "avg_corrected_grade": {
      "avg": {
        "field": "grade.corrected"
      }
    }
  }
}
```

- `runtime_mappings` 定义了一个运行时字段 `grade.corrected`，类型为 `double`。
- `script.source` 将原始 `grade` 乘以 `params.correction`，并用 `Math.min(100, ...)` 将结果限制为最大 100。
- `avg` 聚合的 `field` 指向运行时字段 `grade.corrected`。

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少字段值的文档。默认情况下，缺少值的文档会被忽略；也可以将它们视为具有某个指定值。

```bash
POST /exams/_search?size=0
{
  "aggs": {
    "grade_avg": {
      "avg": {
        "field": "grade",
        "missing": 10
      }
    }
  }
}
```

`grade` 字段没有值的文档，会被视为具有值 `10` 的文档参与平均计算。

## 直方图字段（Histogram fields）

当在 histogram 字段上计算平均值时，聚合结果是对 `values` 数组中所有元素的加权平均值，权重来自相同位置的 `counts` 数组中的数值。

例如，以下索引存储了不同网络的延迟预聚合直方图：

```bash
PUT metrics_index/_doc/1
{
  "network.name" : "net-1",
  "latency_histo" : {
      "values" : [0.1, 0.2, 0.3, 0.4, 0.5],
      "counts" : [3, 7, 23, 12, 6]
   }
}
```

```bash
PUT metrics_index/_doc/2
{
  "network.name" : "net-2",
  "latency_histo" : {
      "values" :  [0.1, 0.2, 0.3, 0.4, 0.5],
      "counts" : [8, 17, 8, 7, 6]
   }
}
```

对该 histogram 字段执行 `avg` 聚合：

```bash
POST /metrics_index/_search?size=0
{
  "aggs": {
    "avg_latency":
      { "avg": { "field": "latency_histo" }
    }
  }
}
```

返回示例：

```json
{
  ...
  "aggregations": {
    "avg_latency": {
      "value": 0.29690721649
    }
  }
}
```

对于每个 histogram 字段，`avg` 聚合会将 `values` 数组中的每个数值乘以其在 `counts` 数组中对应的数量，然后基于所有这些直方图值计算平均值。

## 参数

- `field`

  （必需，字符串）指定要计算平均值的字段，可作用于数值字段或 histogram 字段，例如 `"field": "grade"`.

- `missing`

  （可选）指定缺少字段值时应使用的值。默认忽略缺少值的文档，例如 `"missing": 10`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-avg-aggregation.html)
