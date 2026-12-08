# Span within 查询（Span within query）

`span_within` 查询返回被另一个 span 查询包围的匹配，即判断一个较短的 span 是否完全位于另一个 span 范围内。

## 示例

```bash
GET /_search
{
  "query": {
    "span_within": {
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
- `big` 匹配 `field1` 中距离不超过 5、顺序为 `bar` 后跟 `baz` 的 span。
- 查询返回那些被 `big` 包围的 `foo` span。

## 参数

- `little`

  （必需，span query）内层 span 查询，即被包含的 span。返回的匹配 span 来自 `little`。

- `big`

  （必需，span query）外层 span 查询，即包含 `little` 的 span。

二者都可以是任意 span 类型查询。

## 与 span_containing 的区别

| 查询 | 关注点 | 返回的 span |
|---|---|---|
| `span_within` | 内层 span 是否被外层 span 包围 | 返回 `little` 中位于 `big` 内的 span |
| `span_containing` | 外层 span 是否包含内层 span | 返回 `big` 中包含 `little` 的 span |

简单理解：`span_within` 是“小的在大的里面，返回小的”；`span_containing` 是“大的包含小的，返回大的”。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-within-query.html)
