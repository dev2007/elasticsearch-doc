# 百分位聚合（Percentiles aggregation）

`percentiles` 是一个多值指标聚合，用于计算从聚合文档中提取的一个或多个数值的百分位数。这些值可以来自文档中的特定数值字段或 histogram 字段。

百分位表示某一比例观测值出现的位置。例如，第 95 百分位表示大于 95% 观测值的值。

百分位常用于发现异常值。在正态分布中，第 0.13 百分位和第 99.87 百分位代表距离均值三个标准差。落在三个标准差之外的数据通常被视为异常。

当检索一系列百分位时，它们可用于估计数据分布，并判断数据是否偏斜、双峰等。

假设数据是网站加载时间。对于管理员而言，平均加载时间和中位加载时间通常不太有用。最大值可能有趣，但很容易被单个慢响应扭曲。

## 基础示例

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time"
      }
    }
  }
}
```

字段 `load_time` 必须是数值字段。

默认情况下，`percentiles` 指标会生成一组百分位：

```text
[ 1, 5, 25, 50, 75, 95, 99 ]
```

响应：

```json
{
  "aggregations": {
    "load_time_outlier": {
      "values": {
        "1.0": 10.0,
        "5.0": 30.0,
        "25.0": 170.0,
        "50.0": 445.0,
        "75.0": 720.0,
        "95.0": 940.0,
        "99.0": 980.0
      }
    }
  }
}
```

聚合会为默认范围中的每个百分位返回计算值。如果假设响应时间以毫秒为单位，则可以看出网页通常在 10–720ms 内加载，但偶尔会飙升到 940–980ms。

管理员通常只关心异常值，也就是极端百分位。可以使用 `percents` 参数指定感兴趣的百分位，请求的百分位必须是 0–100 之间的值（包含 0 和 100）：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time",
        "percents": [95, 99, 99.9]
      }
    }
  }
}
```

## 键控响应（Keyed response）

默认情况下，`keyed` 标志为 `true`，它会为每个桶关联一个唯一的字符串 key，并将范围作为哈希返回，而不是数组。将 `keyed` 设置为 `false` 会禁用该行为：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time",
        "keyed": false
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "load_time_outlier": {
      "values": [
        {
          "key": 1.0,
          "value": 10.0
        },
        {
          "key": 5.0,
          "value": 30.0
        },
        {
          "key": 25.0,
          "value": 170.0
        },
        {
          "key": 50.0,
          "value": 445.0
        },
        {
          "key": 75.0,
          "value": 720.0
        },
        {
          "key": 95.0,
          "value": 940.0
        },
        {
          "key": 99.0,
          "value": 980.0
        }
      ]
    }
  }
}
```

## 脚本 / 运行时字段

如果需要对未索引的值运行聚合，请使用运行时字段。例如，如果加载时间以毫秒存储，但希望以秒为单位计算百分位：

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
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time.seconds"
      }
    }
  }
}
```

## 百分位通常是近似值

计算百分位有很多种算法。朴素实现会简单地将所有值存储在一个排序数组中。要找到第 50 百分位，只需找到：

```text
my_array[count(my_array) * 0.5]
```

显然，朴素实现无法扩展，因为排序数组会随着数据集中值的数量线性增长。为了在 Elasticsearch 集群中跨数十亿值计算百分位，Elasticsearch 使用**近似百分位**。

`percentile` 指标使用的算法称为 **TDigest**，由 Ted Dunning 在论文 *Computing Accurate Quantiles using T-Digests* 中提出。

使用该指标时，需要记住以下几点：

- 精度与 `q(1-q)` 成正比。这意味着极端百分位（例如 99%）比不那么极端的百分位（例如中位数）更准确。
- 对于较小的值集合，百分位高度准确；如果数据足够小，甚至可能是 100% 准确。
- 随着某个桶中值的数量增长，算法开始近似百分位。它实际上是在用精度换取内存节省。
- 不准确的程度很难一概而论，因为它取决于数据分布和被聚合的数据量。

均匀地分布下，相对误差会随收集值的数量和请求的百分位变化：极端百分位的精度更好。对于大量值，误差会减小，因为大数定律使值分布越来越均匀，t-digest 树可以更有效地总结它。对于更偏斜的分布，情况并非如此。

百分位聚合也是**非确定性的**。这意味着即使使用相同数据，也可能得到略微不同的结果。

## 压缩（Compression）

近似算法必须在内存使用和估算精度之间取得平衡，这可以通过 `compression` 参数控制：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time",
        "tdigest": {
          "compression": 200
        }
      }
    }
  }
}
```

`compression` 控制内存使用和近似误差。TDigest 算法使用多个 “nodes” 来近似百分位，节点越多准确度越高，但内存占用也越大，并且与数据量成比例。

`compression` 参数将最大节点数限制为：

```text
20 * compression
```

因此，增加 `compression` 值可以提高百分位精度，但代价是更多内存。较大的压缩值也会使算法变慢，因为底层树数据结构会变大，操作成本更高。默认 `compression` 值为 `100`。

一个 node 大约使用 32 bytes 内存。在最坏情况下，例如大量数据以有序方式进入，默认设置会产生大约 64KB 的 TDigest。实践中，数据通常更随机，因此 TDigest 使用的内存更少。

## 执行提示（Execution hint）

TDigest 的默认实现针对性能进行了优化，可扩展到数百万甚至数十亿样本值，同时在某些场景下仍能保持可接受的准确度水平，对于数百万样本，相对误差接近 1%。

可以通过将 `execution_hint` 参数设置为 `high_accuracy` 来使用针对准确度优化的实现：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time",
        "tdigest": {
          "execution_hint": "high_accuracy"
        }
      }
    }
  }
}
```

该选项以性能为代价优化 TDigest 的准确度。在某些情况下，数百万样本的相对误差接近 `0.01%`，但百分位查询耗时可能增加 2x–10x。

## HDR 直方图（HDR histogram）

HDR Histogram（High Dynamic Range Histogram）是一种替代实现。在计算延迟测量的百分位时，它可能比 t-digest 实现更快，但代价是更大的内存占用。

该实现维护一个固定的最坏情况百分比误差，该误差以有效数字位数指定。

例如，如果数据记录的值范围从 1 微秒到 1 小时（即 3,600,000,000 微秒），并且直方图设置为 3 位有效数字，则它将：

- 对最高 1 毫秒的值保持 1 微秒的值分辨率；
- 对最大跟踪值 1 小时保持 3.6 秒或更好的分辨率。

通过指定 `hdr` 参数来使用 HDR Histogram：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_outlier": {
      "percentiles": {
        "field": "load_time",
        "percents": [95, 99, 99.9],
        "hdr": {
          "number_of_significant_value_digits": 3
        }
      }
    }
  }
}
```

- `number_of_significant_value_digits` 以有效数字位数指定直方图的值分辨率。
- HDRHistogram 仅支持正值；如果传入负值，会报错。
- 如果值范围未知，不建议使用 HDRHistogram，因为这可能导致高内存使用。

## 缺失值（Missing value）

`missing` 参数定义应如何处理缺少值的文档。默认情况下，缺少值的文档会被忽略。也可以将其视为具有某个值。

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "grade_percentiles": {
      "percentiles": {
        "field": "grade",
        "missing": 10
      }
    }
  }
}
```

没有 `grade` 字段值的文档将与使用值 `10` 的文档落入同一桶中。

## 参数

- `field`

  （必需，字符串）要计算百分位的字段，必须是数值字段，也可以来自 histogram 字段。

- `percents`

  （可选，数组）指定要计算的百分位，范围 0–100（包含边界），默认 `[1, 5, 25, 50, 75, 95, 99]`。

- `keyed`

  （可选，布尔值）默认 `true`，响应中 `values` 为以百分位字符串为 key 的对象；设为 `false` 时为数组，每项包含 `key` 和 `value`。

- `missing`

  （可选）定义缺失值文档的处理方式，默认忽略；设置后缺失值文档会被视为具有该值。

- `tdigest.compression`

  （可选，整数）控制 TDigest 内存与精度，默认 `100`，最大节点数为 `20 * compression`。

- `tdigest.execution_hint`

  （可选，字符串）设置为 `high_accuracy` 时提高精度但降低性能。

- `hdr.number_of_significant_value_digits`

  （可选，整数）使用 HDR Histogram 时的有效数字位数，决定值分辨率。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-percentile-aggregation.html)
