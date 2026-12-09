# semantic_text 字段类型（Semantic text field type）

`semantic_text` 字段类型使用推理端点自动为文本内容生成向量（embeddings）。较长的文本会被自动切分为更小的片段（chunk），以支持处理更大的文本语料。

`semantic_text` 字段类型指定一个用于生成向量的推理端点标识符，可以用 [Create inference API](/rest_apis/inference_apis/create_inference) 创建该端点。该字段类型与 [semantic 查询类型](/query_dsl/specialized_queries/semantic)配合，可以简化数据的语义搜索。`semantic_text` 字段也可以使用 `match`、`sparse_vector` 或 `knn` 查询。

如果不指定推理端点，`inference_id` 默认为 `.elser-2-elasticsearch`，即 `elasticsearch` 服务的预配置端点。

使用 `semantic_text` 时，无需指定如何为数据生成向量或如何索引，推理端点会自动确定向量的生成、索引和查询方式。

## 默认端点示例

使用预配置的 `.elser-2-elasticsearch` 端点时，可以用以下请求设置 `semantic_text`：

```http
PUT my-index-000001
{
  "mappings": {
    "properties": {
      "inference_field": {
        "type": "semantic_text"
      }
    }
  }
}
```

## 自定义推理端点示例

要使用自定义推理端点而非默认的 `.elser-2-elasticsearch`，必须先通过 Create inference API 创建端点，并在设置 `semantic_text` 字段类型时指定其 `inference_id`：

```http
PUT my-index-000002
{
  "mappings": {
    "properties": {
      "inference_field": {
        "type": "semantic_text",
        "inference_id": "my-openai-endpoint"
      }
    }
  }
}
```

`inference_id` 用于生成向量的推理端点。

## 专用摄取与搜索端点示例

推荐的方式是为摄取和搜索分别使用专用推理端点，这样可以保证搜索速度不受摄取负载影响，反之亦然。创建两个专用端点后，可以在使用 `semantic_text` 字段的索引映射中通过 `inference_id` 和 `search_inference_id` 参数引用它们：

```http
PUT my-index-000003
{
  "mappings": {
    "properties": {
      "inference_field": {
        "type": "semantic_text",
        "inference_id": "my-elser-endpoint-for-ingest",
        "search_inference_id": "my-elser-endpoint-for-search"
      }
    }
  }
}
```

## semantic_text 字段的参数

- `inference_id`（可选，字符串）：用于为该字段生成向量的推理端点，默认 `.elser-2-elasticsearch`。该参数不能更新。使用 Create inference API 创建端点。如果指定了 `search_inference_id`，该端点只在索引时使用。
- `search_inference_id`（可选，字符串）：在查询时用于生成向量的推理端点。可以通过 Update mapping API 更新该参数。使用 Create inference API 创建端点。如果未指定，`inference_id` 定义的端点会同时用于索引和查询。

## 推理端点验证

创建映射时不会验证 `inference_id`，而是在文档写入索引时验证。当第一个文档写入时，`inference_id` 会用于生成该字段的底层索引结构。

删除推理端点会导致使用该端点作为 `inference_id` 的 `semantic_text` 字段的索引无法继续摄取文档和执行语义查询。尝试删除正在被 `semantic_text` 字段使用的推理端点会返回错误。

## 文本切分（chunking）

推理端点对可处理的文本量有限制。为了让大量文本可以用于语义搜索，`semantic_text` 会根据需要自动生成更小的片段，称为 chunk。

每个 chunk 对应一段文本以及由它生成的向量。查询时会自动对每个文档的各个片段分别搜索，并用最相关的片段计算得分。

关于切分和如何配置切分设置的更多信息，请参见 Inference API 文档中的 Configuring chunking。

## 从 semantic text 中提取相关片段

可以通过搜索 API 的 `highlight` 参数从 `semantic_text` 字段中提取最相关的片段：

```http
POST test-index/_search
{
  "query": {
    "match": {
      "my_semantic_field": "Which country is Paris in?"
    }
  },
  "highlight": {
    "fields": {
      "my_semantic_field": {
        "number_of_fragments": 2,
        "order": "score"
      }
    }
  }
}
```

- `number_of_fragments`：指定返回片段的最大数量。
- `order`：设为 `score` 时按得分排序高亮片段。默认按片段在字段中出现的顺序输出（`order: none`）。

要使用语义高亮器按索引顺序查看各 chunk（不评分），可以用 `match_all` 查询按文档中的顺序获取：

```http
POST test-index/_search
{
  "query": {
    "match_all": {}
  },
  "highlight": {
    "fields": {
      "my_semantic_field": {
        "number_of_fragments": 5
      }
    }
  }
}
```

这会返回前 5 个 chunk，增大该数字可获取更多。

非 `semantic_text` 字段也支持高亮。如果想把高亮限制为语义高亮器，并在字段不是 `semantic_text` 类型时不返回片段，可以在查询中显式指定语义高亮器：

```http
PUT test-index
{
  "query": {
    "match": {
      "my_field": "Which country is Paris in?"
    }
  },
  "highlight": {
    "fields": {
      "my_field": {
        "type": "semantic",
        "number_of_fragments": 2,
        "order": "score"
      }
    }
  }
}
```

- `type`：确保只对 `semantic_text` 字段应用高亮。

## 自定义 semantic_text 索引方式

`semantic_text` 根据指定的推理端点使用默认方式索引数据，提供自动推理和专用查询，让你无需提供更多细节即可快速开始语义搜索。

如果希望自定义索引方式，可以使用 `sparse_vector` 或 `dense_vector` 字段类型，并通过带 inference processor 的 ingest pipeline 生成向量。在这些情况下——即用 `sparse_vector` 或 `dense_vector` 代替 `semantic_text` 来自定义索引——不再支持用 `semantic` 查询查询该字段。

## semantic_text 字段的更新

对于包含 `semantic_text` 字段的索引，使用脚本的更新有以下行为：

- 通过 Update API 执行时受支持；
- 不支持通过 Bulk API 执行，会失败。即使脚本的目标不是 `semantic_text` 字段，只要索引中包含 `semantic_text` 字段，更新也会失败。

## copy_to 与多字段支持

`semantic_text` 字段类型可以作为 `copy_to` 的目标、作为多字段结构的一部分，或在内部包含多字段。这意味着可以用一个字段收集其他字段的值用于语义搜索。

例如，以下映射：

```http
PUT test-index
{
  "mappings": {
    "properties": {
      "source_field": {
        "type": "text",
        "copy_to": "infer_field"
      },
      "infer_field": {
        "type": "semantic_text",
        "inference_id": ".elser-2-elasticsearch"
      }
    }
  }
}
```

也可以声明为多字段：

```http
PUT test-index
{
  "mappings": {
    "properties": {
      "source_field": {
        "type": "text",
        "fields": {
          "infer_field": {
            "type": "semantic_text",
            "inference_id": ".elser-2-elasticsearch"
          }
        }
      }
    }
  }
}
```

## 限制

`semantic_text` 字段类型有以下限制：

- 目前不支持作为 nested 字段的元素；
- 目前不能在动态模板中设置；
- 目前不支持跨集群搜索（CCS）或跨集群复制（CCR）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/semantic-text.html)
