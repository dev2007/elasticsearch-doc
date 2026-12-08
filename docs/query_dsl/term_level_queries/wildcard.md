# Wildcard 查询（Wildcard query）

`wildcard` 查询返回包含与通配符模式匹配的 term 的文档。

通配符操作符是占位符，可匹配一个或多个字符。`*` 匹配零个或多个字符，可与普通字符组合成通配符模式。

## 示例

以下搜索返回 `user.id` 字段中包含以 `ki` 开头、以 `y` 结尾的 term 的文档，可匹配 `kiy`、`kity`、`kimchy`：

```bash
GET /_search
{
  "query": {
    "wildcard": {
      "user.id": {
        "value": "ki*y",
        "boost": 1.0,
        "rewrite": "constant_score_blended"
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

  （必需，字符串）要查找 term 的通配符模式。支持两个操作符：`?` 匹配任意一个字符，`*` 匹配零个或多个字符。

  性能提示：避免以 `*` 或 `?` 开头的模式，这类模式会增加迭代次数并可能降低搜索性能。

- `wildcard`

  （必需，字符串）`value` 的别名。如果同时指定 `value` 和 `wildcard`，查询使用请求体中最后出现的那个参数。

- `case_insensitive`

  （可选，布尔值，自 7.10.0 起引入）设为 `true` 时，允许通配符模式与索引字段值进行不区分大小写的 ASCII 匹配。默认 `false`，是否区分大小写取决于底层字段映射。

- `boost`

  （可选，浮点数）降低或提高查询的相关性评分，默认 `1.0`。

- `rewrite`

  （可选，字符串）用于重写查询的方法。

## 性能注意事项

- 避免前导通配符（如 `*abc`、`?abc`）：会增加查找匹配 term 的迭代次数。
- `*` 通配符可能非常消耗资源，尤其是前导通配符查询，应尽量减少使用。
- 可考虑使用 `n-gram tokenizer` 作为替代方案：搜索更高效，代价是索引体积增大。
- 建议先通过 `match`、`bool` 等查询缩小结果范围，再组合 wildcard 查询，减少需要处理的文档或 term 数量。
- 如果 `search.allow_expensive_queries` 设为 `false`，wildcard 查询不会执行。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-wildcard-query.html)
