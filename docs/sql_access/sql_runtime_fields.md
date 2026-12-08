# 使用运行时字段（Use runtime fields）

使用 `runtime_mappings` 参数可以在搜索期间从现有字段提取并创建运行时字段（或列）。

以下搜索基于 `release_date` 创建一个 `release_day_of_week` 运行时字段，并在响应中返回它：

```text
POST _sql?format=txt
{
  "runtime_mappings": {
    "release_day_of_week": {
      "type": "keyword",
      "script": """
        emit(doc['release_date'].value.dayOfWeekEnum.toString())
      """
    }
  },
  "query": """
    SELECT * FROM library WHERE page_count > 300 AND author = 'Frank Herbert'
  """
}
```

API 返回：

```text
    author     |     name      |  page_count   |      release_date      |release_day_of_week
---------------+---------------+---------------+------------------------+-------------------
Frank Herbert  |Dune           |604            |1965-06-01T00:00:00.000Z|TUESDAY
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-runtime-fields.html)
