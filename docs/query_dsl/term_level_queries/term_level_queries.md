# 词条级查询（Term-level queries）

可以使用**词条级查询**基于结构化数据中的精确值查找文档。结构化数据的示例包括：日期范围、IP 地址、价格或产品 ID。

与全文查询不同，词条级查询**不会分析查询词**，而是匹配字段中存储的**精确词条**。

对于设置了 `normalizer` 属性的 `keyword` 字段，词条级查询仍会对查询词进行规范化处理。

## 子页面

- [Exists 查询](./exists)：返回字段中包含任何已索引值的文档。
- [Fuzzy 查询](./fuzzy)：返回包含与搜索词相似词条的文档。Elasticsearch 使用 Levenshtein 编辑距离衡量相似性（即模糊性）。
- [IDs 查询](./ids)：根据文档 ID 返回文档。
- [Prefix 查询](./prefix)：返回指定字段中包含特定前缀的文档。
- [Range 查询](./range)：返回字段中包含指定范围内词条的文档。
- [Regexp 查询](./regexp)：返回字段中包含与正则表达式匹配词条的文档。
- [Term 查询](./term)：返回指定字段中包含精确词条的文档。
- [Terms 查询](./terms)：返回指定字段中包含一个或多个精确词条的文档。
- [Terms set 查询](./terms_set)：返回指定字段中包含最少数量精确词条的文档。可用字段或脚本定义最少匹配词条数。
- [Wildcard 查询](./wildcard)：返回字段中包含与通配符模式匹配词条的文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/term-level-queries.html)
