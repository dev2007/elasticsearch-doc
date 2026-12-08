# Span first 查询（Span first query）

`span_first` 查询匹配出现在字段开头附近的 span。

## 示例

```bash
GET /_search
{
  "query": {
    "span_first": {
      "match": {
        "span_term": {
          "user.id": "kimchy"
        }
      },
      "end": 3
    }
  }
}
```

## 参数

- `match`

  （必需，span query object）要匹配的 span 查询，可以是任意其他 span 类型查询。上例使用 `span_term` 查询。

- `end`

  控制匹配允许的最大结束位置。上例为 `3`，表示匹配的 span 结束位置不能超过 3。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-first-query.html)
