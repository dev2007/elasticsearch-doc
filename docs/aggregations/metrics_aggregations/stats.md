# 统计聚合（Stats aggregation）

一种多值指标聚合，用于对从聚合文档中提取出的数值计算统计信息。

返回的统计信息包括：

- `min`
- `max`
- `sum`
- `count`
- `avg`

假设数据由表示学生考试成绩（0 到 100 之间）的文档组成。

## 基础用法

该聚合会计算所有文档中的成绩统计信息。聚合类型为 `stats`，`field` 设置指定要计算统计信息的数值字段。

```bash
POST /exams/_search?size=0
{
  "aggs": {
    "grades_stats": { "stats": { "field": "grade" } }
  }
}
```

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
      "sum": 150.0
    }
  }
}
```

聚合名称（上例中的 `grades_stats`）也作为从返回结果中检索该聚合结果的 key。

## 脚本 / 运行时字段

如果需要获取比单个字段更复杂的统计信息，应在运行时字段上运行该聚合。

```bash
POST /exams/_search
{
  "size": 0,
  "runtime_mappings": {
    "grade.weighted": {
      "type": "double",
      "script": """
        emit(doc['grade'].value * doc['weight'].value)
      """
    }
  },
  "aggs": {
    "grades_stats": {
      "stats": {
        "field": "grade.weighted"
      }
    }
  }
}
```

这里的 `script` 出现在 `runtime_mappings` 定义中，而非 `stats` 聚合自身的直接参数。这里通过脚本生成 `grade.weighted` 运行时字段，再对该字段执行 `stats` 聚合。

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下，缺少值的文档会被忽略；也可以将其视为具有某个值。

下例中，文档如果缺少 `grade` 字段，将被视为具有值 `0`，并与 `grade` 为 `0` 的文档落入相同的处理方式。

```bash
POST /exams/_search?size=0
{
  "aggs": {
    "grades_stats": {
      "stats": {
        "field": "grade",
        "missing": 0
      }
    }
  }
}
```

## 返回值

`stats` 聚合返回以下统计值：

```json
{
  "count": 2,
  "min": 50.0,
  "max": 100.0,
  "avg": 75.0,
  "sum": 150.0
}
```

| 返回值 | 说明 |
|:--|:--|
| `count` | 参与统计的值数量 |
| `min` | 最小值 |
| `max` | 最大值 |
| `avg` | 平均值 |
| `sum` | 总和 |

## 参数

- `field`

  （必需，字符串）指定要计算统计信息的数值字段，例如 `grade` 或运行时字段 `grade.weighted`。

- `missing`

  （可选）指定缺少字段值时应使用的数值。默认忽略缺值文档；设置后会将缺值文档视为具有该值，例如 `"missing": 0`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-stats-aggregation.html)
