# rewrite 参数（rewrite parameter）

该参数只面向专家用户。修改它的值可能影响搜索性能和相关性。

Elasticsearch 内部使用 Apache Lucene 支撑索引和搜索。以下查询以其原始形式无法被 Lucene 执行：

- `fuzzy`
- `prefix`
- `query_string`
- `regexp`
- `wildcard`

为了执行这些查询，Lucene 会把它们改写成更简单的形式，例如 bool 查询或位集（bit set）。

`rewrite` 参数决定：

- Lucene 如何为每个匹配文档计算相关性评分。
- Lucene 是把原始查询改为 bool 查询还是位集。
- 如果改为 bool 查询，其中包含哪些 term 查询子句。

## 有效值

### `constant_score_blended`（默认）

为每个文档赋予等于 `boost` 参数值的关系评分。

该方法对开销最大的词项保持类似 bool 查询的实现，同时把开销较小的词项预处理为过滤器位集。

该方法可能导致生成的 bool 查询超过 `indices.query.bool.max_clause_count` 设置的子句数量上限。如果查询超过该上限，Elasticsearch 会返回错误。

### `constant_score`

当匹配词项较少时使用 `constant_score_boolean` 方法，否则该方法按顺序查找所有匹配词项，并使用位集返回匹配文档。

### `constant_score_boolean`

为每个文档赋予等于 `boost` 参数值的关系评分。

该方法把原始查询改为 bool 查询，该 bool 查询对每个匹配词项包含一个 `should` 子句和 term 查询。

该方法可能导致最终的 bool 查询超过 `indices.query.bool.max_clause_count` 设置的子句数量上限。如果查询超过该上限，Elasticsearch 会返回错误。

### `scoring_boolean`

为每个匹配文档计算相关性评分。

该方法把原始查询改为 bool 查询，该 bool 查询对每个匹配词项包含一个 `should` 子句和 term 查询。

该方法可能导致最终的 bool 查询超过 `indices.query.bool.max_clause_count` 设置的子句数量上限。如果查询超过该上限，Elasticsearch 会返回错误。

### `top_terms_blended_freqs_N`

计算每个匹配文档的相关性评分时，假定所有词项具有相同的词频，该词频取所有匹配词项中的最大词频。

该方法把原始查询改为 bool 查询，该 bool 查询对每个匹配词项包含一个 `should` 子句和 term 查询。

最终的 bool 查询只包含评分最高的前 N 个词项的 term 查询。

可以用该方法避免超过 `indices.query.bool.max_clause_count` 设置的子句数量上限。

### `top_terms_boost_N`

为每个匹配文档赋予等于 `boost` 参数值的关系评分。

该方法把原始查询改为 bool 查询，该 bool 查询对每个匹配词项包含一个 `should` 子句和 term 查询。

最终的 bool 查询只包含前 N 个词项的 term 查询。

可以用该方法避免超过 `indices.query.bool.max_clause_count` 设置的子句数量上限。

### `top_terms_N`

为每个匹配文档计算相关性评分。

该方法把原始查询改为 bool 查询，该 bool 查询对每个匹配词项包含一个 `should` 子句和 term 查询。

最终的 bool 查询只包含评分最高的前 N 个词项的 term 查询。

可以用该方法避免超过 `indices.query.bool.max_clause_count` 设置的子句数量上限。

## rewrite 参数的性能考量

对于大多数用途，建议使用 `constant_score_blended`、`constant_score`、`constant_score_boolean` 或 `top_terms_boost_N` 这几种 rewrite 方法。

其他方法会计算相关性评分，这些评分计算通常开销很大，而且不会改善查询结果。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-multi-term-rewrite.html)
