# Span field masking 查询（Span field masking query）

`span_field_masking` 是一个包装器查询，让 span 查询通过“伪装”搜索字段，参与组合式的单字段 span 查询。

它可以支持通常不允许的跨字段查询，例如在不同字段上执行 `span_near` 或 `span_or`。

该查询常与 **multi-fields** 一起使用：同一份内容可以用不同分析器索引，例如：

- `text`：使用 standard analyzer，按词切分
- `text.stems`：使用 english analyzer，进行词干化

## 参数

- `query`

  （必需，span query object）要包装的 span 查询。该查询实际针对被 masking 的字段（如 `text.stems`）。

- `field`

  （必需，字符串）用于伪装的目标原始字段名（如 `text`）。被包装的查询会在复合 span 查询中被当作该字段处理。

## 示例

```bash
GET /_search
{
  "query": {
    "span_near": {
      "clauses": [
        {
          "span_term": {
            "text": "quick brown"
          }
        },
        {
          "span_field_masking": {
            "query": {
              "span_term": {
                "text.stems": "fox"
              }
            },
            "field": "text"
          }
        }
      ],
      "slop": 5,
      "in_order": false
    }
  },
  "highlight": {
    "require_field_match": false,
    "fields": {
      "*": {}
    }
  }
}
```

## 注意事项

`span_field_masking` 可能产生非预期的评分和高亮行为：

- 查询返回并高亮的是 masked field，但评分和高亮使用的是**原始字段**的词项统计和偏移量。
- 若要正确高亮 masked field，需要设置 `"require_field_match": false`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-field-masking-query.html)
