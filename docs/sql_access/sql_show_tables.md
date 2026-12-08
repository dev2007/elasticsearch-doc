# SHOW TABLES

## 语法

```sql
SHOW TABLES
    [CATALOG [catalog_identifier |
              LIKE pattern]]?
    [INCLUDE FROZEN]?
    [table_identifier |
     LIKE pattern]?
```

- Catalog（集群）标识符，支持通配符（`*`）。
- 匹配 catalog 名称的 SQL LIKE 模式。
- 是否包含冻结索引。
- 单个表（索引或数据流）标识符，或用双引号括起来的多目标模式。
- 匹配表名的 SQL LIKE 模式。

关于模式的更多信息，请参见[索引模式](./sql_index_patterns)。

## 描述

列出当前用户可用的表及其类型。

```sql
SHOW TABLES;
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | emp | TABLE | INDEX |
| javaRestTest | employees | VIEW | ALIAS |
| javaRestTest | library | TABLE | INDEX |

使用 Elasticsearch 多目标语法匹配多个索引：

```sql
SHOW TABLES "*,-l*";
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | emp | TABLE | INDEX |
| javaRestTest | employees | VIEW | ALIAS |

也可以使用 `LIKE` 子句把名称列表限制为给定模式。

完全匹配：

```sql
SHOW TABLES LIKE 'emp';
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | emp | TABLE | INDEX |

多个字符：

```sql
SHOW TABLES LIKE 'emp%';
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | emp | TABLE | INDEX |
| javaRestTest | employees | VIEW | ALIAS |

单个字符：

```sql
SHOW TABLES LIKE 'em_';
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | emp | TABLE | INDEX |

单字符与多字符混合：

```sql
SHOW TABLES LIKE '%em_';
```

| catalog | name | type | kind |
|---|---|---|---|
| javaRestTest | emp | TABLE | INDEX |

列出名称匹配通配符的远程集群中的表：

```sql
SHOW TABLES CATALOG 'my_*' LIKE 'test_emp%';
```

| catalog | name | type | kind |
|---|---|---|---|
| my_remote_cluster | test_emp | TABLE | INDEX |
| my_remote_cluster | test_emp_copy | TABLE | INDEX |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-syntax-show-tables.html)
