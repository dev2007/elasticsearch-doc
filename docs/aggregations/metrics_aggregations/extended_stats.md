# 扩展统计聚合（Extended stats aggregation）

`extended_stats` 是一个**多值指标聚合**，用于计算从聚合文档中提取的数值的统计信息。

`extended_stats` 是 `stats` 聚合的扩展版本，额外增加了以下指标：

- `sum_of_squares`
- `variance`
- `std_deviation`
- `std_deviation_bounds`

假设数据由表示学生考试成绩（0 到 100）的文档组成。

## 基础用法

```bash
GET /exams/_search
{
  "size": 0,
  "aggs": {
    "grades_stats": {
      "extended_stats": {
        "field": "grade"
      }
    }
  }
}
```

上述聚合会计算所有文档中的成绩统计信息。聚合类型是 `extended_stats`，`field` 设置定义要计算统计信息的数值字段。聚合名称 `grades_stats` 也是从返回结果中检索该聚合结果的 key。

响应：

```json
{
  ...
  "aggregations": {
    "grades_stats": {
      "count": 2,
      "min": 50.0,
      "max": 100.0,
      "avg": 75.0,
      "sum": 150.0,
      "sum_of_squares": 12500.0,
      "variance": 625.0,
      "variance_population": 625.0,
      "variance_sampling": 1250.0,
      "std_deviation": 25.0,
      "std_deviation_population": 25.0,
      "std_deviation_sampling": 35.35533905932738,
      "std_deviation_bounds": {
        "upper": 125.0,
        "lower": 25.0,
        "upper_population": 125.0,
        "lower_population": 25.0,
        "upper_sampling": 145.71067811865476,
        "lower_sampling": 4.289321881345245
      }
    }
  }
}
```

`std_deviation` 和 `variance` 按 population metrics 计算，因此始终分别等同于 `std_deviation_population` 和 `variance_population`。

## 标准偏差边界（Standard Deviation Bounds）

默认情况下，`extended_stats` 指标会返回一个名为 `std_deviation_bounds` 的对象，表示均值上下两个标准差的区间。该区间可用于可视化数据的离散程度。

如果需要不同边界，例如三个标准差，可以在请求中设置 `sigma`：

```bash
GET /exams/_search
{
  "size": 0,
  "aggs": {
    "grades_stats": {
      "extended_stats": {
        "field": "grade",
        "sigma": 3
      }
    }
  }
}
```

`sigma` 控制显示均值上下多少个标准差，可以是任意非负 double，因此可以使用非整数值如 `1.5`。`sigma` 为 `0` 是有效的，但 `upper` 和 `lower` 都会返回平均值。`upper` 和 `lower` 按 population metrics 计算，因此始终分别等同于 `upper_population` 和 `lower_population`。

:::warning 正态性要求
标准偏差及其边界默认会显示，但并不适用于所有数据集。数据必须服从正态分布，这些指标才有意义。标准偏差背后的统计假设是数据呈正态分布；如果数据明显左偏或右偏，返回的值可能会产生误导。
:::

## 脚本 / 运行时字段

如果需要聚合未索引的值，可以使用运行时字段。例如，假设发现这些成绩对应的考试难度过高，希望进行“修正”：

```bash
GET /exams/_search
{
  "size": 0,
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
    "grades_stats": {
      "extended_stats": {
        "field": "grade.corrected"
      }
    }
  }
}
```

这里的 `script` 位于 `runtime_mappings.<runtime_field>.script` 中，并非 `extended_stats` 的直接参数。该示例创建了运行时字段 `grade.corrected`，类型为 `double`，`extended_stats.field` 使用该运行时字段。

## 缺失值（Missing value）

`missing` 参数定义缺少字段值的文档应如何处理。默认情况下会忽略它们，也可以将其视为具有某个值。

```bash
GET /exams/_search
{
  "size": 0,
  "aggs": {
    "grades_stats": {
      "extended_stats": {
        "field": "grade",
        "missing": 0
      }
    }
  }
}
```

缺少 `grade` 字段值的文档会被视为值为 `0`，与 `grade` 值为 `0` 的文档一起参与统计。

## 参数

- `field`

  （必需，字符串）指定用于计算统计信息的数值字段，例如 `grade` 或运行时字段 `grade.corrected`。

- `sigma`

  （可选，非负 double）控制 `std_deviation_bounds` 中均值上下显示多少个标准差。默认区间为上下两个标准差。可为任意非负 double，例如 `3`、`1.5`、`0`。

- `missing`

  （可选）指定缺少字段值时应使用的值。默认忽略缺值文档；设置后缺值文档按该值参与统计。示例为 `0`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-extendedstats-aggregation.html)
