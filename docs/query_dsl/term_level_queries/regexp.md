# Regexp 查询（Regexp query）

`regexp` 查询返回包含与正则表达式匹配的词项的文档。

正则表达式通过使用占位字符（称为操作符）来匹配数据模式。支持的操作符列表参见 Regular expression syntax。

## 示例

以下搜索返回 `user.id` 字段中包含任意以 `k` 开头、以 `y` 结尾的词项的文档。`.*` 操作符匹配任意长度的字符（包括零个字符），因此可匹配 `ky`、`kay`、`kimchy`：

```bash
GET /_search
{
  "query": {
    "regexp": {
      "user.id": {
        "value": "k.*y",
        "flags": "ALL",
        "case_insensitive": true,
        "max_determinized_states": 10000,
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

  （必需，字符串）要在指定字段中查找词项的正则表达式。支持的运算符参见 Regular expression syntax。

  注意：

  - 正则表达式默认限制为 **1000 个字符**，可通过 `index.max_regex_length` 设置修改。
  - `regexp` 查询的性能可能因正则表达式而异。为提高性能，应避免使用没有前缀或后缀的通配模式，例如 `.*` 或 `.*?+`。

- `flags`

  （可选，字符串）为正则表达式启用可选操作符。有效值参见 Regular expression syntax 的 Optional operators 部分。

- `case_insensitive`

  （可选，布尔值，自 7.10.0 起引入）设为 `true` 时，允许正则表达式值与索引字段值进行不区分大小写的匹配。默认 `false`，此时匹配是否区分大小写取决于底层字段映射。

- `max_determinized_states`

  （可选，整数）查询所需的最大自动机状态数，默认 `10000`。

  Elasticsearch 内部使用 Apache Lucene 解析正则表达式。Lucene 会将每个正则转换为一个有限自动机，其中包含一定数量的确定化状态。`max_determinized_states` 可防止转换过程意外消耗过多资源。复杂正则表达式可能需要提高该限制。

- `rewrite`

  （可选，字符串）用于重写查询的方法。有效值参见 rewrite 参数文档。

## 注意事项

如果 `search.allow_expensive_queries` 设为 `false`，则不会执行 `regexp` 查询。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-regexp-query.html)
