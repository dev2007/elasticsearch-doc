# Span multi-term 查询（Span multi-term query）

`span_multi` 查询允许把一个 multi-term query 包装为 span query，使其可以作为 span query 嵌套使用。

可包装的 multi-term query 类型：

- `wildcard`
- `fuzzy`
- `prefix`
- `range`
- `regexp`

## 子句数量限制

如果 `span_multi` 匹配的 term 数量超过 `indices.query.bool.max_clause_count` 搜索设置，会遇到 too many clauses failure。

为避免无界展开，可以：

1. 将 multi-term query 的 rewrite method 设为 `top_terms_*` rewrite。
2. 如果只在 `prefix` 查询上使用 `span_multi`，可启用 `text` 字段的 `index_prefixes` 字段选项。这样字段上的 prefix query 会被重写为匹配已索引前缀的单个 term query。

## 参数

- `match`

  （必需，query object）内部被包装的 multi-term query。注意这里的 `match` **不是**独立的 `match` 查询，而是用于指定被包装查询的参数；其中可放 `prefix`、`wildcard`、`fuzzy`、`range` 或 `regexp` 查询。boost 可放在被包装的查询内部。

## 示例

基本 `prefix` 查询：

```bash
GET /_search
{
  "query": {
    "span_multi": {
      "match": {
        "prefix": {
          "user.id": {
            "value": "ki"
          }
        }
      }
    }
  }
}
```

带 boost 的 `prefix` 查询：

```bash
GET /_search
{
  "query": {
    "span_multi": {
      "match": {
        "prefix": {
          "user.id": {
            "value": "ki",
            "boost": 1.08
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-multi-term-query.html)
