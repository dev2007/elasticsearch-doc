# 矩阵统计聚合（Matrix stats aggregation）

`matrix_stats` 聚合是一种数值聚合，用于计算一组文档字段的以下统计信息：

| 统计量 | 描述 |
|:--|:--|
| `count` | 参与计算的每个字段的样本数量 |
| `mean` | 每个字段的平均值 |
| `variance` | 每个字段的度量，表示样本相对于均值的离散程度 |
| `skewness` | 每个字段的度量，量化围绕均值的非对称分布 |
| `kurtosis` | 每个字段的度量，量化分布形状 |
| `covariance` | 一个矩阵，定量描述一个字段的变化如何与另一个字段相关联 |
| `correlation` | 将协方差矩阵缩放到 `-1` 到 `1`（含）范围，描述字段分布之间的关系 |

与其他指标聚合不同，`matrix_stats` 聚合**不支持脚本（scripting）**。

## 示例：计算 poverty 与 income 的关系

以下示例展示如何使用 matrix stats 描述 `income` 与 `poverty` 之间的关系：

```bash
GET /_search
{
  "aggs": {
    "statistics": {
      "matrix_stats": {
        "fields": [ "poverty", "income" ]
      }
    }
  }
}
```

返回示例：

```json
{
  ...
  "aggregations": {
    "statistics": {
      "doc_count": 50,
      "fields": [
        {
          "name": "income",
          "count": 50,
          "mean": 51985.1,
          "variance": 7.383377037755103E7,
          "skewness": 0.5595114003506483,
          "kurtosis": 2.5692365287787124,
          "covariance": {
            "income": 7.383377037755103E7,
            "poverty": -21093.65836734694
          },
          "correlation": {
            "income": 1.0,
            "poverty": -0.8352655256272504
          }
        },
        {
          "name": "poverty",
          "count": 50,
          "mean": 12.732000000000001,
          "variance": 8.637730612244896,
          "skewness": 0.4516049811903419,
          "kurtosis": 2.8615929677997767,
          "covariance": {
            "income": -21093.65836734694,
            "poverty": 8.637730612244896
          },
          "correlation": {
            "income": -0.8352655256272504,
            "poverty": 1.0
          }
        }
      ]
    }
  }
}
```

`doc_count` 字段表示参与统计计算的文档数量。

## 参数

- `fields`

  （必需，数组）定义用于计算统计信息的字段集合，例如 `["poverty", "income"]`。

- `mode`

  （可选，字符串）`matrix_stats` 聚合将每个文档字段视为一个独立样本。`mode` 参数控制当字段是数组或多值字段时，聚合应使用哪个数组值。可用值：

  | 值 | 描述 |
  |:--|:--|
  | `avg` | 默认值，使用所有值的平均值 |
  | `min` | 选择最低值 |
  | `max` | 选择最高值 |
  | `sum` | 使用所有值的总和 |
  | `median` | 使用所有值的中位数 |

  ```bash
  GET /_search
  {
    "aggs": {
      "statistics": {
        "matrix_stats": {
          "fields": [ "poverty", "income" ],
          "mode": "min"
        }
      }
    }
  }
  ```

- `missing`

  （可选，对象）定义缺失值的文档应如何处理。默认情况下缺失值的文档会被忽略，也可以通过添加 `fieldname : value` 映射，将缺失值视为某个指定值。

  ```bash
  GET /_search
  {
    "aggs": {
      "matrixstats": {
        "matrix_stats": {
          "fields": [ "poverty", "income" ],
          "missing": { "income": 50000 }
        }
      }
    }
  }
  ```

  缺少 `income` 字段值的文档将使用默认值 `50000`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-matrix-stats-aggregation.html)
