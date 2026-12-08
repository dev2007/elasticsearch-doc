# 系统函数（System Functions）

这些函数返回关于被查询系统的元数据类信息。

## DATABASE

**语法**：`DATABASE()`

**输入**：无

**输出**：字符串

**描述**：返回被查询数据库名称。在 Elasticsearch SQL 中，就是 Elasticsearch 集群的名称。该函数始终返回非 null 值。

```sql
SELECT DATABASE();
```

```text
   DATABASE
---------------
elasticsearch
```

## USER

**语法**：`USER()`

**输入**：无

**输出**：字符串

**描述**：返回执行查询的已认证用户的用户名。如果禁用了安全功能，该函数可能返回 null。

```sql
SELECT USER();
```

```text
     USER
---------------
elastic
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-system.html)
