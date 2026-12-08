# 向查询传递参数（Passing parameters to a query）

在查询条件或 HAVING 语句中使用值时，可以把值「内联」到查询字符串本身中：

```http
POST /_sql?format=txt
{
  "query": "SELECT YEAR(release_date) AS year FROM library WHERE page_count > 300 AND author = 'Frank Herbert' GROUP BY year HAVING COUNT(*) > 0"
}
```

也可以把值提取到单独的参数列表中，并在查询字符串中使用问号占位符（`?`）：

```http
POST /_sql?format=txt
{
  "query": "SELECT YEAR(release_date) AS year FROM library WHERE page_count > ? AND author = ? GROUP BY year HAVING COUNT(*) > ?",
  "params": [300, "Frank Herbert", 0]
}
```

向查询传递值的推荐方式是使用问号占位符，以避免任何黑客攻击或 SQL 注入的企图。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-rest-params.html)
