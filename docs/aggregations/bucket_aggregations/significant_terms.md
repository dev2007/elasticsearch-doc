# 显著词条聚合（Significant terms aggregation）

一种聚合，返回集合中词语的有趣或异常出现情况。

示例用例：

- 当用户搜索 `"bird flu"` 时推荐 `"H5N1"`
- 从报告损失的信用卡持卡人交易历史中识别“共同风险点”的商户
- 为自动新闻分类器推荐与股票符号 `$ATI` 相关的关键词
- 发现诊断“whiplash injuries”比例异常高的欺诈医生
- 发现爆胎比例异常高的轮胎制造商

在这些场景中，选出的词并不是集合中“最流行”的词，而是在 **foreground**（前景）与 **background**（背景）集合之间发生显著流行度变化的词。例如，`"H5N1"` 在 1000 万文档的索引中只出现在 5 个文档里，但在用户搜索结果的 100 个文档中出现了 4 个，这就是显著且有意义的差异：`5/10000000` 对 `4/100`。

## 单集合分析（Single-set analysis）

最简单的情况下：

- **前景集合（foreground set）**：查询匹配出的搜索结果
- **背景集合（background set）**：用于统计比较的索引或索引集合，即结果来源的整体索引

示例：

```bash
GET /_search
{
  "query": {
    "terms": {
      "force": ["British Transport Police"]
    }
  },
  "aggregations": {
    "significant_crime_types": {
      "significant_terms": {
        "field": "crime_type"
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
    "significant_crime_types": {
      "doc_count": 47347,
      "bg_count": 5064554,
      "buckets": [
        {
          "key": "Bicycle theft",
          "doc_count": 3640,
          "score": 0.371235374214817,
          "bg_count": 66799
        }
        ...
      ]
    }
  }
}
```

当查询一个包含所有警察部队犯罪记录的索引时，结果显示 British Transport Police 显著地处理了比例异常高的 bicycle theft。通常 bicycle theft 只占犯罪的约 1%（`66799/5064554`），但对 British Transport Police 来说占 7%（`3640/47347`）。这是约 7 倍的频率提升，因此被高亮为最重要的 crime type。

问题是，用查询发现异常只给出一个子集用于比较。若要发现所有其他警察部队的异常，需要对每个 force 重复查询，这在索引中寻找异常模式时会很繁琐。

## 多集合分析（Multi-set analysis）

更简单的跨类别分析方式是使用父级聚合先切分数据，再对每个片段做分析。

使用父级聚合分段：

```bash
GET /_search
{
  "aggregations": {
    "forces": {
      "terms": {
        "field": "force"
      },
      "aggregations": {
        "significant_crime_types": {
          "significant_terms": {
            "field": "crime_type"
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
    "forces": {
      "doc_count_error_upper_bound": 1375,
      "sum_other_doc_count": 7879845,
      "buckets": [
        {
          "key": "Metropolitan Police Service",
          "doc_count": 894038,
          "significant_crime_types": {
            "doc_count": 894038,
            "bg_count": 5064554,
            "buckets": [
              {
                "key": "Robbery",
                "doc_count": 27617,
                "score": 0.0599,
                "bg_count": 53182
              }
              ...
            ]
          }
        },
        {
          "key": "British Transport Police",
          "doc_count": 47347,
          "significant_crime_types": {
            "doc_count": 47347,
            "bg_count": 5064554,
            "buckets": [
              {
                "key": "Bicycle theft",
                "doc_count": 3640,
                "score": 0.371,
                "bg_count": 66799
              }
              ...
            ]
          }
        }
      ]
    }
  }
}
```

这样可以在一次请求中对每个警察部队做异常检测。

也可以使用其他顶层聚合来切分数据，例如按地理区域识别某类犯罪的异常热点：

```bash
GET /_search
{
  "aggs": {
    "hotspots": {
      "geohash_grid": {
        "field": "location",
        "precision": 5
      },
      "aggs": {
        "significant_crime_types": {
          "significant_terms": {
            "field": "crime_type"
          }
        }
      }
    }
  }
}
```

该示例使用 `geohash_grid` 聚合创建表示地理区域的结果桶，在每个桶内可以识别特定区域内异常升高的 crime type，例如机场出现异常的 weapon confiscations、大学出现 bicycle thefts 上升。在更高 `geohash_grid` zoom level、更大覆盖区域下，可以看到整个警察部队是否在某类犯罪上存在异常量。

基于时间的顶层切片也有助于识别每个时间点的当前趋势；相比之下，简单的 `terms` 聚合通常只会显示跨所有时间段持续存在的“常量”热门项。

### 分数是如何计算的？

返回的 score 主要用于对不同建议进行合理排序，并不是为了让终端用户直接理解。score 来自前景与背景集合中的文档频率。简而言之，如果某个 term 在子集和背景中的出现频率有明显差异，则认为它显著。term 的排序方式可以通过参数配置调整。

## 在自由文本字段上使用

`significant_terms` 可用于分词的自由文本字段，以推荐用于优化终端用户搜索的关键词，或用于 percolator 查询的关键词。

对自由文本字段做显著词条分析可能开销很大，因为它会尝试把每个唯一单词加载进内存。建议只在较小索引上使用。

### 使用“像这个但不包括这个”模式

可以先搜索结构化字段，例如 `category:adultMovie`，然后在自由文本字段 `movie_description` 上使用 `significant_terms`。拿到建议词后，再搜索所有**未**标记为 `category:adultMovie` 但包含这些关键词的电影。这样可以得到分类错误电影的排序列表，供重新分类，或至少从 `familyFriendly` 类别中移除。

每个 term 的显著性 score 也可以作为 `boost` 设置来排序匹配结果。结合 `terms` 查询的 `minimum_should_match` 设置可以控制 precision / recall：较高设置会得到少量但关键词密集的相关结果；设置为 `"1"` 会产生更详尽的集合，即包含任意关键词的文档都会返回。

### 在上下文中展示 significant_terms

自由文本的 `significant_terms` 建议放在上下文中更容易理解。可以把自由文本字段中 `significant_terms` 的结果用于同一字段上的 `terms` 查询，并加上高亮，向用户展示包含这些词的文档片段。当词以未词干化、高亮、正确大小写、正确顺序和上下文呈现时，其显著性或含义更容易被理解。

## 自定义背景集合

通常，前景文档集会与索引中所有文档组成的背景集做 diff。但有时使用更窄的背景集更有用。

例如，在包含全球内容的索引中查询 `"Madrid"` 相关文档，可能会发现 `"Spanish"` 是显著 term。这可能是真的，但如果想得到更聚焦的词，可以对 `spain` 使用 `background_filter`，建立更窄的文档集作为上下文。此时 `"Spanish"` 在背景中就会被认为是常见词，不再那么显著，而像 `"capital"` 这样更强烈关联 Madrid 的词会更突出。

注意：使用背景过滤器会变慢。每个 term 的背景频率必须实时从过滤后的 posting lists 中推导，而不是读取索引预计算的 term count。

## 限制（Limitations）

### 显著词条必须是已索引的值

与 `terms` 聚合不同，目前不能对 `significant_terms` 使用脚本生成的 term 进行计数。因为 `significant_terms` 必须同时考虑前景与背景频率，如果在整个索引上用脚本计算背景频率，成本会非常高。此外，DocValues 也不支持作为 term 数据来源，原因类似。

### 不分析浮点字段

浮点字段目前不能作为 `significant_terms` 分析对象。整数或 long 字段可用于表示银行账号或类别编号等概念，这些概念可能值得跟踪；但浮点字段通常用于表示数量，单个浮点 term 对这种频率分析没有意义。

### 作为父级聚合使用

如果只有类似 `match_all` 的查询，或者没有查询条件来提供索引子集，则不应把 `significant_terms` 用作最顶层聚合。此时前景集合与背景集合完全相同，没有频率差异，也就无法得到有意义建议。

另一个考虑是：`significant_terms` 会在分片层产生很多候选结果，随后在归约节点合并所有分片统计后再裁剪。因此，把大型子聚合嵌在 `significant_terms` 下可能低效且消耗大量内存，因为很多候选 term 后面会被丢弃。建议分两次搜索：

1. 第一次搜索得到精简后的显著词条列表
2. 第二次查询把这些 term 加入查询并获取需要的子聚合

### 近似计数

结果中某个 term 出现在多少文档里的 count 是基于每个分片返回样本的总和，因此可能偏低（某些分片没有在 top sample 中提供该 term 的数据）或偏高（背景频率可能计入已删除文档中的出现次数）。

这是一个权衡：为了较快性能，接受通常较小的不准确性。可以通过 `size` 和 `shard_size` 设置控制准确度。

## 评分启发式（Significance heuristics）

### JLH score

通过添加参数使用 JLH score：

```json
{
  "jlh": {}
}
```

score 来自前景与背景集合中的文档频率。绝对流行度变化 `foregroundPercent - backgroundPercent` 偏向常见 term；相对流行度变化 `foregroundPercent / backgroundPercent` 偏向稀有 term。稀有与常见基本对应 precision 与 recall 的平衡，因此两者相乘，以在 precision 和 recall 之间取得折中点。

### 互信息（Mutual information）

可按 "Information Retrieval", Manning et al., Chapter 13.5.1 中所述，使用互信息作为显著性 score：

```json
{
  "mutual_information": {
    "include_negatives": true
  }
}
```

互信息不区分 term 是对子集有描述性，还是对子集之外的文档有描述性。因此显著词条可能包含在子集中出现更少或更多的 term。若想过滤掉在子集中比在子集之外出现更少的 term，可设置 `"include_negatives": false`。

默认假设桶中的文档也包含在背景中。如果定义了代表不同文档集合的自定义背景过滤器，则设置 `"background_is_superset": false`。

### 卡方（Chi square）

可按 "Information Retrieval", Manning et al., Chapter 13.5.2 中所述，使用卡方作为显著性 score：

```json
{
  "chi_square": {}
}
```

卡方行为类似互信息，并可配置相同参数：`include_negatives`、`background_is_superset`。

### Google 归一化距离（Google normalized distance）

可按 "The Google Similarity Distance", Cilibrasi and Vitanyi, 2007 中所述，使用 Google 归一化距离作为显著性 score：

```json
{
  "gnd": {}
}
```

`gnd` 也接受 `background_is_superset` 参数。

### p-value score

p-value 是在原假设成立的前提下，获得至少与观测结果一样极端结果的概率。计算假设前景集合与背景集合是独立的 Bernoulli trials，原假设是两者概率相同。

下例计算 `user_agent.version` 的 p-value score，前景为 `"ended in failure"`，背景为 `"NOT ended in failure"`。`"background_is_superset": false` 表示背景集合不包含前景集合的计数，因为前景被过滤掉了。`"normalize_above": 1000` 用于在不同规模下返回一致的显著性结果，`1000` 表示 term count 大于 `1000` 时会按 `1000 / term_count` 缩小。

```bash
GET /_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "event.outcome": "failure"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "2021-02-01",
              "lt": "2021-02-04"
            }
          }
        },
        {
          "term": {
            "service.name": {
              "value": "frontend-node"
            }
          }
        }
      ]
    }
  },
  "aggs": {
    "failure_p_value": {
      "significant_terms": {
        "field": "user_agent.version",
        "background_filter": {
          "bool": {
            "must_not": [
              {
                "term": {
                  "event.outcome": "failure"
                }
              }
            ],
            "filter": [
              {
                "range": {
                  "@timestamp": {
                    "gte": "2021-02-01",
                    "lt": "2021-02-04"
                  }
                }
              },
              {
                "term": {
                  "service.name": {
                    "value": "frontend-node"
                  }
                }
              }
            ]
          }
        },
        "p_value": {
          "background_is_superset": false,
          "normalize_above": 1000
        }
      }
    }
  }
}
```

### 百分比（Percentage）

一种简单计算：前景样本中含该 term 的文档数除以背景中含该 term 的文档数。默认产生大于 0 且小于 1 的 score。优点是评分逻辑简单，熟悉“per capita”统计的人容易解释；缺点是对高基数字段容易选择最稀有 term，例如只出现一次的 typo，因为它可能得到 `1/1 = 100%`。

文档建议在这类情况下同时提高 `min_doc_count` 和 `shard_min_doc_count`，例如设为 `10`，以过滤低频 term。

```json
{
  "percentage": {}
}
```

### 哪个最好？

大致来说：

- `mutual_information` 偏向高频 term，即使这些 term 在背景中也频繁出现。在自然语言文本分析中，这可能选择停用词。它不太可能选择非常稀有的 term，比如拼写错误。
- `gnd` 偏向高共现 term，并避免选择停用词，可能更适合同义词检测。但它倾向于选择非常稀有的 term，例如拼写错误。
- `chi_square` 和 `jlh` 大致介于两者之间。

很难说哪个启发式最好，取决于显著词条的用途。文档引用 Yang and Pedersen, "A Comparative Study on Feature Selection in Text Categorization", 1997，作为文本分类特征选择研究示例。如果以上度量都不适合用例，可以实现自定义显著性度量。

### 脚本（Scripted）

可通过脚本实现自定义 score：

```json
{
  "script_heuristic": {
    "script": {
      "lang": "painless",
      "source": "params._subset_freq/(params._superset_freq - params._subset_freq + 1)"
    }
  }
}
```

脚本可以是 inline、indexed 或存储在磁盘上。脚本可用参数：

- `_subset_freq`：term 出现在 subset 中的文档数
- `_superset_freq`：term 出现在 superset 中的文档数
- `_subset_size`：subset 中的文档数
- `_superset_size`：superset 中的文档数

## 参数（Parameters）

### size 与 shard_size

`size` 定义最终返回多少个 term 桶。默认情况下，协调节点会请求每个分片提供自己的 top term 桶，收到所有分片响应后再归并成最终列表返回客户端。

如果唯一 term 数量大于 `size`，返回列表可能略有偏差：term counts 可能略不准确，本应进入 top `size` 的 term 可能没有被返回。为提高准确度，Elasticsearch 默认请求每个分片返回多个候选 term，数量为：

```text
2 * (size * 1.5 + 10)
```

可通过 `shard_size` 手动控制每个分片产生的候选 term 数量。对于 `significant_terms`，低频 term 在合并所有结果后可能变得很有趣，因此将 `shard_size` 设置得显著高于 `size` 可以提升结果质量，代价是更多网络流量和内存消耗。

如果 `shard_size` 设为 `-1`（默认），会根据分片数量和 `size` 自动估算。`shard_size` 不能小于 `size`；如果设置过小，Elasticsearch 会覆盖并重置为等于 `size`。

### 最小文档数（Minimum document count）

可用 `min_doc_count` 只返回命中数超过指定值的 term：

```bash
GET /_search
{
  "aggs": {
    "tags": {
      "significant_terms": {
        "field": "tag",
        "min_doc_count": 10
      }
    }
  }
}
```

该聚合只返回在 10 个 hits 或更多中发现的 tags，默认值为 `3`。

高分 term 会在分片层收集，再与其他分片的 term 在第二步合并。但分片没有全局 term frequency 信息，是否把 term 加入候选列表只基于分片本地频率计算。`min_doc_count` 条件只在所有分片本地统计合并后应用，这可能导致一些全局高频 term 缺失。可通过增大 `shard_size` 缓解，但会增加内存和网络开销。

### shard_min_doc_count

`shard_min_doc_count` 控制分片对某个 term 是否应加入候选列表的“确定性”，基于 `min_doc_count` 判断。只有当 term 在本地分片子集中的频率高于 `shard_min_doc_count` 时才会被考虑。

如果字典里有很多低频 term 且不关心它们（例如拼写错误），可以设置 `shard_min_doc_count` 在分片层过滤那些即使合并后也不太可能达到 `min_doc_count` 的候选 term。默认值为 `0`，默认无效果，除非显式设置。

不建议将 `min_doc_count` 设为 `1`，因为容易返回 typo 或奇怪的稀有项。默认值 `3` 用于提供最低权重证据。`shard_min_doc_count` 设置过高会过滤掉重要候选 term，该值应远低于 `min_doc_count / #shards`。

### 自定义背景上下文（Custom background context）

背景 term frequencies 默认来自整个索引。可通过 `background_filter` 缩小范围，聚焦更窄上下文中的显著 term：

```bash
GET /_search
{
  "query": {
    "match": {
      "city": "madrid"
    }
  },
  "aggs": {
    "tags": {
      "significant_terms": {
        "field": "tag",
        "background_filter": {
          "term": {
            "text": "spain"
          }
        }
      }
    }
  }
}
```

该过滤器有助于聚焦 Madrid 特有的 term，而不是返回在整个世界范围索引中显得异常、但在包含 `"Spain"` 的文档子集中很常见的词（如 `"Spanish"`）。使用背景过滤器会拖慢查询，因为每个 term 的 postings 都必须被过滤以确定频率。

### 过滤值（Filtering values）

很少需要，但可以通过 `include` 和 `exclude` 参数过滤会创建桶的值，它们基于正则表达式字符串或精确 term 数组。该能力与词条聚合文档中的功能一致。

### 收集模式（Collect mode）

为避免内存问题，`significant_terms` 聚合总是以 `breadth_first` 模式计算子聚合。

### 执行提示（Execution hint）

词条聚合有不同执行机制：

- `map`：直接使用字段值按桶聚合数据
- `global_ordinals`：使用字段的全局 ordinals，并为每个全局 ordinal 分配一个桶

Elasticsearch 通常会自动选择合理默认值，一般不需要配置。`global_ordinals` 是 `keyword` 字段默认选项，内存使用与聚合范围内文档的值数量线性相关。`map` 只应考虑用于很少文档匹配查询的情况，默认只有在脚本上做聚合时才使用 `map`。

```bash
GET /_search
{
  "aggs": {
    "tags": {
      "significant_terms": {
        "field": "tags",
        "execution_hint": "map"
      }
    }
  }
}
```

可用值为 `map`、`global_ordinals`。如果执行提示不适用，Elasticsearch 会忽略它。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-significantterms-aggregation.html)
