# 将静态相关性信号纳入评分（Incorporating static relevance signals into the score）

许多领域都有已知与相关性相关的静态信号。例如 PageRank 和 URL 长度是 Web 搜索中常用的两个特征，用于独立于查询调整网页评分。

有两种主要查询可以把静态评分贡献与文本相关性（例如用 BM25 计算的相关性）结合：

- `script_score` 查询
- `rank_feature` 查询

例如设想有一个 `pagerank` 字段，希望与 BM25 评分结合，使最终评分为 `score = bm25_score + pagerank / (10 + pagerank)`。

## 使用 script_score 查询

```http
GET index/_search
{
  "query": {
    "script_score": {
      "query": {
        "match": { "body": "elasticsearch" }
      },
      "script": {
        "source": "_score * saturation(doc['pagerank'].value, 10)"
      }
    }
  }
}
```

> `pagerank` 必须映射为数值类型。

## 使用 rank_feature 查询

```http
GET _search
{
  "query": {
    "bool": {
      "must": {
        "match": { "body": "elasticsearch" }
      },
      "should": {
        "rank_feature": {
          "field": "pagerank",
          "saturation": {
            "pivot": 10
          }
        }
      }
    }
  }
}
```

> `pagerank` 必须映射为 `rank_feature` 字段。

## 权衡

两种选项的评分结果相似，但各有取舍：`script_score` 灵活性高，可以按你的偏好把文本相关性评分与静态信号组合。而 `rank_feature` 查询只提供有限的几种把静态信号纳入评分的方式。不过它依赖 `rank_feature` 和 `rank_features` 字段，这些字段以特殊方式索引值，让 `rank_feature` 查询可以跳过非竞争文档，更快获得查询的头部匹配。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/static-scoring-signals.html)
