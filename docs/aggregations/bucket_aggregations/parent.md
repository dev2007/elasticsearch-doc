# 父文档聚合（Parent aggregation）

一种特殊的单桶聚合，用于选择具有指定类型的父文档，该类型由 [`join` 字段](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/parent-join.html)定义。

该聚合只有一个选项：

- `type`

  应选择的子类型（child type）。

例如，假设有一个包含 questions 和 answers 的索引。answer 类型在映射中定义了如下 `join` 字段：

```bash
PUT parent_example
{
  "mappings": {
    "properties": {
      "join": {
        "type": "join",
        "relations": {
          "question": "answer"
        }
      }
    }
  }
}
```

question 文档包含 tag 字段，answer 文档包含 owner 字段。借助 `parent` 聚合，可以在一个请求中将 owner 桶映射到 tag 桶，即使这两个字段存在于两种不同类型的文档中。

question 文档示例：

```bash
PUT parent_example/_doc/1
{
  "join": {
    "name": "question"
  },
  "body": "<p>I have Windows 2003 server and i bought a new Windows 2008 server...",
  "title": "Whats the best way to file transfer my site from server to a newer one?",
  "tags": [
    "windows-server-2003",
    "windows-server-2008",
    "file-transfer"
  ]
}
```

answer 文档示例：

```bash
PUT parent_example/_doc/2?routing=1
{
  "join": {
    "name": "answer",
    "parent": "1"
  },
  "owner": {
    "location": "Norfolk, United Kingdom",
    "display_name": "Sam",
    "id": 48
  },
  "body": "<p>Unfortunately you're pretty much limited to FTP...",
  "creation_date": "2009-05-04T13:45:37.030"
}
```

```bash
PUT parent_example/_doc/3?routing=1&refresh
{
  "join": {
    "name": "answer",
    "parent": "1"
  },
  "owner": {
    "location": "Norfolk, United Kingdom",
    "display_name": "Troll",
    "id": 49
  },
  "body": "Use Linux...",
  "creation_date": "2009-05-05T13:45:37.030"
}
```

可以构建以下请求将两者连接起来。`type` 指向名为 `answer` 的类型 / 映射。该示例返回顶层的 answer owners，并在每个 owner 下返回对应的顶层 question tags：

```bash
POST parent_example/_search?size=0
{
  "aggs": {
    "top-names": {
      "terms": {
        "field": "owner.display_name.keyword",
        "size": 10
      },
      "aggs": {
        "to-questions": {
          "parent": {
            "type": "answer"
          },
          "aggs": {
            "top-tags": {
              "terms": {
                "field": "tags.keyword",
                "size": 10
              }
            }
          }
        }
      }
    }
  }
}
```

- `top-names`：按 answer 文档中的 owner 名称分桶的 `terms` 聚合。
- `to-questions`：`parent` 聚合，参数 `"type": "answer"`。在每个 owner 桶内选择对应的父文档（即 question 文档）。
- `top-tags`：在选出的父文档（question）中按 tags 分桶的 `terms` 聚合。

可能的响应：

```json
{
  "took": 9,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 3,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "top-names": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "Sam",
          "doc_count": 1,
          "to-questions": {
            "doc_count": 1,
            "top-tags": {
              "doc_count_error_upper_bound": 0,
              "sum_other_doc_count": 0,
              "buckets": [
                {
                  "key": "file-transfer",
                  "doc_count": 1
                },
                {
                  "key": "windows-server-2003",
                  "doc_count": 1
                },
                {
                  "key": "windows-server-2008",
                  "doc_count": 1
                }
              ]
            }
          }
        },
        {
          "key": "Troll",
          "doc_count": 1,
          "to-questions": {
            "doc_count": 1,
            "top-tags": {
              "doc_count_error_upper_bound": 0,
              "sum_other_doc_count": 0,
              "buckets": [
                {
                  "key": "file-transfer",
                  "doc_count": 1
                },
                {
                  "key": "windows-server-2003",
                  "doc_count": 1
                },
                {
                  "key": "windows-server-2008",
                  "doc_count": 1
                }
              ]
            }
          }
        }
      ]
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-parent-aggregation.html)
