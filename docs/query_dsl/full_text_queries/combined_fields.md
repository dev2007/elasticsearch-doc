# Combined fields 查询（Combined fields query）

`combined_fields` 查询支持搜索多个 `text` 字段，并将这些字段的内容视为已经索引到一个组合字段中。

它采用**以词项为中心**的方式处理输入字符串：

1. 先将查询字符串分析为单个词项；
2. 然后在指定字段中查找每一个词项。

这种查询特别适用于匹配内容可能跨越多个文本字段的场景，例如文章的 `title`、`abstract` 和 `body`。

## 示例

```bash
GET /_search
{
  "query": {
    "combined_fields": {
      "query": "database systems",
      "fields": [ "title", "abstract", "body" ],
      "operator": "and"
    }
  }
}
```

## 评分机制

`combined_fields` 基于简单 BM25F 公式评分，该公式来源于论文 *The Probabilistic Relevance Framework: BM25 and Beyond*。

评分时会跨字段合并词项统计信息和集合统计信息，使评分表现得像是指定的多个字段被索引成一个单一的组合字段。

不过这种评分是一种近似实现：最终评分不会完全严格遵循 BM25F 模型。

## 字段数量限制

默认情况下，查询可包含的子句数量有限制，由 `indices.query.bool.max_clause_count` 设置控制，默认值为 `4096`。

对于 `combined_fields` 查询，子句数量按以下方式计算：

```text
字段数量 × 词项数量
```

## 按字段提升权重

字段 boost 会按照组合字段模型进行解释。例如 `title` 字段的 boost 为 `2`，评分时会像是 `title` 中的每个词项在合成的组合字段中出现了两次：

```bash
GET /_search
{
  "query": {
    "combined_fields": {
      "query": "distributed consensus",
      "fields": [ "title^2", "body" ]
    }
  }
}
```

规则：

- 可用 `^` 语法对单个字段设置 boost。
- boost 必须大于或等于 `1.0`。
- boost 可以是小数。

## 顶层参数

- `fields`

  （必需，字符串数组）要搜索的字段列表。支持通配符模式，仅支持 `text` 类型字段，所有字段必须共享相同的 search analyzer。可用 `^` 对单个字段设置 boost。

- `query`

  （必需，字符串）要在 `fields` 中搜索的文本。`combined_fields` 会在执行搜索前分析该文本。

- `auto_generate_synonyms_phrase_query`

  （可选，布尔值）如果为 `true`，对多词同义词自动创建 `match phrase` 查询。默认 `true`。

- `operator`

  （可选，字符串）解释 `query` 文本中的布尔逻辑。默认 `or`，可选 `and`：

  - `or`：`database systems` 解释为 `database OR systems`
  - `and`：`database systems` 解释为 `database AND systems`

- `minimum_should_match`

  （可选，字符串）指定文档被返回所需匹配的最少子句数量。由于 `combined_fields` 是以词项为中心的查询，该参数**按词项应用**，而不是按字段应用。

- `zero_terms_query`

  （可选，字符串）指定分析器移除所有 token 时（例如使用 `stop` filter）是否返回文档：

  - `none`（默认）：不返回任何文档。
  - `all`：返回所有文档，类似 `match_all` 查询。

## analyzer 说明

该页面没有把 `analyzer` 列为独立的顶层参数，但它在两处非常关键：

1. `fields` 中所有字段必须是 `text` 类型，且必须共享同一个 search analyzer。
2. `query` 文本在搜索前会经过分析；若分析器移除全部 token，行为由 `zero_terms_query` 决定。

## 字段组合机制

- 多个字段被视为一个合成的组合字段。
- 查询字符串先被分析成词项。
- 每个词项可以在任意一个指定字段中匹配。
- 评分时跨字段合并统计信息，模拟这些字段被索引成一个字段的效果。
- `operator` 和 `minimum_should_match` 按词项应用。

例如：

```bash
GET /_search
{
  "query": {
    "combined_fields": {
      "query": "database systems",
      "fields": [ "title", "abstract" ],
      "operator": "and"
    }
  }
}
```

其执行逻辑等价于：

```text
+(combined("database", fields:["title", "abstract"]))
+(combined("systems", fields:["title", "abstract"]))
```

即 `database` 和 `systems` 都必须出现在 `title` 或 `abstract` 中，每个词项只需在至少一个字段中出现即可。

## 与 multi_match 的比较

`combined_fields` 要求所有字段都是 `text` 类型且使用相同的 search analyzer。如果查询需要同时处理不同类型字段（如 `keyword`、数字类型），或 text 字段没有共享 analyzer，`multi_match` 更合适：

- `multi_match` 支持 text 和非 text 字段，也接受 analyzer 不同的 text 字段。
- `multi_match` 的 `best_fields` 和 `most_fields` 采用以字段为中心的视角；`cross_fields` 则以词项为中心，同样按词项应用 `operator` 和 `minimum_should_match`。
- `combined_fields` 相比 `cross_fields` 的优势在于基于 BM25F，评分更稳健、更可解释。

## 自定义相似度限制

`combined_fields` 目前只支持 BM25 similarity。使用自定义 similarity 或 per-field similarities 时查询会报错。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-combined-fields-query.html)
