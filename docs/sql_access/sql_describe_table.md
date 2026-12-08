# DESCRIBE TABLE

## 语法

```sql
DESCRIBE | DESC
    [CATALOG identifier]?
    [INCLUDE FROZEN]?
    [table_identifier |
     LIKE pattern]
```

1. Catalog（集群）标识符，支持通配符（`*`）。
2. 是否包含冻结索引。
3. 单个表（索引或数据流）标识符，或用双引号括起来的多目标模式。
4. 匹配表名的 SQL LIKE 模式。

## 描述

`DESC` 和 `DESCRIBE` 是 [SHOW COLUMNS](./sql_show_columns) 的别名。

## 示例

```sql
DESCRIBE emp;
```

```text
       column       |     type      |    mapping
--------------------+---------------+---------------
birth_date          |TIMESTAMP      |datetime
dep                 |STRUCT         |nested
dep.dep_id          |VARCHAR        |keyword
dep.dep_name        |VARCHAR        |text
dep.dep_name.keyword|VARCHAR        |keyword
dep.from_date       |TIMESTAMP      |datetime
dep.to_date         |TIMESTAMP      |datetime
emp_no              |INTEGER        |integer
first_name          |VARCHAR        |text
first_name.keyword  |VARCHAR        |keyword
gender              |VARCHAR        |keyword
hire_date           |TIMESTAMP      |datetime
languages           |TINYINT        |byte
last_name           |VARCHAR        |text
last_name.keyword   |VARCHAR        |keyword
name                |VARCHAR        |keyword
salary              |INTEGER        |integer
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-syntax-describe-table.html)
