# 混合精确搜索与词干提取（Mixing exact search with stemming）

构建搜索应用时，词干提取（stemming）通常是必需的，因为让对 skiing 的查询匹配包含 ski 或 skis 的文档是理想的。但如果用户想精确搜索 skiing 怎么办？典型做法是使用 multi-field，让相同内容以两种不同方式索引：

```http
PUT index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "english_exact": {
          "tokenizer": "standard",
          "filter": [
            "lowercase"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "body": {
        "type": "text",
        "analyzer": "english",
        "fields": {
          "exact": {
            "type": "text",
            "analyzer": "english_exact"
          }
        }
      }
    }
  }
}

PUT index/_doc/1
{
  "body": "Ski resort"
}

PUT index/_doc/2
{
  "body": "A pair of skis"
}

POST index/_refresh
```

在这种设置下，在 `body` 上搜索 ski 会返回两篇文档：

```http
GET index/_search
{
  "query": {
    "simple_query_string": {
      "fields": [ "body" ],
      "query": "ski"
    }
  }
}
```

另一方面，在 `body.exact` 上搜索 ski 只返回文档 1，因为 `body.exact` 的分析链不做词干提取：

```http
GET index/_search
{
  "query": {
    "simple_query_string": {
      "fields": [ "body.exact" ],
      "query": "ski"
    }
  }
}
```

这对最终用户来说不易暴露，因为需要判断用户是在找精确匹配还是非精确匹配，并据此重定向到相应字段。而且如果查询中只有一部分需要精确匹配，其余部分仍需考虑词干提取怎么办？

幸运的是，query_string 和 simple_query_string 查询有一个特性恰好解决这个问题：`quote_field_suffix`。它告诉 Elasticsearch 引号之间的词应重定向到不同字段，如下所示：

```http
GET index/_search
{
  "query": {
    "simple_query_string": {
      "fields": [ "body" ],
      "quote_field_suffix": ".exact",
      "query": "\"ski\""
    }
  }
}
```

响应：

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.8025915,
    "hits": [
      {
        "_index": "index",
        "_id": "1",
        "_score": 0.8025915,
        "_source": {
          "body": "Ski resort"
        }
      }
    ]
  }
}
```

上例中由于 ski 位于引号之间，因 `quote_field_suffix` 参数而在 `body.exact` 字段上搜索，所以只有文档 1 匹配。这允许用户随意混合精确搜索与词干搜索。

如果 `quote_field_suffix` 指定的字段不存在，搜索会回退到查询字符串的默认字段。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/mixing-exact-search-with-stemming.html)
