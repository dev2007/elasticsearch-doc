# Query string 查询（Query string query）

`query_string` 查询使用 Lucene query string 语法，返回匹配查询的文档。

## 示例

以下查询在 `content` 字段中匹配 `this AND that OR thus`：

```bash
GET /_search
{
  "query": {
    "query_string": {
      "default_field": "content",
      "query": "this AND that OR thus"
    }
  }
}
```

也可以同时查询多个字段：

```bash
GET /_search
{
  "query": {
    "query_string": {
      "fields": ["content", "name.*^5"],
      "query": "this AND that OR thus"
    }
  }
}
```

## 顶层参数

- `query`

  （必需，字符串）要执行的查询字符串，使用 Lucene query string 语法。

- `default_field`

  （可选，字符串）如果查询字符串中未指定字段，则搜索该默认字段。默认值为 `*`。

- `fields`

  （可选，字符串数组）要查询的字段数组。支持通配符。字段可用 `^` 设置 boost。如果未指定，则使用 `default_field`。

- `analyzer`

  （可选，字符串）用于将查询字符串解析为词项的分析器。默认使用字段映射中定义的分析器。

- `quote_analyzer`

  （可选，字符串）用于分析被引号包围的短语的分析器。默认使用 `analyzer` 或字段的搜索分析器。

- `operator`

  （可选，字符串）在没有显式操作符时用于解释查询文本的布尔逻辑：`OR`（默认）或 `AND`。

- `minimum_should_match`

  （可选，字符串）文档被返回前必须匹配的 optional clause 最小数量。

- `allow_leading_wildcard`

  （可选，布尔值）是否允许 `*` 或 `?` 作为查询字符串的第一个字符，默认 `true`。

- `analyze_wildcard`

  （可选，布尔值）是否分析通配符和前缀查询，默认 `false`。如果为 `true`，会尽可能分析通配符项，但前缀查询只分析前缀部分。

- `auto_generate_phrase_queries`

  （已弃用，布尔值）已弃用，请改用 `quote_analyzer` 和 `type` 参数相关设置。

- `max_determinized_states`

  （可选，整数）Lucene 将正则查询转换为自动机时允许的最大状态数，默认 `10000`。

- `lowercase_expanded_terms`

  （已弃用，布尔值）已弃用且无效。

- `enable_position_increments`

  （已弃用，布尔值）已弃用且无效。

- `fuzziness`

  （可选，字符串）允许的最大编辑距离。

- `fuzzy_prefix_length`

  （可选，整数）模糊查询中保持不变的起始字符数量，默认 `0`。

- `fuzzy_max_expansions`

  （可选，整数）模糊查询扩展到的最大 term 数量，默认 `50`。

- `fuzzy_rewrite`

  （可选，字符串）用于重写模糊查询的方法。

- `phrase_slop`

  （可选，整数）短语查询中允许的词项最大位置间隔，默认 `0`。

- `boost`

  （可选，浮点数）降低或提高查询的相关性分数，默认 `1.0`。

- `rewrite`

  （可选，字符串）用于重写查询的方法。

- `timezone`

  （可选，字符串）在进行日期范围查询时用于日期转换的时区，默认是 UTC。

- `default_operator`

  （可选，字符串）已废弃的 `operator` 别名。

- `lenient`

  （可选，布尔值）如果为 `true`，忽略格式错误，默认 `false`。

- `quote_field_suffix`

  （可选，字符串）附加到引号包围文本的字段后缀，用于指定不同的分析方式。例如后缀 `.exact` 会让 `"quick brown fox"` 对 `body.exact` 字段执行精确短语查询。

- `escape`

  （可选，布尔值）是否开启反斜杠转义，默认 `false`。

- `split_on_whitespace`

  （可选，布尔值）为 `true` 时只按空格拆分查询，不解析特殊语法。默认 `false`。

- `analyze_wildcard`

  （可选，布尔值）是否分析通配符词项，默认 `false`。

- `type`

  （可选，字符串）用于构造多词查询的方式：`best_fields`、`most_fields`、`cross_fields`、`phrase`、`phrase_prefix`。

## Lucene query string 语法简述

`query_string` 支持丰富的语法：

- 字段限定：`title:(quick brown)`
- 通配符：`qu?ck bro*`
- 正则：`/joh?n(ath[oa]n)/`
- 模糊：`quikc~ brwn~ foks~`
- 邻近/短语：`"quick brown"~5`
- 范围：`date:[2012-01-01 TO 2012-12-31]`
- 算术范围：`count:[1 TO 5}`
- 优先级与分组：`(quick brown) OR fox`
- 布尔操作符：`AND`、`OR`、`NOT`、`+`、`-`

:::::warning 警告
如果查询字符串来自用户输入，应谨慎处理。Lucene query string 语法非常强大，用户可以构造导致集群负载过高甚至泄露信息的查询。

建议使用 `simple_query_string` 处理用户输入，或采用更简单的 `match` 查询。
:::::

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-query-string-query.html)
