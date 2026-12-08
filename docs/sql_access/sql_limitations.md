# SQL 限制（SQL Limitations）

## 超大查询可能抛出 ParsingException

极大型查询在解析阶段可能消耗过多内存，此时 Elasticsearch SQL 引擎会中止解析并抛出错误。遇到这种情况，请考虑通过简化查询或拆分为更小的查询来减小查询规模。

## SYS COLUMNS 与 DESCRIBE TABLE 中的嵌套字段

Elasticsearch 有一种特殊的关系字段类型，称为 nested 字段。在 Elasticsearch SQL 中，可以通过引用其内部子字段来使用它们。尽管非驱动模式下（CLI 和 REST 调用）的 `SYS COLUMNS` 以及 `DESCRIBE TABLE` 仍会将它们显示为 `NESTED` 类型，但它们不能在查询中使用。只能按以下形式引用其子字段：

```text
[nested_field_name].[sub_field_name]
```

例如：

```sql
SELECT dep.dep_name.keyword FROM test_emp GROUP BY languages;
```

## WHERE 与 ORDER BY 子句中不允许对嵌套字段使用标量函数

Elasticsearch SQL 不支持在 `WHERE` 和 `ORDER BY` 子句中对嵌套字段使用标量函数，比较运算符和逻辑运算符除外。

例如：

```sql
SELECT * FROM test_emp WHERE LENGTH(dep.dep_name.keyword) > 5;
```

以及：

```sql
SELECT * FROM test_emp ORDER BY YEAR(dep.start_date);
```

均不受支持，但以下查询受支持：

```sql
SELECT * FROM test_emp WHERE dep.start_date >= CAST('2020-01-01' AS DATE) OR dep.dep_end_date IS NULL;
```

## 多重嵌套字段

Elasticsearch SQL 不支持多重嵌套文档，因此一个查询不能引用索引中多个嵌套字段。这既适用于多层嵌套字段，也适用于同一层级定义的多个嵌套字段。例如，对于以下索引：

| column | type | mapping |
|---|---|---|
| `nested_A` | `STRUCT` | `NESTED` |
| `nested_A.nested_X` | `STRUCT` | `NESTED` |
| `nested_A.nested_X.text` | `VARCHAR` | `KEYWORD` |
| `nested_A.text` | `VARCHAR` | `KEYWORD` |
| `nested_B` | `STRUCT` | `NESTED` |
| `nested_B.text` | `VARCHAR` | `KEYWORD` |

`nested_A` 和 `nested_B` 不能同时使用，`nested_A`/`nested_B` 与 `nested_A.nested_X` 的组合也不行。遇到此类情况，Elasticsearch SQL 会显示错误消息。

## 对嵌套内部命中分页

`SELECT` 嵌套字段时，分页不会按预期工作，Elasticsearch SQL 至少会返回页大小条记录。这是因为 Elasticsearch 中嵌套查询的工作方式：返回根嵌套字段及其匹配的内部嵌套字段，分页发生在根嵌套文档上，而不是其内部命中上。

## 规范化 keyword 字段

Elasticsearch 中的 `keyword` 字段可以通过定义 normalizer 进行规范化。Elasticsearch SQL 不支持此类字段。

## 数组类型字段

由于 Elasticsearch 处理值数组的「不可见」方式，数组字段不受支持：映射并不指示某个字段是否为数组（是否有多个值），因此如果不读取所有数据，Elasticsearch SQL 无法知道字段是单值还是多值。当某个字段返回多个值时，Elasticsearch SQL 默认会抛出异常。不过可以通过 REST 中的 `field_multi_value_leniency` 参数（默认禁用）或驱动中的 `field.multi.value.leniency` 参数（默认启用）更改此行为。

## 按聚合排序

执行聚合（`GROUP BY`）时，Elasticsearch SQL 依赖 Elasticsearch 的 composite 聚合来支持结果分页。但这种聚合有一个限制：排序只能应用于聚合桶所使用的键。Elasticsearch SQL 通过客户端排序来克服这一限制，但作为安全措施，最多只允许 65535 行。

对于使用按聚合排序的查询，建议使用 `LIMIT` 来指明所需的前 N 个结果：

```sql
SELECT * FROM test GROUP BY age ORDER BY COUNT(*) LIMIT 100;
```

也可以不带 `LIMIT` 运行同样的查询，但如果超过最大数量（10000），将返回异常，因为 Elasticsearch SQL 无法跟踪（并排序）所有返回的结果。

此外，`ORDER BY` 中使用的聚合只能是普通聚合函数，不能使用标量函数或操作符，因此由两个或更多聚合函数组合而成的复杂列也不能用于排序。以下是一些不允许的查询示例：

```sql
SELECT age, ROUND(AVG(salary)) AS avg FROM test GROUP BY age ORDER BY avg;
```

```sql
SELECT age, MAX(salary) - MIN(salary) AS diff FROM test GROUP BY age ORDER BY diff;
```

## 使用子查询

Elasticsearch SQL 对小范围支持子查询（`SELECT X FROM (SELECT Y)`）：任何能「展平」为单个 `SELECT` 的子查询都是可行的。例如：

```sql
SELECT * FROM (SELECT first_name, last_name FROM emp WHERE last_name NOT LIKE '%a%') WHERE first_name LIKE 'A%' ORDER BY 1;
```

| first_name | last_name |
|---|---|
| Alejandro | McAlpine |
| Anneke | Preusig |
| Anoosh | Peyn |
| Arumugam | Ossenbruggen |

上面的查询可行，因为它等同于：

```sql
SELECT first_name, last_name FROM emp WHERE last_name NOT LIKE '%a%' AND first_name LIKE 'A%' ORDER BY 1;
```

但如果子查询包含 `GROUP BY` 或 `HAVING`，或者外层 `SELECT` 比 `SELECT X FROM (SELECT ...) WHERE [simple_condition]` 更复杂，则目前不受支持。

## 在 HAVING 子句中使用 FIRST/LAST 聚合函数

不支持在 `HAVING` 子句中使用 `FIRST` 和 `LAST`。当 `MIN` 和 `MAX` 的目标列类型为 `keyword` 或 `unsigned_long` 时同样不支持，因为它们内部会被转换为 `FIRST` 和 `LAST`。

## 在 GROUP BY 或 HISTOGRAM 中使用 TIME 数据类型

目前不支持将 `TIME` 数据类型用作分组键。例如：

```sql
SELECT count(*) FROM test GROUP BY CAST(date_created AS TIME);
```

但如果用返回另一种数据类型的标量函数包装它，则仍然可以使用，例如：

```sql
SELECT count(*) FROM test GROUP BY MINUTE(CAST(date_created AS TIME));
```

`TIME` 数据类型目前也不支持用于 histogram 分组函数。例如：

```sql
SELECT HISTOGRAM(CAST(birth_date AS TIME), INTERVAL '10' MINUTES) as h, COUNT(*) FROM t GROUP BY h
```

## 地理相关函数

由于 `geo_shape` 字段没有 doc values，这些字段不能用于过滤、分组或排序。

默认情况下，`geo_point` 字段会被索引并具有 doc values。但只存储和索引纬度与经度，并且与原始值相比会有一定精度损失（纬度 4.190951585769653E-8，经度 8.381903171539307E-8）。海拔分量会被接受，但不会存储在 doc values 中，也不会被索引。因此在过滤、分组或排序中调用 `ST_Z` 函数会返回 null。

## 使用 fields 搜索参数检索

Elasticsearch SQL 使用搜索 API 的 `fields` 参数检索列值。`fields` 参数的任何限制同样适用于 Elasticsearch SQL 查询。例如，如果任何返回字段或索引级别禁用了 `_source`，则无法检索这些值。

## PIVOT 子句中的聚合

`PIVOT` 中的聚合表达式目前只接受一个聚合，因此无法为任意一个透视列获取多个聚合。

## PIVOT 的 IN 子查询

`PIVOT` 查询要透视的值必须在查询中以字面量列表的形式提供；目前不支持通过子查询来构造该列表。例如：

```sql
SELECT * FROM test_emp PIVOT (SUM(salary) FOR languages IN (1, 2))
```

其中感兴趣的语言必须显式列出：`IN (1, 2)`。而下面的例子不起作用：

```sql
SELECT * FROM test_emp PIVOT (SUM(salary) FOR languages IN (SELECT languages FROM test_emp WHERE languages <=2 GROUP BY languages))
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-limitations.html)
