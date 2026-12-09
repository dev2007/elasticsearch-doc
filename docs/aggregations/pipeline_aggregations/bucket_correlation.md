# 桶相关性聚合（Bucket correlation aggregation）

`bucket_correlation` 兄弟管道聚合对配置的兄弟多桶聚合执行相关性函数。

## 参数

- `buckets_path`

  （必需，字符串）指向包含要关联的一组值的桶的路径。语法参见 `buckets_path` 语法。

- `function`

  （必需，对象）要执行的相关性函数。

  ### `function` 的属性

  - `count_correlation`

    （必需，对象）计算计数相关性的配置。该函数用于确定词条值与给定指标的相关性，因此需要满足：

    - `buckets_path` 必须指向 `_count` 指标；
    - 所有 `buckets_path` 计数值的总和必须小于等于 `indicator.doc_count`；
    - 使用该函数时，需要先进行初始计算以收集所需的指标值。

    ### `count_correlation` 的属性

    - `indicator`

      （必需，对象）用于与配置的 `buckets_path` 值关联的指标。

      ### `indicator` 的属性

      - `doc_count`

        （必需，整数）最初建立期望值的文档总数。必须大于等于 `buckets_path` 中所有值的总和，因为它是与词条值关联的原始数据超集。

      - `expectations`

        （必需，数组）用于与配置的 `buckets_path` 值关联的数字数组。其长度必须始终等于 `buckets_path` 返回的桶数。

      - `fractions`

        （可选，数组）计算平均值和方差时使用的占比数组。当预计算数据与 `buckets_path` 存在已知缺口时使用。如果提供，`fractions` 的长度必须等于 `expectations`。

## 语法

```json
{
  "bucket_correlation": {
    "buckets_path": "range_values>_count",
    "function": {
      "count_correlation": {
        "indicator": {
          "expectations": [...],
          "doc_count": 10000
        }
      }
    }
  }
}
```

- `buckets_path`：包含待关联值的桶。
- `function`：相关性函数定义。

## 示例

以下片段把 `version` 字段的各个词条与延迟指标相关联。未展示延迟指标值的预计算，它通过 percentiles 聚合完成。本例只使用 10 个百分位数：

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
              { "to": 0.0 },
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
        "bucket_correlation": {
          "bucket_correlation": {
            "buckets_path": "latency_ranges>_count",
            "function": {
              "count_correlation": {
                "indicator": {
                  "expectations": [0, 52.5, 165, 335, 555, 775, 1000, 1225, 1445, 1665, 1775],
                  "doc_count": 200
                }
              }
            }
          }
        }
      }
    }
  }
}
```

- 包含 range 聚合和桶相关性聚合的词条桶，两者共同计算词条值与延迟的相关性。
- 对 `latency` 字段的 range 聚合，范围参照延迟字段的百分位创建。
- 桶相关性聚合计算每个范围内词条值数量与先前计算的指标值之间的相关性。

响应（节选）：

```json
"aggregations": {
  "buckets": {
    "buckets": [
      {
        "key": "1.0",
        "doc_count": 100,
        "bucket_correlation": {
          "value": 0.8402398981360937
        }
      },
      {
        "key": "2.0",
        "doc_count": 100,
        "bucket_correlation": {
          "value": -0.5759855613334943
        }
      }
    ]
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-correlation-aggregation.html)
