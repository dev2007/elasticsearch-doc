# Match all 查询（Match all query）

`match_all` 是最简单的查询，它会匹配所有文档，并为所有文档分配相同的评分：`_score` 默认为 `1.0`。

## 示例

```bash
GET /_search
{
    "query": {
        "match_all": {}
    }
}
```

## boost 参数

`_score` 可以通过 `boost` 参数修改。例如使用 `boost: 1.2`：

```bash
GET /_search
{
  "query": {
    "match_all": { "boost" : 1.2 }
  }
}
```

## Match none 查询

`match_none` 是 `match_all` 的反义查询，不匹配任何文档：

```bash
GET /_search
{
  "query": {
    "match_none": {}
  }
}
```

## 评分机制

- `match_all` 匹配所有文档，未设置 `boost` 时所有文档的 `_score` 都是 `1.0`。
- 设置 `boost` 后，`_score` 会受该参数影响。
- `match_none` 不匹配任何文档，因此不产生匹配文档的评分。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-match-all-query.html)
