# 中位绝对偏差聚合（Median absolute deviation aggregation）

该单值聚合用于近似计算搜索结果的中位数绝对偏差（median absolute deviation）。

中位数绝对偏差是一种变异性（variability）度量。它是一种稳健统计量（robust statistic），适用于描述可能包含异常值、或可能不服从正态分布的数据。对于这类数据，它可能比标准差更具描述性。

其计算方式为：对每个数据点相对于整个样本中位数的偏差取中位数。即，对于随机变量 \(X\)：

```text
median(|median(X) - Xi|)
```

## 与标准差对比

- **标准差**：通常基于均值与平方偏差，容易受异常值影响。
- **中位数绝对偏差**：基于中位数与绝对偏差，对异常值更不敏感，更适合偏态或有异常值的数据。

## 示例：产品评分变异性

假设数据表示 1 到 5 星的产品评分。评分通常会被总结为平均值，这容易理解，但不能描述评分的变异性。估计中位数绝对偏差可以揭示评分之间差异有多大。

在本例中，一个产品的平均评分为 3 星。查看其评分的中位数绝对偏差，以判断评分差异程度。`rating` 必须是数值字段（numeric field）。

```bash
GET reviews/_search
{
  "size": 0,
  "aggs": {
    "review_average": {
      "avg": {
        "field": "rating"
      }
    },
    "review_variability": {
      "median_absolute_deviation": {
        "field": "rating"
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
    "review_average": {
      "value": 3.0
    },
    "review_variability": {
      "value": 2.0
    }
  }
}
```

结果为中位数绝对偏差 `2`，说明评分存在相当程度的变异性；评审者对该产品的看法可能差异较大。

## 近似计算

直接计算中位数绝对偏差的朴素实现会把整个样本保存在内存中，因此该聚合采用近似计算。

它使用 `TDigest` 数据结构来近似：

1. 样本中位数；
2. 各数据点相对样本中位数的偏差的中位数。

`compression` 参数控制 TDigest 分位数近似的资源占用与准确性之间的权衡，因此也控制该聚合对中位数绝对偏差近似的准确性：

- `compression` 越高，近似越准确，但内存占用越高。
- 默认值：`1000`
- 默认压缩级别下，该聚合通常会在精确结果的 `5%` 以内，但实际表现取决于样本数据。

```bash
GET reviews/_search
{
  "size": 0,
  "aggs": {
    "review_variability": {
      "median_absolute_deviation": {
        "field": "rating",
        "compression": 100
      }
    }
  }
}
```

## 脚本 / 运行时字段

上面的产品评分是 1 到 5 星。如果想将其改为 1 到 10 星，可以使用运行时字段。

```bash
GET reviews/_search?filter_path=aggregations
{
  "size": 0,
  "runtime_mappings": {
    "rating.out_of_ten": {
      "type": "long",
      "script": {
        "source": "emit(doc['rating'].value * params.scaleFactor)",
        "params": {
          "scaleFactor": 2
        }
      }
    }
  },
  "aggs": {
    "review_average": {
      "avg": {
        "field": "rating.out_of_ten"
      }
    },
    "review_variability": {
      "median_absolute_deviation": {
        "field": "rating.out_of_ten"
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "review_average": {
      "value": 6.0
    },
    "review_variability": {
      "value": 4.0
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认会忽略这些文档，也可以将它们视为具有某个指定值。

假设有些评审者非常喜欢该产品，以至于忘记给评分，可以给这些缺失评分的文档赋值 `5` 星：

```bash
GET reviews/_search
{
  "size": 0,
  "aggs": {
    "review_variability": {
      "median_absolute_deviation": {
        "field": "rating",
        "missing": 5
      }
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要计算中位数绝对偏差的字段，必须是数值字段。

- `compression`

  （可选，整数）控制 TDigest 近似的准确性与内存占用之间的权衡。默认值 `1000`，值越高越准确但内存占用越高。默认设置下通常接近精确结果，文档称通常在 `5%` 以内。

- `missing`

  （可选）定义缺少字段值的文档如何处理。默认忽略；也可指定一个值，将这些文档视为具有该值。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-median-absolute-deviation-aggregation.html)
