# 类型转换函数（Type Conversion Functions）

用于把一种数据类型的表达式转换为另一种数据类型的函数。

## `CAST`

**语法：**

```sql
CAST(
    expression AS data_type)
```

1. 要转换的表达式。如果为 `null`，函数返回 `null`。
2. 要转换到的目标数据类型。

**描述**：把给定表达式的结果转换为目标[数据类型](./sql_data_types)。如果无法转换（例如目标类型太窄或值本身无法转换），查询会失败。

```sql
SELECT CAST('123' AS INT) AS int;
SELECT CAST(123 AS VARCHAR) AS string;
SELECT YEAR(CAST('2018-05-19T11:23:45Z' AS TIMESTAMP)) AS year;
```

ANSI SQL 类型和 Elasticsearch SQL 类型都受支持，前者优先。这只会影响 `FLOAT`：由于命名冲突，它会被解释为 ANSI SQL 类型，因此映射到 Elasticsearch 中的 `double`，而不是 `float`。要获得 Elasticsearch 的 `float`，请转换为其 SQL 等价类型 `real`。

## `CONVERT`

**语法：**

```sql
CONVERT(
    expression,
    data_type)
```

1. 要转换的表达式。如果为 `null`，函数返回 `null`。
2. 要转换到的目标数据类型。

**描述**：与 `CAST` 完全相同，只是语法略有不同。此外，除标准[数据类型](./sql_data_types)外，它还支持相应的 [ODBC 数据类型](https://docs.microsoft.com/en-us/sql/odbc/reference/appendixes/explicit-data-type-conversion-function?view=sql-server-2017)。

```sql
SELECT CONVERT('123', SQL_INTEGER) AS int;
SELECT CONVERT('123', INTEGER) AS int;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-type-conversion.html)
