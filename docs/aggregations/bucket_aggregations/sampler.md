# 采样器聚合（Sampler aggregation）

一种过滤聚合，用于将任何子聚合的处理限制在得分最高的文档样本中。

示例用例：

- 将分析重点收紧到高相关性匹配，而不是潜在很长的低质量匹配尾部。
- 降低那些只需样本即可得到有用结果的聚合的运行成本，例如 `significant_terms`。

## 示例

对 StackOverflow 数据中热门词 `javascript` 或较稀有词 `kibana` 的查询会匹配很多文档，其中大多数并不包含 Kibana 一词。为了将 `significant_terms` 聚合聚焦在更可能匹配查询中最有趣部分的得分最高文档上，我们使用一个样本。

```bash
POST /stackoverflow/_search?size=0
{
  "query": {
    "query_string": {
      "query": "tags:kibana OR tags:javascript"
    }
  },
  "aggs": {
    "sample": {
      "sampler": {
        "shard_size": 200
      },
      "aggs": {
        "keywords": {
          "significant_terms": {
            "field": "tags",
            "exclude": [ "kibana", "javascript" ]
          }
        }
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
    "sample": {
      "doc_count": 200,
      "keywords": {
        "doc_count": 200,
        "bg_count": 650,
        "buckets": [
          {
            "key": "elasticsearch",
            "doc_count": 150,
            "score": 1.078125,
            "bg_count": 200
          },
          {
            "key": "logstash",
            "doc_count": 50,
            "score": 0.5625,
            "bg_count": 50
          }
        ]
      }
    }
  }
}
```

总共采样了 200 个文档。因此，执行嵌套的 `significant_terms` 聚合的成本是有限的，而不是无界的。

如果没有采样器聚合，请求查询会考虑完整的低质量匹配“长尾”，因此识别出的是意义较小的 term（如 `jquery` 和 `angular`），而不是聚焦于更有洞察力的 Kibana 相关 term。

```bash
POST /stackoverflow/_search?size=0
{
  "query": {
    "query_string": {
      "query": "tags:kibana OR tags:javascript"
    }
  },
  "aggs": {
    "low_quality_keywords": {
      "significant_terms": {
        "field": "tags",
        "size": 3,
        "exclude": [ "kibana", "javascript" ]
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
    "low_quality_keywords": {
      "doc_count": 600,
      "bg_count": 650,
      "buckets": [
        {
          "key": "angular",
          "doc_count": 200,
          "score": 0.02777,
          "bg_count": 200
        },
        {
          "key": "jquery",
          "doc_count": 200,
          "score": 0.02777,
          "bg_count": 200
        },
        {
          "key": "logstash",
          "doc_count": 50,
          "score": 0.0069,
          "bg_count": 50
        }
      ]
    }
  }
}
```

## shard_size

`shard_size` 参数限制在每个分片上处理的样本中收集多少个得分最高的文档。默认值为 `100`。

## 限制（Limitations）

### 不能嵌套在 breadth_first 聚合下

作为基于质量的过滤器，采样器聚合需要访问为每个文档生成的相关性得分。因此，它不能嵌套在 `terms` 聚合下，前提是 `terms` 聚合的 `collect_mode` 已从默认的 `depth_first` 模式切换为 `breadth_first`，因为 `breadth_first` 会丢弃得分。在这种情况下会抛出错误。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-sampler-aggregation.html)
