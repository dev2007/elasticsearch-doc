# 箱线图聚合（Boxplot aggregation）

箱线图指标聚合用于计算从聚合文档中提取的数值的箱线图。这些值可以来自文档中的特定数值字段或 histogram 字段。

Boxplot 聚合返回绘制箱线图所需的关键信息：

- 最小值
- 最大值
- 中位数
- 第一四分位数，即第 25 百分位数
- 第三四分位数，即第 75 百分位数

## 语法（Syntax）

Boxplot 聚合单独来看如下所示：

```json
{
  "boxplot": {
    "field": "load_time"
  }
}
```

## 示例

计算 `load_time` 的箱线图，`field` 指定的 `load_time` 必须是数值字段：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_boxplot": {
      "boxplot": {
        "field": "load_time"
      }
    }
  }
}
```

响应示例：

```json
{
  ...
 "aggregations": {
    "load_time_boxplot": {
      "min": 0.0,
      "max": 990.0,
      "q1": 167.5,
      "q2": 445.0,
      "q3": 722.5,
      "lower": 0.0,
      "upper": 990.0
    }
  }
}
```

在此示例中，`lower` 和 `upper` 须线值等于 `min` 和 `max`。一般情况下，这些值是 `1.5 * IQR` 范围内最接近以下边界的值：

- `q1 - (1.5 * IQR)`
- `q3 + (1.5 * IQR)`

由于这是近似计算，返回值可能并不是数据中实际出现过的值，但应在合理误差范围内接近这些值。

Boxplot 聚合不直接返回离群点。可以通过以下方式判断是否存在离群点：`lower > min` 表示低值侧存在离群点，`upper < max` 表示高值侧存在离群点，然后可进一步查询这些离群点。

## 返回值说明

| 返回值 | 说明 |
|:--|:--|
| `min` | 最小值 |
| `max` | 最大值 |
| `q1` | 第一四分位数，第 25 百分位数 |
| `q2` | 第二四分位数，即中位数，第 50 百分位数 |
| `q3` | 第三四分位数，第 75 百分位数 |
| `lower` | 下须值，通常接近 `q1 - (1.5 * IQR)`，其中 `IQR = q3 - q1` |
| `upper` | 上须值，通常接近 `q3 + (1.5 * IQR)`，其中 `IQR = q3 - q1` |

## 脚本 / 运行时字段

如果需要对未直接索引的值计算箱线图，应创建运行时字段，并对该运行时字段执行 boxplot 聚合。例如，如果 `load_time` 以毫秒存储，但希望以秒为单位计算箱线图：

```bash
GET latency/_search
{
  "size": 0,
  "runtime_mappings": {
    "load_time.seconds": {
      "type": "long",
      "script": {
        "source": "emit(doc['load_time'].value / params.timeUnit)",
        "params": {
          "timeUnit": 1000
        }
      }
    }
  },
  "aggs": {
    "load_time_boxplot": {
      "boxplot": { "field": "load_time.seconds" }
    }
  }
}
```

## 箱线图值通常是近似值

Boxplot 指标使用的算法称为 **TDigest**，由 Ted Dunning 在 *Computing Accurate Quantiles using T-Digests* 中提出。与其他 percentile 聚合一样，Boxplot 聚合也是非确定性的，这意味着即使使用相同数据，也可能得到略微不同的结果。

## 参数

- `field`

  （必需，字符串）用于计算箱线图的字段，必须是数值字段。如果值未直接索引，应使用 `runtime_mappings` 创建运行时字段并在 `field` 中引用。

- `compression`

  （可选，整数）近似算法需要在内存使用和估算精度之间平衡，该平衡可通过 `compression` 参数控制。TDigest 使用多个 “nodes” 近似 percentile，nodes 越多精度越高但内存占用越大。`compression` 限制最大 node 数为 `20 * compression`。默认值为 `100`。一个 node 大约使用 32 字节内存，在最坏情况下（例如大量数据按排序顺序到达）默认设置会生成约 64KB 的 TDigest。实际数据通常更随机，因此内存占用通常更少。

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_boxplot": {
      "boxplot": {
        "field": "load_time",
        "compression": 200
      }
    }
  }
}
```

- `execution_hint`

  （可选，字符串）TDigest 的默认实现针对性能进行了优化，可扩展到数百万甚至数十亿样本值，并在某些情况下对数百万样本保持接近 1% 的相对误差。可以设置 `execution_hint` 为 `high_accuracy`，使用针对准确性优化的实现：某些情况下对数百万样本可达到接近 `0.01%` 的相对误差，但 percentile 查询耗时会增加到原来的 2 到 10 倍。

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_boxplot": {
      "boxplot": {
        "field": "load_time",
        "execution_hint": "high_accuracy"
      }
    }
  }
}
```

- `missing`

  （可选）定义如何处理缺少值的文档。默认情况下缺少值的文档会被忽略，也可以通过 `missing` 将它们视为具有某个指定值。

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "grade_boxplot": {
      "boxplot": {
        "field": "grade",
        "missing": 10
      }
    }
  }
}
```

`grade` 字段上没有值的文档将被视为具有值 `10`，与 `grade` 实际为 `10` 的文档落入相同处理逻辑中。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-boxplot-aggregation.html)
