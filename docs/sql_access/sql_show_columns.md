# SHOW COLUMNS

## 语法

```sql
SHOW COLUMNS
    [CATALOG identifier]?
    [INCLUDE FROZEN]?
    [FROM | IN]
    [table_identifier |
     LIKE pattern]
```

- Catalog（集群）标识符，支持通配符（`*`）。
- 是否包含冻结索引。
- 单个表（索引或数据流）标识符，或用双引号括起来的多目标模式。
- 匹配表名的 SQL LIKE 模式。

关于模式的更多信息，请参见[索引模式](./sql_index_patterns)。

## 描述

列出表中的列及其数据类型（以及其他属性）。

```sql
SHOW COLUMNS IN emp;
```

| column | type | mapping |
|---|---|---|
| birth_date | TIMESTAMP | datetime |
| dep | STRUCT | nested |
| dep.dep_id | VARCHAR | keyword |
| dep.dep_name | VARCHAR | text |
| dep.dep_name.keyword | VARCHAR | keyword |
| dep.from_date | TIMESTAMP | datetime |
| dep.to_date | TIMESTAMP | datetime |
| emp_no | INTEGER | integer |
| first_name | VARCHAR | text |
| first_name.keyword | VARCHAR | keyword |
| gender | VARCHAR | keyword |
| hire_date | TIMESTAMP | datetime |
| languages | TINYINT | byte |
| last_name | VARCHAR | text |
| last_name.keyword | VARCHAR | keyword |
| name | VARCHAR | keyword |
| salary | INTEGER | integer |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-syntax-show-columns.html)
