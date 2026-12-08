# 使用 Elasticsearch Query DSL 过滤（Filtering using Elasticsearch Query DSL）

可以通过 `filter` 参数指定标准 Elasticsearch Query DSL 查询，从而过滤 SQL 将要处理的结果。

```http
POST /_sql?format=txt
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "filter": {
    "range": {
      "page_count": {
        "gte" : 100,
        "lte" : 200
      }
    }
  },
  "fetch_size": 5
}
```

返回：

```text
    author     |                name                |  page_count   | release_date
---------------+------------------------------------+---------------+------------------------
Douglas Adams  |The Hitchhiker's Guide to the Galaxy|180            |1979-10-12T00:00:00.000Z
```

标准 Query DSL 过滤还有一个实用但不那么直观的用途：按指定路由键搜索文档。由于 Elasticsearch SQL 不支持路由参数，可以改为对 `_routing` 字段指定 `terms` 过滤：

```http
POST /_sql?format=txt
{
  "query": "SELECT * FROM library",
  "filter": {
    "terms": {
      "_routing": ["abc"]
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-rest-filtering.html)
