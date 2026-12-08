# Semantic 查询（Semantic query）

`semantic` 查询可以对存储在 `semantic_text` 字段中的数据执行语义搜索。

## 示例

### 基本语义查询

```bash
GET my-index-000001/_search
{
  "query": {
    "semantic": {
      "field": "inference_field",
      "query": "Best surfing places"
    }
  }
}
```

### 混合搜索：`semantic` 与词法 `match` 结合

```bash
POST my-index/_search
{
  "size": 3,
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "title": {
              "query": "mountain lake",
              "boost": 1
            }
          }
        },
        {
          "semantic": {
            "field": "title_semantic",
            "query": "mountain lake",
            "boost": 2
          }
        }
      ]
    }
  }
}
```

上面的示例把 `title` 字段匹配 `"mountain lake"` 的文档，与来自 `semantic_text` 字段 `title_semantic` 的语义搜索结果合并，对合并后的文档评分并返回前 3 条文档。

### 使用倒数排名融合（RRF）的语义查询

```bash
GET my-index/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        {
          "standard": {
            "query": {
              "term": {
                "text": "shoes"
              }
            }
          }
        },
        {
          "standard": {
            "query": {
              "semantic": {
                "field": "semantic_field",
                "query": "shoes"
              }
            }
          }
        }
      ],
      "rank_window_size": 50,
      "rank_constant": 20
    }
  }
}
```

`semantic_text` 也可以作为倒数排名融合的一部分，使相关结果的排序更容易。

## 参数

- `field`

  （必需，字符串）要执行查询的 `semantic_text` 字段。

- `query`

  （必需，字符串）要在该字段中搜索的查询文本。

## 说明

有关使用 `semantic_text` 和 `semantic` 查询执行语义搜索的更多背景，请参阅教程“使用 semantic_text 进行语义搜索”。

`semantic` 查询可以作为混合搜索的一部分，与词法查询结合使用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-semantic-query.html)
