# 冻结索引（Frozen Indices）

默认情况下，Elasticsearch SQL 不会搜索冻结索引。要搜索冻结索引，可使用以下功能之一：

- **专用配置参数**：将 SQL 搜索 API 中的 `index_include_frozen` 属性或驱动中的 `index.include.frozen` 属性设为 `true`，以包含冻结索引。
- **专用关键字**：通过 `FROM` 子句中的 `FROZEN` 关键字，或 `SHOW` 命令中的 `INCLUDE FROZEN`，显式执行包含操作：

```sql
SHOW TABLES INCLUDE FROZEN;
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | archive | TABLE | FROZEN INDEX |
| javaRestTest | emp | TABLE | INDEX |
| javaRestTest | employees | VIEW | ALIAS |
| javaRestTest | library | TABLE | INDEX |

```sql
SELECT * FROM FROZEN archive LIMIT 1;
```

| author | name | page_count | release_date |
|---|---|---:|---|
| James S.A. Corey | Leviathan Wakes | 561 | 2011-06-02T00:00:00Z |

除非启用，冻结索引会被完全忽略，就好像它们不存在一样，因此针对它们运行的查询很可能会失败。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-index-frozen.html)
