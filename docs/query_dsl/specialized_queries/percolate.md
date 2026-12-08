# Percolate 查询（Percolate query）

`percolate` 查询可用于匹配存储在索引中的查询。`percolate` 查询本身包含一份文档，该文档将被当作查询去与已存储的查询进行匹配。

本文档用一个索引 `my-index-000001` 同时存放 percolate 查询和文档。当注册的 percolate 查询数量很少时，这种设置可以正常工作；对于更繁重的使用场景，Elastic 建议把查询和文档存放在不同的索引中。

创建一个包含两个字段的索引：

- `message`：用于在被索引到临时索引之前预处理 `percolator` 查询中定义的文档。
- `query`：用于索引查询文档。它持有一个表示实际 Elasticsearch 查询的 JSON 对象。`query` 字段配置为 `percolator` 字段类型，该类型理解 Query DSL，并以这种方式存储查询，以便日后与 `percolate` 查询中定义的文档进行匹配。

## 创建索引

```bash
PUT /my-index-000001
{
  "mappings": {
    "properties": {
      "message": { "type": "text" },
      "query": { "type": "percolator" }
    }
  }
}
```

## 在 percolator 中注册查询

```bash
PUT /my-index-000001/_doc/1?refresh
{
  "query": {
    "match": {
      "message": "bonsai tree"
    }
  }
}
```

## 用文档匹配已注册的 percolator 查询

```bash
GET /my-index-000001/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "document": {
        "message": "A new bonsai tree in the office"
      }
    }
  }
}
```

响应：

```json
{
  "took": 13,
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
    "max_score": 0.26152915,
    "hits": [
      {
        "_index": "my-index-000001",
        "_id": "1",
        "_score": 0.26152915,
        "_source": {
          "query": {
            "match": {
              "message": "bonsai tree"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [0]
        }
      }
    ]
  }
}
```

id 为 `1` 的查询与该文档匹配。

`_percolator_document_slot` 字段指明哪个文档与该查询匹配，在同时 percolate 多个文档时非常有用。

## 参数

- `field`

  （必需，字符串）持有已索引查询的 `percolator` 类型字段。

- `name`

  （可选，字符串）当指定了多个 `percolate` 查询时，用作 `_percolator_document_slot` 字段的后缀。

- `document`

  （可选，对象）被 percolate 的文档的源内容。单文档内联 percolate 时必需。

- `documents`

  （可选，对象数组）与 `document` 类似，但通过 JSON 数组接受多个文档。多文档内联 percolate 时必需。

- `index`

  （可选，字符串）文档所在的索引。用于替代内联的 `document` 源。从已存储文档中获取源内容时必需。

- `id`

  （可选，字符串）要获取的文档的 id。从已存储文档中获取源内容时必需。

- `routing`

  （可选，字符串）获取待 percolate 文档时使用的路由值。

- `preference`

  （可选，字符串）获取待 percolate 文档时使用的偏好设置。

- `version`

  （可选，整数）待获取文档的预期版本号。

除了直接指定待 percolate 文档的源内容，也可以从已存储的文档中获取源内容。此时 `percolate` 查询会在内部执行一个 get 请求来抓取该文档，并可用 `index`、`id`、`routing`、`preference` 和 `version` 代替 `document` 参数。

示例章节中还涉及以下相关字段/参数：

- `message`

  （text 字段）在待 percolate 文档被索引到临时索引之前，用于预处理该文档的字段。

- `query`

  （percolator 字段）持有表示 Elasticsearch 查询的 JSON 对象。

- `_name`

  （字符串）在已存储的 percolator 子查询中使用，用于跟踪哪些子查询与被 percolate 的文档匹配。

- `highlight.fields`

  （对象）搜索时的高亮配置。与 `percolate` 一起使用时，高亮行为较为特殊。

- `query.extraction_result`

  （percolator 映射中的字段）在示例搜索中用于查找词项提取失败的 percolator 查询。

## 在过滤器上下文中使用 percolate

如果不需要评分，把 percolator 查询包装在 `bool` 查询的 `filter` 子句或 `constant_score` 查询中，可以获得更好的性能。

在索引时，会从 percolator 查询中提取词项，percolator 通常只需查看这些提取出的词项就能判断查询是否匹配。计算评分则需要反序列化每个匹配的查询，并对被 percolate 的文档执行该查询，这要昂贵得多。如果不需要计算评分，应把 `percolate` 查询包装在 `constant_score` 查询或 `bool` 查询的 `filter` 子句中。

```bash
GET /my-index-000001/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "percolate": {
          "field": "query",
          "document": {
            "message": "A new bonsai tree in the office"
          }
        }
      }
    }
  }
}
```

`percolate` 查询永远不会被查询缓存缓存。

## percolate 多个文档

`percolate` 查询可以让多个文档同时与索引中的 percolator 查询匹配。在一个请求中 percolate 多个文档可以提升性能，因为查询只需解析和匹配一次，而不是多次。

每个匹配的 percolator 查询都会返回 `_percolator_document_slot` 字段，指明哪些文档匹配了该 percolator 查询。其中的数字与 `percolate` 查询中 `documents` 数组里的槽位一一对应。

下面的请求中，`documents` 数组包含 4 个待同时 percolate 的文档：

```bash
GET /my-index-000001/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "documents": [
        { "message": "bonsai tree" },
        { "message": "new tree" },
        { "message": "the office" },
        { "message": "office tree" }
      ]
    }
  }
}
```

响应：

```json
{
  "took": 13,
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
    "max_score": 0.7093853,
    "hits": [
      {
        "_index": "my-index-000001",
        "_id": "1",
        "_score": 0.7093853,
        "_source": {
          "query": {
            "match": {
              "message": "bonsai tree"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [0, 1, 3]
        }
      }
    ]
  }
}
```

`_percolator_document_slot` 表明 `percolate` 查询中第一个、第二个和最后一个文档与该查询匹配。

## percolate 一个已有文档

要对刚写入索引的文档执行 percolate，可以使用 `percolate` 查询。根据索引请求的响应，可以拿到 `_id` 和其他元信息，立即对新写入的文档执行 percolate。

先索引待 percolate 的文档：

```bash
PUT /my-index-000001/_doc/2
{
  "message": "A new bonsai tree in the office"
}
```

索引响应：

```json
{
  "_index": "my-index-000001",
  "_id": "2",
  "_version": 1,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "result": "created",
  "_seq_no": 1,
  "_primary_term": 1
}
```

以索引响应为基础构造新的搜索请求，对已有文档执行 percolate：

```bash
GET /my-index-000001/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "index": "my-index-000001",
      "id": "2",
      "version": 1
    }
  }
}
```

`version` 是可选的，但在某些情况下很有用。它确保被 percolate 的文档正是刚刚写入的那个文档。如果写入之后文档发生了变更，搜索请求会因版本冲突错误而失败。

返回的搜索响应与上一个示例相同。

## Percolate 查询与高亮

`percolate` 查询在高亮方面有特殊的处理方式：查询命中项用于高亮 `percolate` 查询中提供的文档。普通高亮则是用搜索请求中的查询去高亮命中项。

保存一个查询：

```bash
PUT /my-index-000001/_doc/3?refresh
{
  "query": {
    "match": {
      "message": "brown fox"
    }
  }
}
```

再保存一个查询：

```bash
PUT /my-index-000001/_doc/4?refresh
{
  "query": {
    "match": {
      "message": "lazy dog"
    }
  }
}
```

执行带 `percolate` 查询且启用高亮的搜索请求：

```bash
GET /my-index-000001/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "document": {
        "message": "The quick brown fox jumps over the lazy dog"
      }
    }
  },
  "highlight": {
    "fields": {
      "message": {}
    }
  }
}
```

响应：

```json
{
  "took": 7,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.26152915,
    "hits": [
      {
        "_index": "my-index-000001",
        "_id": "3",
        "_score": 0.26152915,
        "_source": {
          "query": {
            "match": {
              "message": "brown fox"
            }
          }
        },
        "highlight": {
          "message": [
            "The quick <em>brown</em> <em>fox</em> jumps over the lazy dog"
          ]
        },
        "fields": {
          "_percolator_document_slot": [0]
        }
      },
      {
        "_index": "my-index-000001",
        "_id": "4",
        "_score": 0.26152915,
        "_source": {
          "query": {
            "match": {
              "message": "lazy dog"
            }
          }
        },
        "highlight": {
          "message": [
            "The quick brown fox jumps over the <em>lazy</em> <em>dog</em>"
          ]
        },
        "fields": {
          "_percolator_document_slot": [0]
        }
      }
    ]
  }
}
```

每个查询中的词项都在文档中被高亮显示。

也就是说，并非用搜索请求中的查询去高亮 percolator 命中项，而是由 percolator 查询去高亮 `percolate` 查询中定义的文档。

同时 percolate 多个文档时，高亮响应有所不同：

```bash
GET /my-index-000001/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "documents": [
        { "message": "bonsai tree" },
        { "message": "new tree" },
        { "message": "the office" },
        { "message": "office tree" }
      ]
    }
  },
  "highlight": {
    "fields": {
      "message": {}
    }
  }
}
```

响应：

```json
{
  "took": 13,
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
    "max_score": 0.7093853,
    "hits": [
      {
        "_index": "my-index-000001",
        "_id": "1",
        "_score": 0.7093853,
        "_source": {
          "query": {
            "match": {
              "message": "bonsai tree"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [0, 1, 3]
        },
        "highlight": {
          "0_message": [
            "<em>bonsai</em> <em>tree</em>"
          ],
          "3_message": [
            "office <em>tree</em>"
          ],
          "1_message": [
            "new <em>tree</em>"
          ]
        }
      }
    ]
  }
}
```

高亮字段名带有其所属文档的槽位编号前缀，以便区分每个高亮字段对应哪个文档。

## Percolator 查询中的命名查询

如果已存储的 percolator 查询是一个复杂查询，并且希望跟踪它的哪些子查询与被 percolate 的文档匹配，可以为子查询使用 `_name` 参数。此时响应中的每个命中项都会包含 `_percolator_document_slot` 和 `_percolator_document_slot_<slotNumber>_matched_queries` 字段，显示哪些子查询匹配了每个被 percolate 的文档。

```bash
PUT /my-index-000001/_doc/5?refresh
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "message": {
              "query": "Japanese art",
              "_name": "query1"
            }
          }
        },
        {
          "match": {
            "message": {
              "query": "Holand culture",
              "_name": "query2"
            }
          }
        }
      ]
    }
  }
}
```

```bash
GET /my-index-000001/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "documents": [
        { "message": "Japanse art" },
        { "message": "Holand culture" },
        { "message": "Japanese art and Holand culture" },
        { "message": "no-match" }
      ]
    }
  }
}
```

响应：

```json
{
  "took": 55,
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
    "max_score": 1.1181908,
    "hits": [
      {
        "_index": "my-index-000001",
        "_id": "5",
        "_score": 1.1181908,
        "_source": {
          "query": {
            "bool": {
              "should": [
                {
                  "match": {
                    "message": {
                      "query": "Japanese art",
                      "_name": "query1"
                    }
                  }
                },
                {
                  "match": {
                    "message": {
                      "query": "Holand culture",
                      "_name": "query2"
                    }
                  }
                }
              ]
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [0, 1, 2],
          "_percolator_document_slot_0_matched_queries": ["query1"],
          "_percolator_document_slot_1_matched_queries": ["query2"],
          "_percolator_document_slot_2_matched_queries": ["query1", "query2"]
        }
      }
    ]
  }
}
```

- 第一个文档只匹配第一个子查询。
- 第二个文档只匹配第二个子查询。
- 第三个文档同时匹配两个子查询。

## 指定多个 percolate 查询

单个搜索请求中可以指定多个 `percolate` 查询：

```bash
GET /my-index-000001/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "percolate": {
            "field": "query",
            "document": {
              "message": "bonsai tree"
            },
            "name": "query1"
          }
        },
        {
          "percolate": {
            "field": "query",
            "document": {
              "message": "tulip flower"
            },
            "name": "query2"
          }
        }
      ]
    }
  }
}
```

`name` 参数用于标识哪些 percolator 文档槽位属于哪个 `percolate` 查询。

`_percolator_document_slot` 字段名会加上 `_name` 参数指定值的后缀。如果未指定，则使用 `field` 参数的值，此时会产生歧义。

响应：

```json
{
  "took": 13,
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
    "max_score": 0.26152915,
    "hits": [
      {
        "_index": "my-index-000001",
        "_id": "1",
        "_score": 0.26152915,
        "_source": {
          "query": {
            "match": {
              "message": "bonsai tree"
            }
          }
        },
        "fields": {
          "_percolator_document_slot_query1": [0]
        }
      }
    ]
  }
}
```

`_percolator_document_slot_query1` 槽位字段表明匹配的槽位来自 `_name` 参数设为 `query1` 的那个 `percolate` 查询。

## 底层工作原理

当把一个文档写入配置了 `percolator` 字段类型映射的索引时，文档中查询部分会被解析为 Lucene 查询并存入 Lucene 索引。存储的是查询的二进制表示，同时查询的词项会被分析并存入一个已建立索引的字段。

搜索时，请求中指定的文档会被解析为 Lucene 文档，并存入一个内存中的临时 Lucene 索引。这个内存索引只需容纳这一个文档，并为此做了优化。随后，基于内存索引中的词项构造一个特殊的查询，根据候选 percolator 查询已索引的查询词项来筛选它们。这些查询再由内存索引求值，判断它们是否真正匹配。

筛选候选 percolator 查询匹配项是 `percolate` 查询执行过程中一项重要的性能优化，因为它可以显著减少内存索引需要求值的候选匹配数量。percolator 之所以能做到这一点，是因为在索引 percolator 查询时，会提取查询词项并与 percolator 查询一起建立索引。

遗憾的是，percolator 无法从所有查询中提取词项，例如 `wildcard` 或 `geo_shape` 查询。因此在某些情况下，percolator 无法进行筛选优化，例如：在布尔查询的必需子句中定义了不支持的查询，或者不支持的查询是 percolator 文档中唯一的查询。这些查询会被 percolator 标记，可以通过下面的搜索找到：

```bash
GET /_search
{
  "query": {
    "term": {
      "query.extraction_result": "failed"
    }
  }
}
```

上面的示例假设映射中存在一个 `percolator` 类型的 `query` 字段。

考虑到 percolation 的设计，与示例中使用单个索引相比，把 percolate 查询和被 percolate 的文档放在不同索引中通常更合理，好处包括：

- 由于 percolate 查询与被 percolate 文档包含的字段集合不同，使用两个独立索引可以让字段以更紧凑、更高效的方式存储。
- percolate 查询的扩展方式与其他查询不同，因此采用不同的索引配置（例如主分片数量）可能有助于提升 percolation 性能。

## 注意事项

- 使用量较大时，应把 percolate 查询与文档存放在不同索引中。
- 如果不需要评分，可用 `constant_score` 查询或 `bool` 查询的 `filter` 子句以获得更好性能。
- 计算评分开销更大，因为每个匹配的查询都必须反序列化并对被 percolate 的文档执行。
- `percolate` 查询永远不会被查询缓存缓存。
- percolate 已有文档时，`version` 是可选的，但有助于确保被 percolate 的文档正是刚写入的那个文档，否则可能发生版本冲突。
- 启用高亮时，是由 percolator 查询去高亮 `percolate` 查询中提供的文档，而不是高亮已存储的 percolator 查询命中项。
- 同时 percolate 多个文档并启用高亮时，高亮字段名带有文档槽位编号前缀。
- 在已存储 percolator 查询的子查询中使用 `_name`，可以查看哪些子查询匹配了每个被 percolate 的文档。
- 多个 `percolate` 查询应使用 `name`，以避免 `_percolator_document_slot` 字段名产生歧义。
- 词项提取是一项性能优化，但并非所有查询类型都支持提取。
- `wildcard` 和 `geo_shape` 等查询无法进行词项提取。
- 布尔必需子句中的不支持查询，或 percolator 文档中唯一的不支持查询，都会导致无法进行筛选优化。
- 可通过搜索 `query.extraction_result: failed` 找到提取失败的查询。
- 如果 `search.allow_expensive_queries` 设为 `false`，percolate 查询将不会执行。
- percolate 查询不遵循配置的自定义相似度，始终使用默认的 Lucene 相似度。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-percolate-query.html)
