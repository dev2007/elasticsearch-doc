# Sparse vector 查询（Sparse vector query）

`sparse_vector` 查询执行由稀疏向量构成的查询，例如由学习式稀疏检索模型生成的稀疏向量。可以通过两种策略实现：

- 使用自然语言处理模型把查询文本转换为词元-权重对（token-weight pairs）。
- 直接把预先计算好的词元-权重对作为查询向量发送。

这些词元-权重对随后用于针对 `sparse_vector` 字段，或带有兼容稀疏推理模型的 `semantic_text` 字段执行查询。查询时，查询向量使用与创建词元时相同的推理模型计算。查询时，这些查询向量连同各自的权重以 OR 方式组合，这意味着评分实际上就是存储维度与查询维度之间的点积计算。

例如，存储向量为 `{"feature_0": 0.12, "feature_1": 1.2, "feature_2": 3.0}`，查询向量为 `{"feature_0": 2.5, "feature_2": 0.2}`，则评分为 `_score = 0.12*2.5 + 3.0*0.2 = 0.9`。

## 示例

### 使用自然语言处理模型的请求

```bash
GET /_search
{
  "query": {
    "sparse_vector": {
      "field": "ml.tokens",
      "inference_id": "the inference ID to produce the token weights",
      "query": "the query string"
    }
  }
}
```

### 使用预计算向量的请求

```bash
GET /_search
{
  "query": {
    "sparse_vector": {
      "field": "ml.tokens",
      "query_vector": {
        "token1": 0.5,
        "token2": 0.3,
        "token3": 0.2
      }
    }
  }
}
```

### ELSER 查询示例

```bash
GET my-index/_search
{
  "query": {
    "sparse_vector": {
      "field": "ml.tokens",
      "inference_id": "my-elser-model",
      "query": "How is the weather in Jamaica?"
    }
  }
}
```

多个 `sparse_vector` 查询可以彼此组合，也可以与其他查询类型组合，方法是把它们包装在布尔查询的子句中并使用线性提升：

```bash
GET my-index/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "sparse_vector": {
            "field": "ml.inference.title_expanded.predicted_value",
            "inference_id": "my-elser-model",
            "query": "How is the weather in Jamaica?",
            "boost": 1
          }
        },
        {
          "sparse_vector": {
            "field": "ml.inference.description_expanded.predicted_value",
            "inference_id": "my-elser-model",
            "query": "How is the weather in Jamaica?",
            "boost": 1
          }
        },
        {
          "multi_match": {
            "query": "How is the weather in Jamaica?",
            "fields": ["title", "description"],
            "boost": 4
          }
        }
      ]
    }
  }
}
```

也可以通过倒数排名融合（RRF）实现，即使用一个带多个 `standard` 检索器的 `rrf` 检索器：

```bash
GET my-index/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        {
          "standard": {
            "query": {
              "multi_match": {
                "query": "How is the weather in Jamaica?",
                "fields": ["title", "description"]
              }
            }
          }
        },
        {
          "standard": {
            "query": {
              "sparse_vector": {
                "field": "ml.inference.title_expanded.predicted_value",
                "inference_id": "my-elser-model",
                "query": "How is the weather in Jamaica?",
                "boost": 1
              }
            }
          }
        },
        {
          "standard": {
            "query": {
              "sparse_vector": {
                "field": "ml.inference.description_expanded.predicted_value",
                "inference_id": "my-elser-model",
                "query": "How is the weather in Jamaica?",
                "boost": 1
              }
            }
          }
        }
      ],
      "window_size": 10,
      "rank_constant": 20
    }
  }
}
```

### 带剪枝配置和重新评分的 ELSER 查询示例

```bash
GET my-index/_search
{
  "query": {
    "sparse_vector": {
      "field": "ml.tokens",
      "inference_id": "my-elser-model",
      "query": "How is the weather in Jamaica?",
      "prune": true,
      "pruning_config": {
        "tokens_freq_ratio_threshold": 5,
        "tokens_weight_threshold": 0.4,
        "only_score_pruned_tokens": false
      }
    }
  },
  "rescore": {
    "window_size": 100,
    "query": {
      "rescore_query": {
        "sparse_vector": {
          "field": "ml.tokens",
          "inference_id": "my-elser-model",
          "query": "How is the weather in Jamaica?",
          "prune": true,
          "pruning_config": {
            "tokens_freq_ratio_threshold": 5,
            "tokens_weight_threshold": 0.4,
            "only_score_pruned_tokens": true
          }
        }
      }
    }
  }
}
```

## `sparse_vector` 的顶层参数

- `field`

  （必需，字符串）包含待查询词元-权重对的字段名。

- `inference_id`

  （可选，字符串）用于把查询文本转换为词元-权重对的推理 ID。它必须与从输入文本创建词元时使用的推理 ID 相同。`inference_id` 和 `query_vector` 只能指定其中一个。如果指定了 `inference_id`，则还必须指定 `query`。如果被查询的所有字段都是 `semantic_text` 类型，则会推断出与该字段关联的推理 ID。可以把机器学习训练模型部署的 `deployment_id` 作为 `inference_id` 引用。例如，如果在 Kibana 的机器学习训练模型界面下载并部署了 ELSER 模型，就可以使用该部署的 `deployment_id` 作为 `inference_id`。

- `query`

  （可选，字符串）要用于搜索的查询文本。如果指定了 `inference_id`，则还必须指定 `query`；如果指定了 `query_vector`，则不能指定 `query`。

- `query_vector`

  （可选，字典）由词元-权重对组成的字典，表示用于搜索的预计算查询向量。使用该查询向量搜索会跳过额外的推理步骤。`inference_id` 和 `query_vector` 只能指定其中一个。

- `prune`

  （可选，布尔值，技术预览）是否执行剪枝，即从查询中省略不重要的词元以提升查询性能。如果 `prune` 为 `true` 但未指定 `pruning_config`，仍会执行剪枝，只是使用默认值。默认为 `false`。

- `pruning_config`

  （可选，对象，技术预览）可选的剪枝配置。启用后，会从查询中省略不重要的词元以提升查询性能。只有在 `prune` 设为 `true` 时才会使用。如果 `prune` 设为 `true` 但未指定 `pruning_config`，则使用默认值。

### `pruning_config` 的参数

- `tokens_freq_ratio_threshold`

  （可选，整数，技术预览）如果某个词元的出现频率超过指定字段中所有词元平均频率的 `tokens_freq_ratio_threshold` 倍，则被视为异常值并被剪枝。该值必须在 1 到 100 之间，默认为 `5`。

- `tokens_weight_threshold`

  （可选，浮点数，技术预览）权重低于 `tokens_weight_threshold` 的词元被视为不重要并被剪枝。该值必须在 0 到 1 之间，默认为 `0.4`。

- `only_score_pruned_tokens`

  （可选，布尔值，技术预览）如果为 `true`，只把剪枝后保留的词元输入评分，丢弃未被剪枝的词元。强烈建议主查询将其设为 `false`，但可以在重新评分查询中设为 `true` 以获得更相关的结果。默认为 `false`。

`tokens_freq_ratio_threshold` 和 `tokens_weight_threshold` 的默认值是基于使用 ELSERv2 的测试选定的，这些测试给出了最优结果。

## 注意事项

:::warning 警告
剪枝功能处于技术预览阶段，未来版本可能更改或移除。Elastic 会努力修复问题，但技术预览特性不受正式 GA 特性的支持 SLA 约束。
:::

- `prune`、`pruning_config` 以及 `pruning_config` 的所有参数均标记为技术预览。
- `inference_id` 和 `query_vector` 只能指定其中一个。
- 如果指定了 `inference_id`，则还必须指定 `query`。
- 如果指定了 `query_vector`，则不能指定 `query`。
- 使用 `query_vector` 搜索会跳过额外的推理步骤。
- 查询向量使用与创建词元时相同的推理模型计算。
- 查询向量连同各自的权重以 OR 方式组合，因此评分实际上是存储维度与查询维度之间的点积。
- 如果 `prune` 为 `true` 但未指定 `pruning_config`，则使用默认值执行剪枝。
- `pruning_config` 只有在 `prune` 设为 `true` 时才会使用。
- 主查询中 `only_score_pruned_tokens` 应为 `false`，重新评分查询中可以设为 `true` 以提升相关性。
- 词元剪枝在分片级别进行。虽然这应使各分片把相同的词元标记为不重要，但由于每个分片的构成不同，这一点无法保证。
- 对于使用 `pruning_config` 的多分片索引，Elastic 强烈建议添加一个重新评分函数，把查询中原本被剪枝的词元重新纳入，以缓解分片级别的不一致并获得更好的整体相关性。
- 执行跨集群搜索时，推理在本地集群上执行。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-sparse-vector-query.html)
