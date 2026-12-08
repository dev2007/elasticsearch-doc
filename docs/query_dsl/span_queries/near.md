# Span near 查询（Span near query）

`span_near` 查询匹配彼此接近的 span。

可以指定：

- `slop`：允许的最大中间未匹配位置数。
- `in_order`：是否要求匹配项按顺序出现。

## 示例

```bash
GET /_search
{
  "query": {
    "span_near": {
      "clauses": [
        { "span_term": { "field": "value1" } },
        { "span_term": { "field": "value2" } },
        { "span_term": { "field": "value3" } }
      ],
      "slop": 12,
      "in_order": false
    }
  }
}
```

该查询在 `field` 字段中查找 `value1`、`value2`、`value3` 三个词项的 span，允许它们之间最多间隔 12 个未匹配位置，且不要求按顺序出现。

## 参数

- `clauses`

  （必需，span query 数组）一个或多个 span 类型查询组成的列表。

- `slop`

  （必需，整数）控制 clause 之间允许出现的最大未匹配位置数，即“接近程度”的容忍范围。

- `in_order`

  （可选，布尔值）是否要求 clauses 按顺序匹配。示例中为 `false`，表示不要求顺序。

## 与 match_phrase 的区别

| 对比项 | `span_near` | `match_phrase` |
|---|---|---|
| 查询层级 | 底层 span 查询，控制更精细 | 常用全文短语查询，使用更简单 |
| 基本单位 | 多个 span 查询 clause（如 `span_term`、`span_or`） | 查询文本分析后的词项序列 |
| 是否分析查询词 | `span_term` 通常为精确 term 匹配 | 使用字段分析器分析查询文本 |
| 顺序控制 | 通过 `in_order` 明确控制 | 默认要求顺序，`slop` 可放宽 |
| 距离控制 | `slop` 为 clause span 间最大未匹配位置数 | `slop` 为短语中词项可移动/容忍的位置范围 |
| 组合能力 | 可组合复杂 span 查询，适合精细位置控制 | 适合普通短语匹配 |

当 `slop: 0` 且 `in_order: true` 并由精确词项组成时，`span_near` 的行为接近短语匹配。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-near-query.html)
