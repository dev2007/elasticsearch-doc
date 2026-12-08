# SQL Translate API（SQL Translate API）

SQL Translate API 接受 JSON 文档中的 SQL，并将其转换为原生 Elasticsearch 查询。例如：

```http
POST /_sql/translate
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 10
}
```

返回：

```json
{
  "size": 10,
  "_source": false,
  "fields": [
    {
      "field": "author"
    },
    {
      "field": "name"
    },
    {
      "field": "page_count"
    },
    {
      "field": "release_date",
      "format": "strict_date_optional_time_nanos"
    }
  ],
  "sort": [
    {
      "page_count": {
        "order": "desc",
        "missing": "_first",
        "unmapped_type": "short"
      }
    }
  ],
  "track_total_hits": -1
}
```

这就是 SQL 为提供结果而运行的请求。在本例中，SQL 将使用 scroll API。如果结果包含聚合，SQL 则会使用普通的 search API。

请求体接受与 SQL 搜索 API 相同的参数，但不包括 `cursor`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-translate.html)
