# Multi-match 查询（Multi-match query）

`multi_match` 查询允许在多个字段上执行 `match` 查询。

字段可以通过多种方式指定：

- 使用字段名的数组
- 使用通配符模式
- 使用字段别名

## 工作方式

`multi_match` 查询的行为取决于其 `type` 参数，`type` 的取值决定了查询的构建方式以及得分方式。

## 示例

以下示例在每个字段上以 OR 方式匹配词项，并合并每个字段的分数：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "this is a test",
      "fields": [ "subject", "message" ]
    }
  }
}
```

## `type` 参数的行为

- `best_fields`（默认）

  查找在任何单个字段中匹配得最好的文档，并对最佳字段的分数以及每个匹配字段的一小部分分数进行组合。参阅 `tie_breaker` 参数。

- `most_fields`

  查找在多个字段中匹配的文档，并合并每个匹配字段的分数。

- `cross_fields`

  采用以词项为中心的方式：将具有相同分析器的字段视为一个大字段，对每个词项在所有字段中查找最佳匹配。

- `phrase`

  在多个字段上运行 `match_phrase` 查询，并对每个字段的最佳匹配分数取最大值。

- `phrase_prefix`

  在多个字段上运行 `match_phrase_prefix` 查询，并对每个字段的最佳匹配分数取最大值。

## 顶层参数

- `query`

  （必需，字符串）要在指定字段中查找的文本。

- `fields`

  （必需，字符串数组）要搜索的字段列表。支持通配符。默认列出所有字段。

- `type`

  （可选，字符串）`multi_match` 查询的类型。有效值：`best_fields`、`most_fields`、`cross_fields`、`phrase`、`phrase_prefix`。

- `tie_breaker`

  （可选，浮点数）用于提高在多个字段上匹配的文档的相关性分数。取值范围 `0.0` 到 `1.0`。默认 `0.0`。

  当 `type` 为 `best_fields` 或 `phrase` 时：

  - 最匹配字段的分数被用作 `_score`。
  - 每个额外匹配字段的分数会乘以 `tie_breaker` 后加到最佳分数上。

  因此查询匹配多个字段时，`tie_breaker` 允许兼顾其他字段的相关性。

  当 `tie_breaker` 大于 `0.0` 时，`multi_match` 查询会包装 `dis_max` 查询而不是 `bool` 查询，查询策略也会略有不同。

- `boost`

  （可选，浮点数）降低或提高查询的相关性分数，默认 `1.0`。`0` 到 `1.0` 降低分数，大于 `1.0` 提高分数。

- `auto_generate_synonyms_phrase_query`

  （可选，布尔值）是否自动为多词同义词创建 phrase 查询，默认 `true`。

- `operator`

  （可选，字符串）解释查询文本中的布尔逻辑：`OR`（默认）或 `AND`。

  注意：此参数不适用于 `phrase` 和 `phrase_prefix` 类型。

- `minimum_should_match`

  （可选，字符串）文档被返回前必须匹配的 term 最小数量。注意：此参数不适用于 `phrase` 和 `phrase_prefix` 类型。

- `analyzer`

  （可选，字符串）用于分析查询文本的分析器。默认使用字段映射中配置的分析器。

- `fuzziness`

  （可选，字符串）允许的最大编辑距离（仅部分 `type` 支持）。

- `max_expansions`

  （可选，整数）查询扩展到的最大 term 数量，默认 `50`。

- `prefix_length`

  （可选，整数）模糊匹配时保持不变的起始字符数量，默认 `0`。

- `fuzzy_transpositions`

  （可选，布尔值）模糊匹配时是否允许相邻字符交换，默认 `true`。

- `fuzzy_rewrite`

  （可选，字符串）用于重写查询的方法。

- `lenient`

  （可选，布尔值）如果为 `true`，忽略基于格式的错误，默认 `false`。

- `zero_terms_query`

  （可选，字符串）当分析器移除所有 token 时的行为：`none`（默认）或 `all`。

- `cutoff_frequency`

  （可选，浮点数）指定绝对或相对频率，高于该频率的高频 term 会被移到可选的 should 子句中。

## best_fields

`best_fields` 是最常用的 `multi_match` 类型，它会查找在任何单个字段中匹配得最好的文档。

使用 `tie_breaker`：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "brown fox",
      "type": "best_fields",
      "fields": [ "subject", "message" ],
      "tie_breaker": 0.3
    }
  }
}
```

如果指定字段也支持 boost，可通过 `^` 语法设置：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "quick brown fox",
      "fields": [ "subject^3", "message" ]
    }
  }
}
```

注意：如果未指定 `type`，`multi_match` 默认使用 `best_fields`。

## most_fields

`most_fields` 会查找在多个字段中匹配的文档，并合并所有匹配字段的分数。以下查询中，`subject` 和 `message` 字段都参与评分：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "quick brown fox",
      "type": "most_fields",
      "fields": [ "subject", "message" ]
    }
  }
}
```

## cross_fields

`cross_fields` 采用以词项为中心的方式。多个字段如果有相同的分析器，会被视为一个大字段，查询词项可以分布在这些字段中。

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "will smith",
      "type": "cross_fields",
      "operator": "and",
      "fields": [ "first_name", "last_name" ]
    }
  }
}
```

上述查询会匹配 `Will Smith`，因为两个词项分别出现在不同字段中。

`cross_fields` 的字段 boost 会影响每个字段中词项的贡献。如果两个字段的 boost 都是 `1.0`，则每个词项的贡献相同；提高 `first_name` 的 boost 会让第一个名字的分布更重要。

## phrase 与 phrase_prefix

`phrase` 和 `phrase_prefix` 类型会分析查询文本，然后对每个字段应用 `match_phrase` 或 `match_phrase_prefix`，再取最高分：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "quick brown fox",
      "type": "phrase",
      "fields": [ "subject", "message" ]
    }
  }
}
```

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "quick brown f",
      "type": "phrase_prefix",
      "fields": [ "subject", "message" ]
    }
  }
}
```

注意：`phrase` 和 `phrase_prefix` 类型不支持 `analyzer`、`fuzziness`、`prefix_length`、`max_expansions` 等参数。

## tie_breaker 参数

`best_fields` 类型取最匹配字段的分数作为最终结果。`tie_breaker` 可让其他匹配字段也贡献部分分数：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "quick brown fox",
      "type": "best_fields",
      "fields": [ "subject", "message" ],
      "tie_breaker": 0.3
    }
  }
}
```

最终分数计算方式：

1. 取单个最佳字段的分数。
2. 其他匹配字段分数乘以 `tie_breaker`。
3. 将上述分数相加。

## 字段别名与通配符

`fields` 支持字段名、别名和通配符模式：

```bash
GET /_search
{
  "query": {
    "multi_match" : {
      "query": "quick brown fox",
      "fields": [ "subject*", "message" ]
    }
  }
}
```

如果字段由通配符模式引入，它们会被平等对待，不能单独 boost。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-multi-match-query.html)
