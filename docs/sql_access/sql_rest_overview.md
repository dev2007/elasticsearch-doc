# SQL REST API 概览（Overview）

SQL 搜索 API 接受 JSON 文档中的 SQL，执行它并返回结果。例如：

```http
POST /_sql?format=txt
{
  "query": "SELECT * FROM library ORDER BY page_count DESC LIMIT 5"
}
```

返回内容类似：

```text
     author      |        name        |  page_count   | release_date
-----------------+--------------------+---------------+------------------------
Peter F. Hamilton|Pandora's Star      |768            |2004-03-02T00:00:00.000Z
Vernor Vinge     |A Fire Upon the Deep|613            |1992-06-01T00:00:00.000Z
Frank Herbert    |Dune                |604            |1965-06-01T00:00:00.000Z
Alastair Reynolds|Revelation Space    |585            |2000-03-15T00:00:00.000Z
James S.A. Corey |Leviathan Wakes     |561            |2011-06-02T00:00:00.000Z
```

## 使用 Kibana Console

如果使用 Kibana Console（强烈推荐），在构造查询时可以利用三个引号 `"""`。它不仅能自动转义查询字符串中的双引号（`"`），还支持多行书写。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-rest-overview.html)
