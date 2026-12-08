# Span term 查询（Span term query）

`span_term` 查询匹配包含某个 term 的 span（位置跨度），是 span 查询体系中的基础查询，可用于构造更复杂的 span 查询。

## 示例

基本写法：

```bash
GET /_search
{
  "query": {
    "span_term": {
      "user.id": "kimchy"
    }
  }
}
```

使用 `value` 和 `boost`：

```bash
GET /_search
{
  "query": {
    "span_term": {
      "user.id": {
        "value": "kimchy",
        "boost": 2.0
      }
    }
  }
}
```

使用 `term` 和 `boost`（`term` 与 `value` 作用相同）：

```bash
GET /_search
{
  "query": {
    "span_term": {
      "user.id": {
        "term": "kimchy",
        "boost": 2.0
      }
    }
  }
}
```

## 参数

- `<field>`：要查询的字段名。
- `value` / `term`：要匹配的 term 值。
- `boost`：可选，提升查询相关性评分。

## 与其他 term 查询的区别

| 查询类型 | 主要区别 |
|---|---|
| `span_term` | 属于 span query，匹配“包含某个 term 的位置跨度”，强调位置/跨度语义，可组合复杂 span 查询 |
| `term` | 普通精确 term 查询，只判断字段是否包含该精确值，不表达位置、顺序或邻近关系 |
| `terms` | 查询多个精确 term 值，同样不提供 span/position 组合能力 |
| `match_phrase` | 关注多个词项按顺序组成短语；`span_term` 只匹配单个 term，但可作为构造短语、邻近、顺序等 span 查询的基础单元 |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-term-query.html)
