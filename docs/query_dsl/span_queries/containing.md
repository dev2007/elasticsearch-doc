# Span containing 查询（Span containing query）

`span_containing` 查询返回包含另一个 span 查询匹配项的 span。

`big` 和 `little` 子句都可以是任意 span 类型查询。返回的是 `big` 中那些**包含 `little` 匹配项**的匹配 span。

## 示例

```bash
GET /_search
{
  "query": {
    "span_containing": {
      "little": {
        "span_term": { "field1": "foo" }
      },
      "big": {
        "span_near": {
          "clauses": [
            { "span_term": { "field1": "bar" } },
            { "span_term": { "field1": "baz" } }
          ],
          "slop": 5,
          "in_order": true
        }
      }
    }
  }
}
```

- `little` 匹配 `field1` 中的 `foo`。
- `big` 匹配 `field1` 中按顺序出现、间隔不超过 `slop: 5` 的 `bar` 和 `baz`。
- 查询返回 `big` 的匹配范围，即包含 `foo` 的 `bar ... baz` 近邻 span。

## 参数

- `little`

  （必需，span 查询）内层 span 查询，即被包含的 span。可以是任意 span 查询类型。

- `big`

  （必需，span 查询）外层 span 查询，即包含 `little` 的 span。可以是任意 span 查询类型。最终返回的是 `big` 的匹配 span。

## 与 span_within 的区别

| 查询 | 语义 | 返回的 span |
|---|---|---|
| `span_containing` | `big` 包含 `little` | 返回 `big` 的匹配 span |
| `span_within` | `little` 位于 `big` 内部 | 返回 `little` 的匹配 span |

简单理解：`span_containing` 找“外层大范围，其中含有某个小范围”；`span_within` 找“内层小范围，其位于某个大范围内部”。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-containing-query.html)
