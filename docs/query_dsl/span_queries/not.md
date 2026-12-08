# Span not 查询（Span not query）

`span_not` 查询会移除满足以下情况的匹配项：

- 与另一个 span query 的匹配重叠；
- 位于另一个 span query 之前指定数量的 token 范围内（由 `pre` 控制）；
- 位于另一个 span query 之后指定数量的 token 范围内（由 `post` 控制）。

`include` 和 `exclude` 子句可以是任意 span 类型查询：

- `include`：指定要被过滤的主 span query 匹配。
- `exclude`：指定其匹配不能与 `include` 返回的匹配重叠的 span query。

## 示例

以下示例保留所有包含 `hoya` 的匹配，但排除 `la` 位于其前面（即 `la hoya`）的匹配：

```bash
GET /_search
{
  "query": {
    "span_not": {
      "include": {
        "span_term": { "field1": "hoya" }
      },
      "exclude": {
        "span_near": {
          "clauses": [
            { "span_term": { "field1": "la" } },
            { "span_term": { "field1": "hoya" } }
          ],
          "slop": 0,
          "in_order": true
        }
      }
    }
  }
}
```

## 参数

- `include`

  （必需，span query）要过滤的主 span 查询。其匹配会被保留，除非被 `exclude` 排除。

- `exclude`

  （必需，span query）其匹配不能与 `include` 匹配重叠的 span 查询。若二者重叠，则该 `include` 匹配会被移除。

- `pre`

  （可选，整数）在 `include` span **之前**指定数量的 token 范围内，不允许与 `exclude` span 重叠。默认 `0`。

- `post`

  （可选，整数）在 `include` span **之后**指定数量的 token 范围内，不允许与 `exclude` span 重叠。默认 `0`。

- `dist`

  （可选，整数）在 `include` span **内部**指定数量的 token 范围内，不允许与 `exclude` span 重叠。等价于同时设置 `pre` 和 `post`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-not-query.html)
