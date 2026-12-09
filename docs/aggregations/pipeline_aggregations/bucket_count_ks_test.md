# 桶计数 K-S 检验聚合（Bucket count K-S test correlation aggregation）

`bucket_count_ks_test` 兄弟管道聚合对提供的分布与配置的兄弟聚合中文档计数隐含的分布执行双样本 Kolmogorov–Smirnov 检验（下称「K-S 检验」）。

具体来说，对于某个指标，假设该指标的百分位区间已知或已由聚合计算得出，可以使用 range 聚合作为兄弟聚合，计算该指标的分布与其在某个文档子集上的限制分布之间的差异 p 值。

一个自然的使用场景：如果兄弟 range 聚合嵌套在 terms 聚合中，可以把指标的整体分布与其在每个词条上的限制分布进行比较。

## 参数

- `buckets_path`

  （必需，字符串）指向包含要关联的一组值的桶的路径。必须是 `_count` 路径。语法参见 `buckets_path` 语法。

- `alternative`

  （可选，列表）字符串值列表，指示要计算哪种 K-S 检验备择假设。有效值：`greater`、`less`、`two_sided`。该参数决定计算 K-S 检验时使用的 K-S 统计量。默认为所有可能的备择假设。

- `fractions`

  （可选，列表）双精度列表，指示用于与 `buckets_path` 结果比较的样本分布。典型用法是把每个桶的文档总体占比与兄弟聚合计数得出的各桶实际文档占比比较。默认假设总体文档均匀分布在这些桶上（例如指标的等百分位定义桶端点时）。

- `sampling_method`

  （可选，字符串）指示计算 K-S 检验时的采样方法。这是对返回值的采样——决定比较两个样本时使用的 CDF 点。默认 `upper_tail`（强调 CDF 点的上端）。可选值：`upper_tail`、`uniform`、`lower_tail`。

## 语法

```json
{
  "bucket_count_ks_test": {
    "buckets_path": "range_values>_count",
    "alternative": ["less", "greater", "two_sided"],
    "sampling_method": "upper_tail"
  }
}
```

- `buckets_path`：包含待检验值的桶。
- `alternative`：要计算的备择假设。
- `sampling_method`：K-S 统计量的采样方法。

## 示例

以下片段对 `version` 字段的各个词条针对均匀分布运行 `bucket_count_ks_test`。均匀分布反映延迟百分位桶（未展示：通过 percentiles 聚合预先计算延迟指标值）。本例只使用延迟的十分位数：

```http
POST correlate_latency/_search?size=0&filter_path=aggregations
{
  "aggs": {
    "buckets": {
      "terms": {
        "field": "version",
        "size": 2
      },
      "aggs": {
        "latency_ranges": {
          "range": {
            "field": "latency",
            "ranges": [
              { "to": 0 },
              { "from": 0, "to": 105 },
              { "from": 105, "to": 225 },
              { "from": 225, "to": 445 },
              { "from": 445, "to": 665 },
              { "from": 665, "to": 885 },
              { "from": 885, "to": 1115 },
              { "from": 1115, "to": 1335 },
              { "from": 1335, "to": 1555 },
              { "from": 1555, "to": 1775 },
              { "from": 1775 }
            ]
          }
        },
        "ks_test": {
          "bucket_count_ks_test": {
            "buckets_path": "latency_ranges>_count",
            "alternative": ["less", "greater", "two_sided"]
          }
        }
      }
    }
  }
}
```

- `buckets`：包含 range 聚合和 K-S 检验聚合的词条桶；两者共同计算词条值与延迟的相关性。
- `latency_ranges`：对 `latency` 字段的 range 聚合，范围参照延迟字段的百分位创建。
- `ks_test`：桶计数 K-S 检验聚合，检验桶计数是否与 `fractions`（均匀分布）来自同一分布。

响应（节选）：

```json
"aggregations": {
  "buckets": {
    "buckets": [
      {
        "key": "1.0",
        "doc_count": 100,
        "ks_test": {
          "less": 2.248673241788478E-4,
          "greater": 1.0,
          "two_sided": 5.791639181800257E-4
        }
      },
      {
        "key": "2.0",
        "doc_count": 100,
        "ks_test": {
          "less": 0.9642895789647244,
          "greater": 4.58718174664754E-9,
          "two_sided": 5.916656831139733E-9
        }
      }
    ]
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-count-ks-test-aggregation.html)
