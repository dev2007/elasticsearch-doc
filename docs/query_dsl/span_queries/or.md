# Span or 查询（Span or query）

`span_or` 查询匹配其 span 子句的**并集**，即文档只要满足任意一个 span 子句就会被匹配。

## 示例

```bash
GET /_search
{
  "query": {
    "span_or" : {
      "clauses" : [
        { "span_term" : { "field" : "value1" } },
        { "span_term" : { "field" : "value2" } },
        { "span_term" : { "field" : "value3" } }
      ]
    }
  }
}
```

## 参数

- `clauses`

  （必需，span query 数组）一个或多个其他 span 类型查询组成的列表。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-span-or-query.html)
