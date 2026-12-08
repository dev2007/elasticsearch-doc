# 多样化采样器聚合（Diversified sampler aggregation）

与 `sampler` 聚合类似，`diversified_sampler` 是一个过滤聚合，用于将任何子聚合的处理限制在**得分最高的文档样本**中。`diversified_sampler` 聚合增加了一种能力：可以限制共享同一公共值（例如 `"author"`）的匹配文档数量。

任何优秀的市场研究人员都会告诉你，在处理数据样本时，样本应代表多样化的观点，而不是被单一声音所偏斜。对于聚合和采样也是如此。通过这些多样化设置，可以消除内容中的偏差，例如某个地理区域过度饱和、某个时间线出现大峰值，或者某个论坛垃圾邮件发送者过度活跃。

示例用例：

- 将分析重点收紧到高相关性匹配，而不是潜在很长的低质量匹配尾部。
- 通过确保来自不同来源的内容公平表示，消除分析中的偏差。
- 降低那些只需样本即可得到有用结果的聚合的运行成本，例如 `significant_terms`。

`field` 设置用于提供去重所使用的值，`max_docs_per_value` 设置控制**在任意一个分片上**共享同一公共值的文档最多可收集多少个。`max_docs_per_value` 的默认值为 `1`。

如果 `field` 对单个文档产生多个值，该聚合将抛出错误。由于效率原因，不支持使用多值字段进行去重。

## 示例

例如，我们可能希望查看哪些标签与 StackOverflow 论坛帖子中的 `#elasticsearch` 强烈相关，但忽略某些 prolific 用户倾向于把 `#Kibana` 拼错为 `#Cabana` 所带来的影响。

```bash
POST /stackoverflow/_search?size=0
{
  "query": {
    "query_string": {
      "query": "tags:elasticsearch"
    }
  },
  "aggs": {
    "my_unbiased_sample": {
      "diversified_sampler": {
        "shard_size": 200,
        "field": "author"
      },
      "aggs": {
        "keywords": {
          "significant_terms": {
            "field": "tags",
            "exclude": [ "elasticsearch" ]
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
    "my_unbiased_sample": {
      "doc_count": 151,
      "keywords": {
        "doc_count": 151,
        "bg_count": 650,
        "buckets": [
          {
            "key": "kibana",
            "doc_count": 150,
            "score": 2.213,
            "bg_count": 200
          }
        ]
      }
    }
  }
}
```

总共采样了 151 个文档。由于我们要求样本中每位作者最多只取一篇帖子，因此 `significant_terms` 聚合的结果不会被任何单一作者的怪癖所偏斜。

## 脚本示例（Scripted example）

在此场景中，我们可能希望基于字段值的组合进行多样化。可以使用运行时字段生成一个哈希，该哈希由 `tags` 字段中的多个值组合而成，以确保样本不会由相同的重复标签组合构成。

```bash
POST /stackoverflow/_search?size=0
{
  "query": {
    "query_string": {
      "query": "tags:kibana"
    }
  },
  "runtime_mappings": {
    "tags.hash": {
      "type": "long",
      "script": "emit(doc['tags'].hashCode())"
    }
  },
  "aggs": {
    "my_unbiased_sample": {
      "diversified_sampler": {
        "shard_size": 200,
        "max_docs_per_value": 3,
        "field": "tags.hash"
      },
      "aggs": {
        "keywords": {
          "significant_terms": {
            "field": "tags",
            "exclude": [ "kibana" ]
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
    "my_unbiased_sample": {
      "doc_count": 6,
      "keywords": {
        "doc_count": 6,
        "bg_count": 650,
        "buckets": [
          {
            "key": "logstash",
            "doc_count": 3,
            "score": 2.213,
            "bg_count": 50
          },
          {
            "key": "elasticsearch",
            "doc_count": 3,
            "score": 1.34,
            "bg_count": 200
          }
        ]
      }
    }
  }
}
```

## shard_size

`shard_size` 参数限制在每个分片上处理的样本中收集多少个得分最高的文档。默认值为 `100`。

## max_docs_per_value

`max_docs_per_value` 是一个可选参数，用于限制每个去重值允许的文档数量。默认值为 `"1"`。

## field

`field` 用于提供去重所依据的值。

- 如果 `field` 在单个文档上产生多个值，聚合会报错。
- 不支持使用多值字段进行去重，原因是效率问题。
- 去重值也可以通过 `script` 或运行时字段生成，例如对多个字段值组合生成哈希。

## execution_hint

可选的 `execution_hint` 设置可以影响用于去重的值的管理方式。

每个选项在执行去重时最多会在内存中保存 `shard_size` 个值，但保存的值类型可以如下控制：

- `map`：直接保存字段值。
- `global_ordinals`：保存由 Lucene 索引确定的字段 ordinal。
- `bytes_hash`：保存字段值的哈希，但可能产生哈希冲突。

默认设置是：如果 Lucene 索引中可用 `global_ordinals`，则使用 `global_ordinals`；否则回退到 `map`。

`bytes_hash` 在某些情况下可能更快，但由于哈希冲突，会在去重逻辑中引入误判的可能，即假阳性。

请注意：

- 如果该执行提示不适用，Elasticsearch 会忽略所选的执行提示。
- 这些提示不保证向后兼容。

## 限制（Limitations）

### 不能嵌套在 breadth_first 聚合下

`diversified_sampler` 是一个基于质量的过滤器，需要访问每个文档的相关性得分。因此，它不能嵌套在 `terms` 聚合下，前提是 `terms` 聚合的 `collect_mode` 已从默认的 `depth_first` 切换为 `breadth_first`，因为 `breadth_first` 会丢弃得分。在这种情况下会抛出错误。

### 去重逻辑有限

去重逻辑只适用于**分片级别**，不会跨分片应用。

### 地理 / 日期字段没有专门语法

目前，用于定义多样化值的语法仅支持通过 `field` 或 `script` 指定。对于地理字段或日期字段，没有额外的语法糖，例如表示 7 天的 `"7d"`。

将来可能会增加此类支持；目前用户需要使用脚本自行创建这些值。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-diversified-sampler-aggregation.html)
