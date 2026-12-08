# 显著文本聚合（Significant text aggregation）

`significant_text` 聚合用于返回一组自由文本词条中“有趣”或“不寻常”的出现情况。它类似于 `significant_terms` 聚合，但有以下区别：

- 专为 `text` 类型字段设计；
- 不需要 fielddata 或 doc-values；
- 会在查询时重新分析文本内容，因此可以过滤掉嘈杂文本中的重复片段，避免这些片段扭曲统计结果。

重新分析大型结果集会消耗大量时间和内存。建议将 `significant_text` 聚合作为 `sampler` 或 `diversified sampler` 聚合的子聚合，以将分析限制在一小部分高度匹配的文档中，例如 200 篇。这通常会提升速度、减少内存使用，并改善结果质量。

示例用例：

- 当用户搜索 "bird flu" 时建议 "H5N1"，帮助扩展查询；
- 为自动化新闻分类器建议与股票代码 `$ATI` 相关的关键词。

这些场景中选出的词并不是结果中最流行的词。最流行的词通常很无聊，例如 "and"、"of"、"the"、"we"、"I"、"they" 等。显著的词是那些在前景集合与背景集合之间 popularity 发生显著变化的词。

例如，如果 "H5N1" 在一个 1000 万文档的索引中只出现在 5 个文档里，却出现在用户搜索结果的 100 个文档中的 4 个里，这就是显著且可能高度相关的。`5/10000000` 与 `4/100` 是很大的频率差异。

## 基本用法（Basic use）

典型用例中：

- **前景集合（foreground set）**：某个查询的顶级匹配搜索结果；
- **背景集合（background set）**：这些结果来源的整个索引或多个索引，用于统计比较。

```bash
GET news/_search
{
  "query": {
    "match": { "content": "Bird flu" }
  },
  "aggregations": {
    "my_sample": {
      "sampler": {
        "shard_size": 100
      },
      "aggregations": {
        "keywords": {
          "significant_text": { "field": "content" }
        }
      }
    }
  }
}
```

响应：

```json
{
  "took": 9,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations" : {
      "my_sample": {
          "doc_count": 100,
          "keywords" : {
              "doc_count": 100,
              "buckets" : [
                  {
                      "key": "h5n1",
                      "doc_count": 4,
                      "score": 4.71235374214817,
                      "bg_count": 5
                  }
                  ...
              ]
          }
      }
  }
}
```

结果表明，`h5n1` 是与 bird flu 强相关的词之一。它在整个索引中只出现 5 次（见 `bg_count`），但其中 4 次出现在 100 篇 bird flu 搜索结果样本中。这表明它是一个显著词，用户可能会将其加入搜索。

## 用 filter_duplicate_text 处理嘈杂数据

自由文本字段通常混合了原始内容和机械复制文本，例如复制粘贴的作者简介、邮件回复链、转发、样板化的页眉 / 页脚、页面导航菜单、侧边栏新闻链接、版权声明、标准免责声明、地址信息。

现实数据中，这些重复文本片段往往会大量出现在 `significant_text` 结果中，除非它们被过滤掉。索引时过滤近似重复文本很困难，但可以在查询时使用 `filter_duplicate_text` 设置进行清理。

下面是使用 Signal media 数据集（100 万篇新闻文章）搜索 `elasticsearch` 时，未过滤的 `significant_text` 结果片段：

```json
{
  ...
  "aggregations": {
    "sample": {
      "doc_count": 35,
      "keywords": {
        "doc_count": 35,
        "buckets": [
          {
            "key": "elasticsearch",
            "doc_count": 35,
            "score": 28570.428571428572,
            "bg_count": 35
          },
          ...
          {
            "key": "currensee",
            "doc_count": 8,
            "score": 6530.383673469388,
            "bg_count": 8
          },
          ...
          {
            "key": "pozmantier",
            "doc_count": 4,
            "score": 3265.191836734694,
            "bg_count": 4
          },
          ...
        ]
      }
    }
  }
}
```

这些未清理的文档产生了一些奇怪的词，表面上与 `elasticsearch` 相关，例如 `pozmantier`。

可以通过以下查询进一步查看这些文档为何相关：

```bash
GET news/_search
{
  "query": {
    "simple_query_string": {
      "query": "+elasticsearch  +pozmantier"
    }
  },
  "_source": [
    "title",
    "source"
  ],
  "highlight": {
    "fields": {
      "content": {}
    }
  }
}
```

响应：

```json
{
  ...
  "hits": {
    "hits": [
      {
        ...
        "_source": {
          "source": "Presentation Master",
          "title": "T.E.N. Announces Nominees for the 2015 ISE® North America Awards"
        },
        "highlight": {
          "content": [
            "City of San Diego Mike <em>Pozmantier</em>, Program Manager, Cyber Security Division, Department of",
            " Janus, Janus <em>ElasticSearch</em> Security Visualization Engine "
          ]
        }
      },
      {
        ...
        "_source": {
          "source": "RCL Advisors",
          "title": "T.E.N. Announces Nominees for the 2015 ISE(R) North America Awards"
        },
        "highlight": {
          "content": [
            "Mike <em>Pozmantier</em>, Program Manager, Cyber Security Division, Department of Homeland Security S&T",
            "Janus, Janus <em>ElasticSearch</em> Security Visualization Engine"
          ]
        }
      },
      ...
    ]
  }
}
```

结果表明，Mike Pozmantier 是评委之一，而 Elasticsearch 是众多被评审项目之一。这是一篇较长的新闻稿，被多家新闻网站复制粘贴，因此其中罕见的名字、数字或拼写错误会与查询词产生统计相关性。

通常，相似文档排名也相似。因此，在检查顶级匹配文档流时，`significant_text` 聚合可以应用过滤器，移除已经在之前见过的任意 6 个或更多 token 的序列。

开启 `filter_duplicate_text` 后，同一查询如下：

```bash
GET news/_search
{
  "query": {
    "match": {
      "content": "elasticsearch"
    }
  },
  "aggs": {
    "sample": {
      "sampler": {
        "shard_size": 100
      },
      "aggs": {
        "keywords": {
          "significant_text": {
            "field": "content",
            "filter_duplicate_text": true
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
      "doc_count": 35,
      "keywords": {
        "doc_count": 35,
        "buckets": [
          {
            "key": "elasticsearch",
            "doc_count": 22,
            "score": 11288.001166180758,
            "bg_count": 35
          },
          {
            "key": "logstash",
            "doc_count": 3,
            "score": 1836.648979591837,
            "bg_count": 4
          },
          {
            "key": "kibana",
            "doc_count": 3,
            "score": 1469.3020408163263,
            "bg_count": 5
          }
        ]
      }
    }
  }
}
```

去重后的结果质量明显更高。`Pozmantier` 先生以及其他因为复制粘贴或机械重复造成的一次性关联不再出现在聚合结果中。

如果重复或近似重复内容可以通过某个单值索引字段识别，例如文章标题文本的 hash，或 `original_press_release_url` 字段，那么使用父级 `diversified sampler` 聚合基于该单键从样本集中剔除这些文档会更高效。馈送给 `significant_text` 聚合的重复内容越少，性能越好。

## 显著性分数是如何计算的？

返回的 score 主要用于对建议进行合理排序，并不是供最终用户直接理解的数字。score 来源于前景和背景集合中的文档频率。简要来说，如果一个词在子集和背景中出现频率有明显差异，则该词被认为是显著的。词的排序方式可以配置，详见参数部分。

## 使用“像这个但不包括这个”模式

可以先搜索结构化字段，例如 `category:adultMovie`，然后对文本字段 `movie_description` 使用 `significant_text` 聚合。拿到建议词后，再搜索所有**未**标记为 `category:adultMovie` 但包含这些关键词的电影。这样可以得到一个按相关性排序的错误分类电影列表，可进行重新分类，或至少从 `familyFriendly` 类别中移除。

每个词的显著性 score 也可以作为有用的 boost 设置来排序匹配结果。在使用这些关键词的 `terms` 查询中，`minimum_should_match` 设置可用于控制 precision / recall 平衡：设置较高时结果数量较少但文档中集中包含很多关键词；设置为 `"1"` 时结果更全面，包含任意关键词的文档都会返回。

## 限制（Limitations）

### 不支持子聚合

`significant_text` 聚合有意不支持添加子聚合，原因包括：会带来高内存成本、通常不是有用功能、有替代方案。候选词数量通常非常大，并且在最终结果返回前会被大量裁剪，支持子聚合会产生额外 churn 且低效。

替代方案：先取 `significant_text` 请求返回的、已经大幅裁剪的结果集，然后用 `terms` 聚合配合 `include` 子句和子聚合发起后续查询，对选定关键词做进一步分析。

### 不支持嵌套对象

`significant_text` 聚合目前不能用于嵌套对象中的文本字段，因为它处理的是文档 JSON source。当根据匹配的 Lucene docID 从存储的 JSON 中匹配嵌套文档时，该能力效率很低。

### 近似计数

结果中返回的“包含某词的文档数”是通过累加每个分片返回的样本得到的，因此可能偏低（如果某些分片没有在其 top sample 中提供该词的数字）或偏高（在考虑背景频率时可能计入已删除文档中的出现次数）。这是一种权衡：选择快速性能，代价是通常较小的不准确性。`size` 和 `shard_size` 设置可用于控制准确性水平。

## 参数（Parameters）

### 显著性启发式（Significance heuristics）

该聚合支持与 `significant_terms` 聚合相同的评分启发式，例如 `JLH`、`mutual_information`、`gnd`、`chi_square` 等。这些启发式影响词的排序方式。

### size 与 shard_size

`size` 参数用于定义最终返回多少个 term 桶。默认情况下，协调节点会请求每个分片提供自己的 top term 桶，所有分片响应后协调节点会将结果归并为最终列表返回给客户端。

如果唯一词数量大于 `size`，返回列表可能略有偏差且不准确：term counts 可能略不准确，本应进入 top `size` 桶的词可能没有被返回。为提高准确性，默认会从每个分片请求多个候选词，数量为：

```text
2 * (size * 1.5 + 10)
```

可以通过 `shard_size` 手动控制每个分片产生的候选词数量。低频词在合并所有结果后可能变得非常有趣，因此当 `shard_size` 设置为明显高于 `size` 的值时可能产生更高质量结果，但更大的候选词列表会增加网络流量和内存使用。

如果 `shard_size` 设置为 `-1`（默认值），Elasticsearch 会根据分片数量和 `size` 参数自动估算。`shard_size` 不能小于 `size`，如果设置得更小，Elasticsearch 会将其重置为等于 `size`。

### 最小文档数（Minimum document count）

`min_doc_count` 可用于只返回匹配超过配置命中数的词，默认值为 `3`。

得分高的词会先在分片级别收集，然后在第二步中与其他分片收集到的词合并。但分片没有全局 term frequency 信息，某个词是否加入候选列表取决于该分片使用本地 shard frequency 计算出的 score，而不是该词的全局频率。`min_doc_count` 条件只在合并所有分片的本地 term statistics 后应用，这可能导致许多全局高频词在最终结果中缺失。为避免这种情况，可以增加 `shard_size`，但这会增加内存消耗和网络流量。

通常不建议将 `min_doc_count` 设置为 `1`，因为这容易返回拼写错误或其他奇怪的偶然词。默认值 `3` 用于提供最低程度的证据权重。

### shard_min_doc_count

`shard_min_doc_count` 参数调节分片对某个词是否应加入候选列表的确定性，特别是在与 `min_doc_count` 相关的判断上。只有当某个词在前景集合中的本地 shard frequency 高于 `shard_min_doc_count` 时才会被考虑。

如果词典中有很多低频词且不关心这些词（例如拼写错误），可以设置 `shard_min_doc_count` 在分片级别过滤掉那些即使合并本地计数后也大概率无法达到 `min_doc_count` 的候选词。默认值为 `0`，默认情况下没有效果，除非显式设置。

`shard_min_doc_count` 设置太高会导致显著的候选词在分片级别被过滤掉，这个值应远低于 `min_doc_count / #shards`。

### 自定义背景上下文（Custom background context）

背景 term frequency 统计信息默认来自整个索引。可以通过 `background_filter` 缩小背景范围，从而关注更窄上下文中的显著词。

```bash
GET news/_search
{
  "query": {
    "match": { "content": "madrid" }
  },
  "aggs": {
    "tags": {
      "significant_text": {
        "field": "content",
        "background_filter": {
          "term": { "content": "spain" }
        }
      }
    }
  }
}
```

上面的过滤器有助于聚焦马德里特有的词，而不是返回诸如 `"Spanish"` 这类在全索引全球语境中不常见、但在包含 `"Spain"` 的文档子集中很常见的词。使用背景过滤器会减慢查询，因为每个 term 的 postings 都必须被过滤以确定频率。

### 处理 source 与索引映射

通常，索引字段名和原始 JSON 字段名相同。但在使用 `copy_to` 等更复杂字段映射时，被聚合的索引字段和源 JSON 字段可能不同。这些情况下，可以使用 `source_fields` 列出要从中分析文本的 JSON `_source` 字段。

```bash
GET news/_search
{
  "query": {
    "match": {
      "custom_all": "elasticsearch"
    }
  },
  "aggs": {
    "tags": {
      "significant_text": {
        "field": "custom_all",
        "source_fields": [ "content", "title" ]
      }
    }
  }
}
```

### 过滤值（Filtering values）

可以过滤会创建桶的值，虽然很少需要。可通过 `include` 和 `exclude` 参数完成，它们可以基于正则表达式字符串或精确词条数组。该功能与 `terms` 聚合文档中描述的对应功能一致。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-significanttext-aggregation.html)
