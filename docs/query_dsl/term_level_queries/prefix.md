# Prefix 查询（Prefix query）

`prefix` 查询返回在指定字段中包含以指定前缀开头的词项的文档。

## 示例

以下搜索返回 `user.id` 字段中包含以 `ki` 开头的词项的文档：

```bash
GET /_search
{
  "query": {
    "prefix": {
      "user.id": {
        "value": "ki"
      }
    }
  }
}
```

## 顶层参数

- `<field>`

  （必需，对象）要搜索的字段。

`<field>` 的参数：

- `value`

  （必需，字符串）希望在指定字段中查找的词项起始字符。

- `rewrite`

  （可选，字符串）用于重写查询的方法。

- `case_insensitive`

  （可选，布尔值，自 7.10.0 起引入）设为 `true` 时，允许 `value` 与索引字段值进行 ASCII 大小写不敏感匹配。默认为 `false`，此时匹配是否区分大小写取决于底层字段的映射。

## 简短语法

可以合并 `<field>` 和 `value` 简化查询：

```bash
GET /_search
{
  "query": {
    "prefix": {
      "user": "ki"
    }
  }
}
```

## 使用 index_prefixes 加速

可以使用 `index_prefixes` 映射参数加速 prefix 查询。启用后，Elasticsearch 会按配置将前缀索引到一个单独的字段中，从而更高效地执行 prefix 查询，代价是索引体积变大。

## 允许昂贵查询

如果 `search.allow_expensive_queries` 设为 `false`，prefix 查询不会执行。

但如果启用了 `index_prefixes`，Elasticsearch 会构建一个优化后的查询，该查询不视为慢查询，即使 `search.allow_expensive_queries` 为 `false` 也会执行。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-prefix-query.html)
