# 全文查询（Full text queries）

全文查询使你能够搜索经过分析的文本字段，例如电子邮件正文。查询字符串会使用与字段在索引时相同的分析器进行处理。

本组查询包括：

- [Intervals 查询](./intervals)：一种全文查询，可精细控制匹配项的顺序和邻近度。
- [Match 查询](./match)：执行全文查询的标准查询，包括模糊匹配、短语匹配或邻近匹配。
- [Match boolean prefix 查询](./match_bool_prefix)：创建一个 `bool` 查询，除最后一个词项按前缀查询匹配外，其余每个词项都按 `term` 查询匹配。
- [Match phrase 查询](./match_phrase)：与 `match` 查询类似，但用于匹配精确短语或词语邻近匹配。
- [Match phrase prefix 查询](./match_phrase_prefix)：与 `match_phrase` 查询类似，但会对最后一个词执行通配符搜索。
- [Multi-match 查询](./multi_match)：`match` 查询的多字段版本。
- [Combined fields 查询](./combined_fields)：跨多个字段进行匹配，效果如同这些字段被索引为一个组合字段。
- [Query string 查询](./query_string)：支持紧凑的 Lucene 查询字符串语法，可在单个查询字符串中指定 `AND`、`OR`、`NOT` 条件和多字段搜索。仅适合高级用户使用。
- [Simple query string 查询](./simple_query_string)：`query_string` 语法的更简单、更健壮版本，适合直接暴露给用户使用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/full-text-queries.html)
