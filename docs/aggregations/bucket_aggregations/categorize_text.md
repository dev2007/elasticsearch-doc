# 文本分类聚合（Categorize text aggregation）

`categorize_text` 是一种多桶聚合，用于将半结构化文本分组到桶中。每个文本字段都会使用自定义 analyzer 重新分析，生成的 token 会被分类，从而创建具有相似格式文本值的桶。该聚合最适合用于机器生成的文本，例如系统日志。

只有前 **100 个**分析后的 token 会用于文本分类。

如果 JVM 分配了较大内存但仍收到该聚合的 circuit breaker 异常，可能说明正在分类的文本格式不适合分类。可考虑添加 `categorization_filters`，或在 `sampler`、`diversified sampler`、`random sampler` 下运行以探索创建的类别。

:::warning 版本兼容性
分类算法在 **8.3.0** 中完全改变。因此，该聚合无法在混合版本集群中工作：部分节点为 **8.3.0 或更高版本**，其他节点低于 **8.3.0** 时会报错。若遇到与此变化相关的错误，请将所有节点升级到相同版本。
:::

## 示例

### 基本使用

```bash
POST log-messages/_search?filter_path=aggregations
{
  "aggs": {
    "categories": {
      "categorize_text": {
        "field": "message"
      }
    }
  }
}
```

响应：

```json
{
  "aggregations" : {
    "categories" : {
      "buckets" : [
        {
          "doc_count" : 3,
          "key" : "Node shutting down",
          "regex" : ".*?Node.+?shutting.+?down.*?",
          "max_matching_length" : 49
        },
        {
          "doc_count" : 1,
          "key" : "Node starting up",
          "regex" : ".*?Node.+?starting.+?up.*?",
          "max_matching_length" : 47
        },
        {
          "doc_count" : 1,
          "key" : "User foo_325 logging on",
          "regex" : ".*?User.+?foo_325.+?logging.+?on.*?",
          "max_matching_length" : 52
        },
        {
          "doc_count" : 1,
          "key" : "User foo_864 logged off",
          "regex" : ".*?User.+?foo_864.+?logged.+?off.*?",
          "max_matching_length" : 52
        }
      ]
    }
  }
}
```

### 使用 categorization_filters

过滤器会应用于已分析的 token，过滤掉类似 `bar_123` 的 token。结果中 `foo_<number>` token 不再出现在类别结果中。

```bash
POST log-messages/_search?filter_path=aggregations
{
  "aggs": {
    "categories": {
      "categorize_text": {
        "field": "message",
        "categorization_filters": ["\\w+\\_\\d{3}"]
      }
    }
  }
}
```

响应：

```json
{
  "aggregations" : {
    "categories" : {
      "buckets" : [
        {
          "doc_count" : 3,
          "key" : "Node shutting down",
          "regex" : ".*?Node.+?shutting.+?down.*?",
          "max_matching_length" : 49
        },
        {
          "doc_count" : 1,
          "key" : "Node starting up",
          "regex" : ".*?Node.+?starting.+?up.*?",
          "max_matching_length" : 47
        },
        {
          "doc_count" : 1,
          "key" : "User logged off",
          "regex" : ".*?User.+?logged.+?off.*?",
          "max_matching_length" : 52
        },
        {
          "doc_count" : 1,
          "key" : "User logging on",
          "regex" : ".*?User.+?logging.+?on.*?",
          "max_matching_length" : 52
        }
      ]
    }
  }
}
```

### categorization_filters + similarity_threshold

默认 analyzer 使用 `ml_standard` tokenizer，类似 whitespace tokenizer，但会过滤掉可能被解释为十六进制数字的 token。默认 analyzer 还使用 `first_line_with_letters` character filter，因此只考虑多行消息中的第一行有意义内容。

对于已知高度可变的 token，例如格式化用户名、电子邮件等，可提供自定义 `categorization_filters` 以获得更好的类别。当输入数据较少、只有一个示例时，类别不会自然地将这些变量丢弃；这些过滤器也可以减少内存使用，因为类别中保存的 token 更少。

`similarity_threshold: 11` 表示只需要 11% 的 token 权重匹配，就会将消息加入已有类别，而不是创建新类别。结果类别非常宽泛，会合并日志组。通常 **11% 太低**，超过 **50%** 的设置通常更好。

```bash
POST log-messages/_search?filter_path=aggregations
{
  "aggs": {
    "categories": {
      "categorize_text": {
        "field": "message",
        "categorization_filters": ["\\w+\\_\\d{3}"],
        "similarity_threshold": 11
      }
    }
  }
}
```

响应：

```json
{
  "aggregations" : {
    "categories" : {
      "buckets" : [
        {
          "doc_count" : 4,
          "key" : "Node",
          "regex" : ".*?Node.*?",
          "max_matching_length" : 49
        },
        {
          "doc_count" : 2,
          "key" : "User",
          "regex" : ".*?User.*?",
          "max_matching_length" : 52
        }
      ]
    }
  }
}
```

### 作为子聚合，并带 top_hits 子聚合

该聚合既可以拥有子聚合，也可以自身作为子聚合。以下示例收集每日顶级类别，以及每个类别的一个样本文档。

```bash
POST log-messages/_search?filter_path=aggregations
{
  "aggs": {
    "daily": {
      "date_histogram": {
        "field": "time",
        "fixed_interval": "1d"
      },
      "aggs": {
        "categories": {
          "categorize_text": {
            "field": "message",
            "categorization_filters": ["\\w+\\_\\d{3}"]
          },
          "aggs": {
            "hit": {
              "top_hits": {
                "size": 1,
                "sort": [
                  "time"
                ],
                "_source": "message"
              }
            }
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
  "aggregations" : {
    "daily" : {
      "buckets" : [
        {
          "key_as_string" : "2016-02-07T00:00:00.000Z",
          "key" : 1454803200000,
          "doc_count" : 3,
          "categories" : {
            "buckets" : [
              {
                "doc_count" : 2,
                "key" : "Node shutting down",
                "regex" : ".*?Node.+?shutting.+?down.*?",
                "max_matching_length" : 49,
                "hit" : {
                  "hits" : {
                    "total" : {
                      "value" : 2,
                      "relation" : "eq"
                    },
                    "max_score" : null,
                    "hits" : [
                      {
                        "_index" : "log-messages",
                        "_id" : "1",
                        "_score" : null,
                        "_source" : {
                          "message" : "2016-02-07T00:00:00+0000 Node 3 shutting down"
                        },
                        "sort" : [
                          1454803260000
                        ]
                      }
                    ]
                  }
                }
              },
              {
                "doc_count" : 1,
                "key" : "Node starting up",
                "regex" : ".*?Node.+?starting.+?up.*?",
                "max_matching_length" : 47,
                "hit" : {
                  "hits" : {
                    "total" : {
                      "value" : 1,
                      "relation" : "eq"
                    },
                    "max_score" : null,
                    "hits" : [
                      {
                        "_index" : "log-messages",
                        "_id" : "2",
                        "_score" : null,
                        "_source" : {
                          "message" : "2016-02-07T00:00:00+0000 Node 5 starting up"
                        },
                        "sort" : [
                          1454803320000
                        ]
                      }
                    ]
                  }
                }
              }
            ]
          }
        },
        {
          "key_as_string" : "2016-02-08T00:00:00.000Z",
          "key" : 1454889600000,
          "doc_count" : 3,
          "categories" : {
            "buckets" : [
              {
                "doc_count" : 1,
                "key" : "Node shutting down",
                "regex" : ".*?Node.+?shutting.+?down.*?",
                "max_matching_length" : 49,
                "hit" : {
                  "hits" : {
                    "total" : {
                      "value" : 1,
                      "relation" : "eq"
                    },
                    "max_score" : null,
                    "hits" : [
                      {
                        "_index" : "log-messages",
                        "_id" : "4",
                        "_score" : null,
                        "_source" : {
                          "message" : "2016-02-08T00:00:00+0000 Node 5 shutting down"
                        },
                        "sort" : [
                          1454889660000
                        ]
                      }
                    ]
                  }
                }
              },
              {
                "doc_count" : 1,
                "key" : "User logged off",
                "regex" : ".*?User.+?logged.+?off.*?",
                "max_matching_length" : 52,
                "hit" : {
                  "hits" : {
                    "total" : {
                      "value" : 1,
                      "relation" : "eq"
                    },
                    "max_score" : null,
                    "hits" : [
                      {
                        "_index" : "log-messages",
                        "_id" : "6",
                        "_score" : null,
                        "_source" : {
                          "message" : "2016-02-08T00:00:00+0000 User foo_864 logged off"
                        },
                        "sort" : [
                          1454889840000
                        ]
                      }
                    ]
                  }
                }
              },
              {
                "doc_count" : 1,
                "key" : "User logging on",
                "regex" : ".*?User.+?logging.+?on.*?",
                "max_matching_length" : 52,
                "hit" : {
                  "hits" : {
                    "total" : {
                      "value" : 1,
                      "relation" : "eq"
                    },
                    "max_score" : null,
                    "hits" : [
                      {
                        "_index" : "log-messages",
                        "_id" : "5",
                        "_score" : null,
                        "_source" : {
                          "message" : "2016-02-08T00:00:00+0000 User foo_325 logging on"
                        },
                        "sort" : [
                          1454889720000
                        ]
                      }
                    ]
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要分类的半结构化文本字段，例如 `message`。

- `categorization_analyzer`

  （可选，对象或字符串）指定文本在分类前如何被分析和分词。语法类似 Analyze endpoint 中定义 analyzer。不能与 `categorization_filters` 同时使用。若为字符串，必须是内置 analyzer 或插件添加的 analyzer。若为对象，可包含 `char_filter`、`tokenizer`、`filter`。

  - `categorization_analyzer.char_filter`：可选，字符过滤器数组。默认不应用字符过滤器。若需要实现 `categorization_filters` 的效果但同时自定义 analyzer，需使用 `pattern_replace` 字符过滤器。
  - `categorization_analyzer.tokenizer`：若 `categorization_analyzer` 为对象则必填。机器学习提供 `ml_standard`，适合英文日志格式分类；也提供 `ml_classic`，与 6.2 之前旧版本行为一致。`ml_classic` 是 6.2 到 7.13 版本中的默认分类 tokenizer。
  - `categorization_analyzer.filter`：可选，token filter 数组。默认不应用 token filter。

- `categorization_filters`

  （可选，字符串数组）正则表达式数组，用于从分类字段值中过滤掉匹配序列，以微调分类，例如排除日志中的 SQL 语句。不能与 `categorization_analyzer` 同时使用。

- `similarity_threshold`

  （可选，整数，默认 `70`）文本被加入某个类别桶所需匹配的最小 token 权重百分比。范围 `1` 到 `100`。值越大，类别越窄；值越大也会增加内存使用。

- `min_doc_count`

  （可选，整数）桶返回到结果中所需的最小文档数。

- `shard_min_doc_count`

  （可选，整数）桶从分片返回并在合并前所需的最小文档数。

- `shard_size`

  （可选，整数）合并所有结果前，从每个分片返回的分桶数量。

- `size`

  （可选，整数，默认 `10`）返回的桶数量。

- `max_matched_tokens` / `max_unique_tokens`

  （可选，整数）当前无作用，仅为兼容原始 pre-8.3.0 实现而保留。

## 响应体

| 字段 | 类型 | 说明 |
|:--|:--|:--|
| `key` | 字符串 | 由 `categorization_analyzer` 提取的、对该类别中所有输入字段值都通用的 token。 |
| `doc_count` | 整数 | 匹配该类别的文档数。 |
| `max_matching_length` | 整数 | 应被视为属于该类别的消息最大长度。搜索该类别成员时应排除超过该长度的消息。 |
| `regex` | 字符串 | 可匹配该类别中所有输入字段值的正则表达式。不要将其作为搜索原始文档的主要方式，因为正则搜索很慢；应优先使用 `key` 中的 term 搜索。 |

## 限制

- 只有前 **100 个**分析后的 token 用于分类。
- 重新分析大型结果集会消耗大量时间和内存，应结合 **Async search** 使用。
- 可考虑将该聚合作为 `sampler` 或 `diversified sampler` 的子聚合，以提升速度并减少内存使用。
- `categorization_analyzer` 与 `categorization_filters` 不能同时使用。
- 若 `categorization_analyzer` 指定为对象，则 `tokenizer` 必填。
- `similarity_threshold` 越大类别越窄、内存占用越高；示例中 `11` 过低，通常大于 `50` 更合适。
- `regex` 不适合作为搜索原始文档的主要机制；`regex` 可能不会包含 `key` 中的每个 term，尤其是分类值中的 token 顺序不同时。
- 分类算法在 8.3.0 中完全改变，混合版本集群无法正常工作。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-categorize-text-aggregation.html)
