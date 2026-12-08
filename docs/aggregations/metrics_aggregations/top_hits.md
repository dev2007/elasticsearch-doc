# 顶部命中聚合（Top hits aggregation）

`top_hits` 指标聚合器会跟踪被聚合的最相关文档。该聚合器设计用途是作为**子聚合器**使用，以便按桶聚合顶部匹配文档。

不推荐将 `top_hits` 用作顶层聚合。如果你想对搜索命中结果进行分组，应使用 `collapse` 参数。

`top_hits` 聚合器可以通过桶聚合器按某些字段有效地对结果集进行分组。一个或多个桶聚合器决定结果集按哪些属性进行切分。

## 选项（Options）

- `from`

  从想要获取的第一个结果开始的偏移量。

- `size`

  每个桶返回的最大顶部匹配命中数，默认返回前三个匹配命中。

- `sort`

  顶部匹配命中的排序方式，默认按照主查询的分数排序。

## 支持的单命中特性（Supported per hit features）

`top_hits` 聚合返回常规搜索命中，因此支持许多单命中特性：

- Highlighting（高亮）
- Explain
- Named queries（命名查询）
- Search fields
- Source filtering
- Stored fields
- Script fields
- Doc value fields
- Include versions
- Include Sequence Numbers and Primary Terms

如果只需要 `docvalue_fields`、`size` 和 `sort`，那么 **Top metrics** 可能是比 Top Hits Aggregation 更高效的选择。

`top_hits` 不支持 `rescore` 参数。Query rescoring 仅适用于搜索命中，不适用于聚合结果。要更改聚合使用的分数，可使用 `function_score` 或 `script_score` query。

## 示例

下面的示例按 `type` 对销售分组，并且每种类型显示最后一次销售。每次销售只在 `_source` 中包含 `date` 和 `price` 字段。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "top_tags": {
      "terms": {
        "field": "type",
        "size": 3
      },
      "aggs": {
        "top_sales_hits": {
          "top_hits": {
            "sort": [
              {
                "date": {
                  "order": "desc"
                }
              }
            ],
            "_source": {
              "includes": [ "date", "price" ]
            },
            "size": 1
          }
        }
      }
    }
  }
}
```

可能的响应：

```json
{
  ...
  "aggregations": {
    "top_tags": {
       "doc_count_error_upper_bound": 0,
       "sum_other_doc_count": 0,
       "buckets": [
          {
             "key": "hat",
             "doc_count": 3,
             "top_sales_hits": {
                "hits": {
                   "total" : {
                       "value": 3,
                       "relation": "eq"
                   },
                   "max_score": null,
                   "hits": [
                      {
                         "_index": "sales",
                         "_id": "AVnNBmauCQpcRyxw6ChK",
                         "_source": {
                            "date": "2015/03/01 00:00:00",
                            "price": 200
                         },
                         "sort": [
                            1425168000000
                         ],
                         "_score": null
                      }
                   ]
                }
             }
          },
          {
             "key": "t-shirt",
             "doc_count": 3,
             "top_sales_hits": {
                "hits": {
                   "total" : {
                       "value": 3,
                       "relation": "eq"
                   },
                   "max_score": null,
                   "hits": [
                      {
                         "_index": "sales",
                         "_id": "AVnNBmauCQpcRyxw6ChL",
                         "_source": {
                            "date": "2015/03/01 00:00:00",
                            "price": 175
                         },
                         "sort": [
                            1425168000000
                         ],
                         "_score": null
                      }
                   ]
                }
             }
          },
          {
             "key": "bag",
             "doc_count": 1,
             "top_sales_hits": {
                "hits": {
                   "total" : {
                       "value": 1,
                       "relation": "eq"
                   },
                   "max_score": null,
                   "hits": [
                      {
                         "_index": "sales",
                         "_id": "AVnNBmatCQpcRyxw6ChH",
                         "_source": {
                            "date": "2015/01/01 00:00:00",
                            "price": 150
                         },
                         "sort": [
                            1420070400000
                         ],
                         "_score": null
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

## 字段折叠（Field collapse）示例

字段折叠或结果分组是一种将结果集逻辑分组、并为每组返回顶部文档的特性。组的顺序由组中第一个文档的相关性决定。

在 Elasticsearch 中，这可以通过一个桶聚合器实现，该桶聚合器将 `top_hits` 聚合器包装为子聚合器。

在下面的示例中，搜索抓取的网页。每个网页存储 `body` 和该网页所属的 `domain`。通过对 `domain` 字段定义 `terms` 聚合，按域名将网页结果集分组。然后将 `top_hits` 聚合器定义为子聚合器，以便每个桶收集顶部匹配命中。

同时还定义了一个 `max` 聚合器，`terms` 聚合器的 `order` 功能使用它按桶内最相关文档的相关性顺序返回桶。

目前需要 `max` 或 `min` 聚合器来确保 `terms` 聚合器的桶按照每个域名最相关网页的分数排序。遗憾的是，`top_hits` 聚合器目前还不能用于 `terms` 聚合器的 `order` 选项。

```bash
POST /sales/_search
{
  "query": {
    "match": {
      "body": "elections"
    }
  },
  "aggs": {
    "top_sites": {
      "terms": {
        "field": "domain",
        "order": {
          "top_hit": "desc"
        }
      },
      "aggs": {
        "top_tags_hits": {
          "top_hits": {}
        },
        "top_hit" : {
          "max": {
            "script": {
              "source": "_score"
            }
          }
        }
      }
    }
  }
}
```

## 在 nested 或 reverse_nested 聚合器中使用

如果 `top_hits` 聚合器被包装在 `nested` 或 `reverse_nested` 聚合器中，则会返回 nested hits。

nested hits 在某种意义上是隐藏的 mini documents，它们是常规文档的一部分，并且在 mapping 中配置了 `nested` 字段类型。当 `top_hits` 被包装在 `nested` 或 `reverse_nested` 聚合器中时，它能够“取消隐藏”这些文档。

如果配置了 nested 类型，单个文档实际上会作为多个 Lucene 文档被索引，并且它们共享相同的 id。为了确定 nested hit 的身份，仅有 id 是不够的，因此 nested hits 还包含 nested identity。

nested identity 保存在 search hit 的 `_nested` 字段中，包括：

- nested hit 所属的数组字段
- nested hit 在该数组字段中的偏移量（从 0 开始）

Mapping 示例：

```bash
PUT /sales
{
  "mappings": {
    "properties": {
      "tags": { "type": "keyword" },
      "comments": {
        "type": "nested",
        "properties": {
          "username": { "type": "keyword" },
          "comment": { "type": "text" }
        }
      }
    }
  }
}
```

文档示例：

```bash
PUT /sales/_doc/1?refresh
{
  "tags": [ "car", "auto" ],
  "comments": [
    { "username": "baddriver007", "comment": "This car could have better brakes" },
    { "username": "dr_who", "comment": "Where's the autopilot? Can't find it" },
    { "username": "ilovemotorbikes", "comment": "This car has two extra wheels" }
  ]
}
```

nested top_hits 查询：

```bash
POST /sales/_search
{
  "query": {
    "term": { "tags": "car" }
  },
  "aggs": {
    "by_sale": {
      "nested": {
        "path": "comments"
      },
      "aggs": {
        "by_user": {
          "terms": {
            "field": "comments.username",
            "size": 1
          },
          "aggs": {
            "by_nested": {
              "top_hits": {}
            }
          }
        }
      }
    }
  }
}
```

包含 nested hit 的 top hits 响应片段，该 nested hit 位于 `comments` 数组字段的第一个 slot：

```json
{
  ...
  "aggregations": {
    "by_sale": {
      "by_user": {
        "buckets": [
          {
            "key": "baddriver007",
            "doc_count": 1,
            "by_nested": {
              "hits": {
                "total" : {
                   "value": 1,
                   "relation": "eq"
                },
                "max_score": 0.3616575,
                "hits": [
                  {
                    "_index": "sales",
                    "_id": "1",
                    "_nested": {
                      "field": "comments",
                      "offset": 0
                    },
                    "_score": 0.3616575,
                    "_source": {
                      "comment": "This car could have better brakes",
                      "username": "baddriver007"
                    }
                  }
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

- `_nested.field`：包含 nested hit 的数组字段名称。
- `_nested.offset`：nested hit 在包含数组中的位置，0 表示第一个 slot。
- `_source`：nested hit 的 source。

如果请求 `_source`，只返回 nested object 部分的 source，而不是整个文档的 source。此外，位于 `nested` 或 `reverse_nested` 聚合器中的 `top_hits` 聚合器可以访问 nested inner object 层级的 stored fields。

只有 nested hits 会有 `_nested` 字段；非 nested（常规）hits 不会有 `_nested` 字段。

如果 mapping 中定义了多层 nested object 类型，则 `_nested` 信息也可以是层级结构，用于表达两层或更深的 nested hits 的身份。例如下面的示例中，一个 nested hit 位于 `nested_child_field` 字段的第二个 slot 中的 `nested_grand_child_field` 字段的第一个 slot：

```json
...
"hits": {
 "total" : {
     "value": 2565,
     "relation": "eq"
 },
 "max_score": 1,
 "hits": [
   {
     "_index": "a",
     "_id": "1",
     "_score": 1,
     "_nested" : {
       "field" : "nested_child_field",
       "offset" : 1,
       "_nested" : {
         "field" : "nested_grand_child_field",
         "offset" : 0
       }
     }
     "_source": ...
   },
   ...
 ]
}
...
```

## 在管道聚合中使用

`top_hits` 可用于消费每个桶单个值的管道聚合，例如 `bucket_selector`，它按桶应用过滤，类似 SQL 中的 `HAVING` 子句。

这要求：

- `size` 设置为 `1`
- 指定正确的路径，将值传递给包装它的聚合器

该值可以是 `_source`、`_sort` 或 `_score`。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "top_tags": {
      "terms": {
        "field": "type",
        "size": 3
      },
      "aggs": {
        "top_sales_hits": {
          "top_hits": {
            "sort": [
              {
                "date": {
                  "order": "desc"
                }
              }
            ],
            "_source": {
              "includes": [ "date", "price" ]
            },
            "size": 1
          }
        },
        "having.top_salary": {
          "bucket_selector": {
            "buckets_path": {
              "tp": "top_sales_hits[_source.price]"
            },
            "script": "params.tp < 180"
          }
        }
      }
    }
  }
}
```

- `buckets_path` 使用 top hits 聚合名称 `top_sales_hits`。
- `top_sales_hits[_source.price]` 表示取 top hit 的 `_source.price` 作为聚合值。
- 其他选项包括 `top_sales_hits[_sort]`（按排序值过滤）和 `top_sales_hits[_score]`（按分数过滤）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-top-hits-aggregation.html)
