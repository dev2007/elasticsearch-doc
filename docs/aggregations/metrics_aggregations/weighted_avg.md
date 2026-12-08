# 加权平均值聚合（Weighted avg aggregation）

`weighted_avg` 是一种单值指标聚合，用于计算从聚合文档中提取出的数值的加权平均值。这些值可以从文档中的指定数值字段中提取。

普通平均数中，每个数据点具有相同的“权重”，即对最终值贡献相等。加权平均数则不同：每个数据点的贡献由从文档中提取的权重决定。

公式为：

```text
∑(value * weight) / ∑(weight)
```

普通平均数可以看作一种加权平均数，其中每个值都有隐式的权重 `1`。

## 参数

- `value`

  （必需，对象）提供 values 的配置。

  - `value.field`

    （必需，字符串）提取 values 的字段。

  - `value.missing`

    （可选）字段完全缺失时使用的值。

- `weight`

  （必需，对象）提供 weights 的配置。

  - `weight.field`

    （必需，字符串）提取 weights 的字段。

  - `weight.missing`

    （可选）字段完全缺失时使用的权重。

- `format`

  （可选，字符串）数值响应格式化器。

## 示例

如果文档中有 `grade` 字段保存 0–100 的数值分数，`weight` 字段保存任意数值权重，可以使用以下请求计算加权平均分：

```bash
POST /exams/_search
{
  "size": 0,
  "aggs": {
    "weighted_grade": {
      "weighted_avg": {
        "value": {
          "field": "grade"
        },
        "weight": {
          "field": "weight"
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
    "weighted_grade": {
      "value": 70.0
    }
  }
}
```

虽然允许每个字段包含多个值，但只允许一个权重。如果聚合遇到包含多个权重的文档，例如 weight 字段是多值字段，则会中止搜索。遇到这种情况，应构建运行时字段，将这些值合并为单个权重。

这个单独的权重会独立应用于从 `value` 字段提取的每个值。

以下示例展示一个包含多个值的文档如何使用单个权重进行平均：

```bash
POST /exams/_doc?refresh
{
  "grade": [1, 2, 3],
  "weight": 2
}
```

```bash
POST /exams/_search
{
  "size": 0,
  "aggs": {
    "weighted_grade": {
      "weighted_avg": {
        "value": {
          "field": "grade"
        },
        "weight": {
          "field": "weight"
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
    "weighted_grade": {
      "value": 2.0
    }
  }
}
```

三个值 `1`、`2`、`3` 会作为独立值参与计算，并且每个值的权重都是 `2`：

```text
((1*2) + (2*2) + (3*2)) / (2+2+2) == 2
```

## 运行时字段

如果需要对与索引值不完全一致的值进行求和或加权，可以在运行时字段上运行聚合。

```bash
POST /exams/_doc?refresh
{
  "grade": 100,
  "weight": [2, 3]
}
```

```bash
POST /exams/_doc?refresh
{
  "grade": 80,
  "weight": 3
}
```

```bash
POST /exams/_search?filter_path=aggregations
{
  "size": 0,
  "runtime_mappings": {
    "weight.combined": {
      "type": "double",
      "script": """
        double s = 0;
        for (double w : doc['weight']) {
          s += w;
        }
        emit(s);
      """
    }
  },
  "aggs": {
    "weighted_grade": {
      "weighted_avg": {
        "value": {
          "script": "doc.grade.value + 1"
        },
        "weight": {
          "field": "weight.combined"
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
    "weighted_grade": {
      "value": 93.5
    }
  }
}
```

## 缺失值（Missing values）

默认情况下，如果文档的 `value` 字段或 `weight` 字段缺失或为 `null`，聚合会排除这些文档。可以使用 `missing` 参数为这些文档指定默认值。

```bash
POST /exams/_search
{
  "size": 0,
  "aggs": {
    "weighted_grade": {
      "weighted_avg": {
        "value": {
          "field": "grade",
          "missing": 2
        },
        "weight": {
          "field": "weight",
          "missing": 3
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-weight-avg-aggregation.html)
