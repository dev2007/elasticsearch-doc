# 反向嵌套聚合（Reverse nested aggregation）

`reverse_nested` 是一种特殊的单桶聚合，支持从嵌套文档回退到父文档进行聚合。它可以突破嵌套块结构，连接回更高层的嵌套结构或根文档，从而允许在 nested 聚合中嵌套那些不属于该嵌套对象的其他聚合。

`reverse_nested` 聚合必须定义在 `nested` 聚合内部。

## 选项（Options）

- `path`

  （可选，字符串）定义要回退连接到哪个嵌套对象字段。默认值为空，表示回退连接到根 / 主文档级别。`path` 不能包含指向位于该 `reverse_nested` 所在的 `nested` 聚合嵌套结构之外的嵌套对象字段的引用。

## 示例

假设有一个 ticket system 索引，包含 issues 和 comments。comments 作为嵌套文档内联在 issue 文档中。映射如下：

```bash
PUT /issues
{
  "mappings": {
    "properties": {
      "tags": {
        "type": "keyword"
      },
      "comments": {
        "type": "nested",
        "properties": {
          "username": {
            "type": "keyword"
          },
          "comment": {
            "type": "text"
          }
        }
      }
    }
  }
}
```

`comments` 是一个数组，保存 `issue` 对象下的嵌套文档。

以下聚合会返回有评论的 top commenters 的 `username`，并且对每个 top commenter，返回其评论过的 issues 的 top tags：

```bash
GET /issues/_search
{
  "query": {
    "match_all": {}
  },
  "aggs": {
    "comments": {
      "nested": {
        "path": "comments"
      },
      "aggs": {
        "top_usernames": {
          "terms": {
            "field": "comments.username"
          },
          "aggs": {
            "comment_to_issue": {
              "reverse_nested": {},
              "aggs": {
                "top_tags_per_comment": {
                  "terms": {
                    "field": "tags"
                  }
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

如上所示，`reverse_nested` 被放入一个 `nested` 聚合中，因为这是 DSL 中唯一可以使用 `reverse_nested` 聚合的位置。它的唯一目的是回退连接到嵌套结构中更高层的父文档。

该示例中的 `reverse_nested` 没有定义 `path`，因此它回退连接到根 / 主文档级别。通过 `path` 选项，如果在映射中定义了多层嵌套对象类型，`reverse_nested` 可以回退连接到不同层级。

可能的响应片段：

```json
{
  "aggregations": {
    "comments": {
      "doc_count": 1,
      "top_usernames": {
        "doc_count_error_upper_bound": 0,
        "sum_other_doc_count": 0,
        "buckets": [
          {
            "key": "username_1",
            "doc_count": 1,
            "comment_to_issue": {
              "doc_count": 1,
              "top_tags_per_comment": {
                "doc_count_error_upper_bound": 0,
                "sum_other_doc_count": 0,
                "buckets": [
                  {
                    "key": "tag_1",
                    "doc_count": 1
                  }
                  ...
                ]
              }
            }
          }
          ...
        ]
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-reverse-nested-aggregation.html)
