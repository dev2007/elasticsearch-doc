# More like this 查询（More like this query）

More like this（MLT）查询用于查找与给定文档集“相似”的文档。它会从输入文档中选出一组有代表性的词项，用这些词项构造查询，执行查询并返回结果。用户可以控制输入文档、词项的选择方式以及查询的构造方式。

最简单的用例是请求与给定文本相似的文档。下面的示例请求所有在 `title` 或 `description` 字段中含有与 "Once upon a time" 相似文本的电影，并把选中的词项数限制为 12。

更复杂的用例是把文本与索引中已有的文档混合起来。此时指定文档的语法与 Multi GET API 所用的语法类似。

最后，用户还可以混合若干文本、选定的一组文档，甚至提供不一定存在于索引中的文档。要提供不在索引中的文档，语法与人工文档（artificial document）类似。

## 示例

### 与给定文本相似

```bash
GET /_search
{
  "query": {
    "more_like_this" : {
      "fields" : ["title", "description"],
      "like" : "Once upon a time",
      "min_term_freq": 1,
      "max_query_terms": 12
    }
  }
}
```

### 文本与已有文档混合

```bash
GET /_search
{
  "query": {
    "more_like_this": {
      "fields": [ "title", "description" ],
      "like": [
        {
          "_index": "imdb",
          "_id": "1"
        },
        {
          "_index": "imdb",
          "_id": "2"
        },
        "and potentially some more text here as well"
      ],
      "min_term_freq": 1,
      "max_query_terms": 12
    }
  }
}
```

### 文本、人工文档与已有文档混合

```bash
GET /_search
{
  "query": {
    "more_like_this": {
      "fields": [ "name.first", "name.last" ],
      "like": [
        {
          "_index": "marvel",
          "doc": {
            "name": {
              "first": "Ben",
              "last": "Grimm"
            },
            "_doc": "You got no idea what I'd... what I'd give to be invisible."
          }
        },
        {
          "_index": "marvel",
          "_id": "2"
        }
      ],
      "min_term_freq": 1,
      "max_query_terms": 12
    }
  }
}
```

### 存储词项向量的映射示例

```bash
PUT /imdb
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "term_vector": "yes"
      },
      "description": {
        "type": "text"
      },
      "tags": {
        "type": "text",
        "fields": {
          "raw": {
            "type": "text",
            "analyzer": "keyword",
            "term_vector": "yes"
          }
        }
      }
    }
  }
}
```

## 工作原理

假设要查找与给定输入文档相似的所有文档。显然，输入文档自身应该是这类查询的最佳匹配，按照 Lucene 的评分公式，这主要归功于 tf-idf 最高的词项。因此，输入文档中 tf-idf 最高的词项是该文档的良好代表，可以用于析取查询（即 OR 查询）来检索相似文档。MLT 查询所做的就是：从输入文档中提取文本，使用与字段相同的分析器（通常如此）对其进行分析，选出 tf-idf 最高的前 K 个词项，并用这些词项构成一个析取查询。

执行 MLT 的字段必须已建立索引，且类型为 `text` 或 `keyword`。此外，用文档作为 `like` 输入时，必须启用 `_source`，或者字段已存储，或者已存储词项向量。为了加快分析速度，在索引时存储词项向量会有帮助。

例如，如果希望对 `title` 和 `tags.raw` 字段执行 MLT，可以在索引时显式存储它们的词项向量。仍然可以对 `description` 和 `tags` 字段执行 MLT，因为 `_source` 默认启用，但这些字段的分析不会获得加速。

## 参数

唯一必需的参数是 `like`，其余参数都有合理的默认值。参数分为三类：指定文档输入的参数、控制词项选择的参数，以及控制查询构造的参数。

### 文档输入参数

- `like`

  （必需，字符串或字符串/对象数组）MLT 查询唯一必需的参数，语法灵活，用户可以指定自由文本和/或单个或多个文档。指定文档的语法与 Multi GET API 类似。指定文档时，文本从字段中获取，除非在每个文档请求中另行覆盖。文本由字段上的分析器进行分析，也可以覆盖该分析器；覆盖分析器的语法与 Term Vectors API 的 `per_field_analyzer` 参数类似。此外，还支持人工文档，以便提供不一定存在于索引中的文档。

- `unlike`

  （可选，字符串或字符串/对象数组）与 `like` 配合使用，避免从选定的文档集中选取词项。换句话说，可以要求“像 Apple 但 unlike cake crumble tree”的文档。语法与 `like` 相同。

- `fields`

  （可选，字符串数组）从中获取并分析文本的字段列表。默认取索引设置 `index.query.default_field` 的值，而该设置默认为 `*`。`*` 匹配所有可用于词条级查询的字段，不包括元数据字段。

### 词项选择参数

- `max_query_terms`

  （可选，整数）将被选中的查询词项的最大数量。增大该值会以牺牲查询执行速度为代价提高准确度。默认为 `25`。

- `min_term_freq`

  （可选，整数）最小词频，低于该值的词项将从输入文档中被忽略。默认为 `2`。

- `min_doc_freq`

  （可选，整数）最小文档频率，低于该值的词项将从输入文档中被忽略。默认为 `5`。

- `max_doc_freq`

  （可选，整数）最大文档频率，高于该值的词项将从输入文档中被忽略。可用于忽略停用词等高频词。默认为 `Integer.MAX_VALUE`（`2147483647`）。

- `min_word_length`

  （可选，整数）最小词长，低于该值的词项将被忽略。默认为 `0`。

- `max_word_length`

  （可选，整数）最大词长，高于该值的词项将被忽略。默认无上限（`0`）。

- `stop_words`

  （可选，字符串数组）停用词数组。该集合中的任何词都被视为“无意义”并被忽略。如果分析器允许停用词，你可能希望明确告诉 MLT 忽略它们，因为就文档相似度而言，可以合理地认为“停用词永远没有意义”。

- `analyzer`

  （可选，字符串）用于分析自由文本的分析器。默认为 `fields` 中第一个字段关联的分析器。

### 查询构造参数

- `minimum_should_match`

  （可选，字符串或整数）析取查询构造完成后，该参数控制必须匹配的词项数量。语法与 minimum_should_match 参数相同。默认为 `"30%"`。

- `fail_on_unsupported_field`

  （可选，布尔值）当指定的字段中有任何字段不属于支持的类型（`text` 或 `keyword`）时，控制查询是否失败（抛出异常）。设为 `false` 可忽略该字段并继续处理。默认为 `true`。

- `boost_terms`

  （可选，数字）构造出的查询中每个词项都可以按其 tf-idf 分数进一步提升。该参数设置启用此功能时使用的提升因子。默认为 `0`（禁用）；任何其他正值都会以给定的提升因子启用词项提升。

- `include`

  （可选，布尔值）指定输入文档是否也包含在返回的搜索结果中。默认为 `false`。

- `boost`

  （可选，数字）设置整个查询的提升值。默认为 `1.0`。

## 替代方案

如果希望对相似文档查询的构造过程有更多控制，可以考虑编写自定义客户端代码，把从示例文档中选出的词项按所需设置组装成布尔查询。more_like_this 中从文本里挑选“有意义”词的逻辑也可以通过 TermVectors API 获得。例如，借助 termvectors API，可以向用户展示文档文本中的主题关键词供其选择，让用户挑选自己感兴趣的词进一步下钻，而不是使用 more_like_this 那种更偏“黑盒”的匹配方式。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-mlt-query.html)
