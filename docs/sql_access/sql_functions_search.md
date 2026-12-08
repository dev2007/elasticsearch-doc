# 全文搜索函数（Full Text Search Functions）

Elasticsearch SQL 提供以下专用函数，把全文搜索查询的能力引入 SQL。

> [preview] `MATCH`、`MATCH_PHRASE` 和 `QUERY` 处于技术预览阶段，可能在未来版本中更改或移除。Elastic 会尽力修复问题，但技术预览功能不受正式 GA 功能的支持 SLA 约束。

## `MATCH`

**语法：**

```sql
MATCH(
    field_exp,
    constant_exp [,
    options])
```

**输入**：

- 要搜索的字段表达式。字段可以是 analyzed 字段（如 `text`）或精确字段（如 `keyword`），但不能是数值字段。
- 要匹配的字符串字面量。这里要使用字面量，因为 Elasticsearch SQL 需要对文本进行分析和转换以执行搜索。
- 可选，用分号分隔的 `key=value` 选项字符串。

**描述**：实现 Elasticsearch 的 match 查询，以全文搜索方式搜索输入字段。

支持的选项有 `analyzer`、`auto_generate_synonyms_phrase_query`、`fuzziness`、`max_expansions`、`prefix_length`、`fuzzy_transpositions`、`fuzzy_rewrite`、`operator`、`minimum_should_match`、`lenient`、`zero_terms_query`、`cutoff_frequency`、`boost`。

```sql
SELECT * FROM library WHERE MATCH(author, 'frank');
```

```sql
SELECT * FROM library WHERE MATCH(author, 'frank OR dune');
```

```sql
SELECT * FROM library WHERE MATCH(author, 'frank', 'operator=AND');
```

## `MATCH_PHRASE`

**语法：**

```sql
MATCH_PHRASE(
    field_exp,
    constant_exp [,
    options])
```

输入、选项和描述与 `MATCH` 相同，但实现的是 Elasticsearch 的 match_phrase 查询。

```sql
SELECT * FROM library WHERE MATCH_PHRASE(author, 'frank herbert');
```

## `QUERY`

**语法：**

```sql
QUERY(
    constant_exp [,
    options])
```

**输入**：

- 用查询字符串语法编写的字符串字面量。
- 可选，用分号分隔的 `key=value` 选项字符串。

**描述**：实现 Elasticsearch 的 query_string 查询，对索引中的全部字段执行全文搜索。

支持的选项有 `analyzer`、`auto_generate_phrase_queries`、`analyze_wildcard`、`default_field`、`default_operator`、`df`、`lenient`、`split_on_whitespace`、`boost`、`fuzziness`、`fuzzy_prefix_length`、`fuzzy_max_expansions`、`fuzzy_rewrite`、`phrase_slop`、`tie_breaker`、`minimum_should_match`、`rewrite`、`multi_match_type`。

```sql
SELECT * FROM library WHERE QUERY('dune');
```

```sql
SELECT * FROM library WHERE QUERY('name:dune');
```

```sql
SELECT * FROM library WHERE QUERY('name:dune AND author:"Frank Herbert"');
```

```sql
SELECT * FROM library WHERE QUERY('name:dune', 'default_field=name');
```

```sql
SELECT * FROM library WHERE QUERY('name:dune*');
```

## `SCORE`

**语法：** `SCORE()`

**输入**：无

**输出**：double 数值

**描述**：返回全文搜索查询产生的 _score（相关性评分）。只能在 `WHERE` 子句中包含全文搜索函数（如 `MATCH`、`QUERY` 等）时使用，找不到这样的查询时会失败。

```sql
SELECT SCORE(), * FROM library WHERE MATCH(name, 'dune') ORDER BY SCORE() DESC;
```

```sql
SELECT SCORE(), * FROM library WHERE QUERY('name:dune > "Frank Herbert"') ORDER BY SCORE() DESC;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-search.html)
