# SELECT

## 语法

```sql
SELECT [TOP [ count ]] select_expr [, ...]
[ FROM table_name ]
[ WHERE condition ]
[ GROUP BY grouping_element [, ...] ]
[ HAVING condition ]
[ ORDER BY expression [ ASC | DESC ] [, ...] ]
[ LIMIT [ count ] ]
[ PIVOT ( aggregation_expr FOR column IN ( value [ [ AS ] alias ] [, ...] ) ) ]
```

**描述**：从零个或多个表中检索行。

`SELECT` 的一般执行过程如下：

1. 计算 `FROM` 列表中的所有元素（每个元素可以是基表或别名表）。目前 `FROM` 只支持一个表，但表名可以是模式。
2. 如果指定了 `WHERE` 子句，所有不满足条件的行都会从输出中消除。
3. 如果指定了 `GROUP BY` 子句，或存在聚合函数调用，输出会按一个或多个值匹配的行分组，并计算聚合函数结果。如果存在 `HAVING` 子句，它会消除不满足给定条件的组。
4. 使用 `SELECT` 输出表达式为每个选中的行或行组计算实际输出行。
5. 如果指定了 `ORDER BY` 子句，返回的行会按指定顺序排序；如果未指定，系统按最快的顺序返回行。
6. 如果指定了 `LIMIT` 或 `TOP`（同一查询中不能同时使用），`SELECT` 语句只返回结果行的子集。

## SELECT 列表

`SELECT` 列表即 `SELECT` 与 `FROM` 之间的表达式，代表 `SELECT` 语句的输出行。

与表一样，`SELECT` 的每个输出列都有名称，可以通过 `AS` 关键字为每列指定：

```sql
SELECT 1+1 AS result;
```

```text
    result
---------------
2
```

注意 `AS` 是可选关键字，但它有助于可读性和避免某些歧义，因此建议指定。如果没有给出名称，Elasticsearch SQL 会自动指定：

```sql
SELECT 1+1;
```

```text
1+1
--------------
2
```

如果只是简单的列引用，则使用其名称作为列名：

```sql
SELECT emp_no FROM emp LIMIT 1;
```

```text
    emp_no
---------------
10001
```

## 通配符

要选中数据源中的所有列，可以使用 `*`：

```sql
SELECT * FROM emp LIMIT 1;
```

这会返回找到的所有列（顶层字段；子字段如多字段会被忽略）。

## TOP

`TOP` 子句可用在 `SELECT` 列表或通配符之前，用于限制返回的行数，格式为：

```sql
SELECT TOP <count> <select list>...
```

其中 `count` 是正整数或零，表示可能返回的最大结果数（实际匹配数可能少于该限制）。如果指定 `0`，则不返回任何结果。

```sql
SELECT TOP 2 first_name, last_name, emp_no FROM emp;
```

| first_name | last_name | emp_no |
|---|---|---:|
| Georgi | Facello | 10001 |
| Bezalel | Simmel | 10002 |

`TOP` 和 `LIMIT` 不能在同一查询中同时使用，否则会返回错误。

## FROM 子句

`FROM` 子句为 `SELECT` 指定一个表，语法如下：

```sql
FROM table_name [ [ AS ] alias ]
```

其中：

`table_name`

表示现有表的名称（可选带限定符），可以是具体的基表（实际索引）或别名。如果表名包含特殊 SQL 字符（如 `.`、`-`、`*` 等），请使用双引号转义：

```sql
SELECT * FROM "emp" LIMIT 1;
```

表名可以是[模式](./sql_index_patterns)，指向多个索引（通常需要如上所述加引号），限制是所有解析出的具体表必须具有**完全相同的映射**。

```sql
SELECT emp_no FROM "e*p" LIMIT 1;
```

> [preview] 此功能处于技术预览阶段，可能在未来版本中更改或移除。Elastic 会尽力修复问题，但技术预览功能不受正式 GA 功能的支持 SLA 约束。要运行跨集群搜索，请使用 `<remote_cluster>:<target>` 语法指定集群名，其中 `<remote_cluster>` 映射为 SQL catalog（集群），`<target>` 映射为表（索引或数据流）。`<remote_cluster>` 支持通配符（`*`），`<target>` 可以是索引模式。

```sql
SELECT emp_no FROM "my*cluster:*emp" LIMIT 1;
```

`alias`

包含别名的 `FROM` 项的替代名称。别名用于简洁或消除歧义。提供别名后，它会完全隐藏表的实际名称，必须改用别名。

```sql
SELECT e.emp_no FROM emp AS e LIMIT 1;
```

## WHERE 子句

可选的 `WHERE` 子句用于过滤查询中的行，语法如下：

```sql
WHERE condition
```

其中 `condition` 是一个求值为 `boolean` 的表达式，只返回满足条件（为 `true`）的行。

```sql
SELECT last_name FROM emp WHERE emp_no = 10001;
```

```text
   last_name
---------------
Facello
```

## GROUP BY

`GROUP BY` 子句用于根据指定列上的匹配值将结果划分为行组，语法如下：

```sql
GROUP BY grouping_element [, ...]
```

其中 `grouping_element` 是分组所依据的表达式，可以是列名、别名、列的序号，或由列值构成的任意表达式。

按列名分组：

```sql
SELECT gender AS g FROM emp GROUP BY gender;
```

按输出序号分组：

```sql
SELECT gender FROM emp GROUP BY 1;
```

按别名分组：

```sql
SELECT gender AS g FROM emp GROUP BY g;
```

按列表达式分组（通常与别名配合使用）：

```sql
SELECT languages + 1 AS l FROM emp GROUP BY l;
```

也可以混合使用以上方式：

```sql
SELECT gender g, languages l, COUNT(*) c FROM "emp" GROUP BY g, l ORDER BY languages ASC, gender DESC;
```

在 `SELECT` 中使用 `GROUP BY` 子句时，*所有*输出表达式必须是聚合函数、用于分组的表达式或它们的派生表达式（否则每个未分组列可能有多个可返回值）。

```sql
SELECT gender AS g, COUNT(*) AS c FROM emp GROUP BY gender;
```

| g | c |
|---|---:|
| null | 10 |
| F | 33 |
| M | 57 |

输出中也可以使用基于聚合的表达式：

```sql
SELECT gender AS g, ROUND((MIN(salary)/100)) AS salary FROM emp GROUP BY gender;
```

还可以使用多个聚合：

```sql
SELECT gender AS g, KURTOSIS(salary) AS k, SKEWNESS(salary) AS s FROM emp GROUP BY gender;
```

如果需要自定义分桶，可以使用 `CASE` 表达式。

### 隐式分组

使用聚合但没有对应的 `GROUP BY` 时，会应用*隐式分组*，即所有选中的行被视为一个默认组。因此查询只发出一行（因为只有一个组）。

常见的例子是统计记录数：

```sql
SELECT COUNT(*) AS count FROM emp;
```

```text
     count
---------------
100
```

当然也可以应用多个聚合：

```sql
SELECT MIN(salary) AS min, MAX(salary) AS max, AVG(salary) AS avg, COUNT(*) AS count FROM emp;
```

| min:i | max:i | avg:d | count:l |
|---:|---:|---:|---:|
| 25324 | 74999 | 48248.55 | 100 |

## HAVING

`HAVING` 子句*只能*与聚合函数（因而与 `GROUP BY`）一起使用，用于过滤保留哪些组，语法如下：

```sql
HAVING condition
```

其中 `condition` 是一个求值为 `boolean` 的表达式，只返回满足条件（为 `true`）的组。

`WHERE` 和 `HAVING` 都用于过滤，但有几点显著区别：

1. `WHERE` 作用于单个**行**，`HAVING` 作用于由 `GROUP BY` 创建的**组**。
2. `WHERE` 在分组**之前**求值，`HAVING` 在分组**之后**求值。

```sql
SELECT languages AS l, COUNT(*) AS c FROM emp GROUP BY l HAVING c BETWEEN 15 AND 20;
```

| l | c |
|---|---:|
| 1 | 15 |
| 2 | 19 |
| 3 | 17 |
| 4 | 18 |

此外，可以在 `HAVING` 中使用多个聚合表达式，即使它们没有出现在输出（`SELECT`）中：

```sql
SELECT MIN(salary) AS min, MAX(salary) AS max, MAX(salary)- MIN(salary) AS diff FROM emp GROUP BY languages HAVING diff - max % min > 0 AND AVG(salary) > 30000;
```

### 隐式分组

如上所述，可以没有 `GROUP BY` 而只有 `HAVING`。此时应用所谓的隐式分组，即所有选中的行被视为一个组，`HAVING` 可以作用于该组上指定的任何聚合函数。因此查询只发出一行（因为只有一个组）；如果条件失败则返回零行。

在本例中 `HAVING` 匹配：

```sql
SELECT MIN(salary) AS min, MAX(salary) AS max FROM emp HAVING min > 25000;
```

| min | max |
|---:|---:|
| 25324 | 74999 |

## ORDER BY

`ORDER BY` 子句用于按一个或多个表达式对 `SELECT` 的结果排序：

```sql
ORDER BY expression [ ASC | DESC ] [, ...]
```

其中 `expression` 可以是输入列、输出列或输出列位置的序号（从 1 开始）。此外，还可以基于结果的 _score_ 排序。方向未指定时默认为 `ASC`（升序）。无论指定何种排序，null 值都排在最后。

与 `GROUP BY` 一起使用时，排序表达式*只能*指向用于分组的列或聚合函数。

例如，按任意输入字段 `page_count` 排序：

```sql
SELECT * FROM library ORDER BY page_count DESC LIMIT 5;
```

### ORDER BY 与分组

对于执行分组的查询，排序可以应用于分组列（默认升序）或聚合函数。

使用 `GROUP BY` 时，请确保排序针对结果组——对组内单个元素排序对结果没有影响，因为组内的值无论如何都会被聚合。

例如，按分组键排序：

```sql
SELECT gender AS g, COUNT(*) AS c FROM emp GROUP BY gender ORDER BY g DESC;
```

当然也可以指定多个键：

```sql
SELECT gender g, languages l, COUNT(*) c FROM "emp" GROUP BY g, l ORDER BY languages ASC, gender DESC;
```

还可以基于组的值聚合对组排序：

```sql
SELECT gender AS g, MIN(salary) AS salary FROM emp GROUP BY gender ORDER BY salary DESC;
```

出于内存消耗考虑，按聚合排序最多支持 **10000** 条记录。结果超过该阈值时，请使用 `LIMIT` 或 `TOP` 减少结果数量。

### ORDER BY 与评分

在 `WHERE` 子句中执行全文查询时，结果可以根据给定查询的[评分](https://www.elastic.co/guide/en/elasticsearch/guide/2.x/relevance-intro.html)或相关性返回。

在 `WHERE` 子句中执行多个文本查询时，它们的评分会按照 Elasticsearch [bool query](/query_dsl/compound_queries/boolean) 的相同规则合并。

要基于 `score` 排序，使用特殊函数 `SCORE()`：

```sql
SELECT SCORE(), * FROM library WHERE MATCH(name,'dune') ORDER BY SCORE() DESC;
```

只要 `WHERE` 中使用了全文搜索谓词，就可以返回 `SCORE()`，即使没有用它排序也一样：

```sql
SELECT SCORE(), * FROM library WHERE MATCH(name,'dune') ORDER BY page_count DESC;
```

注意：试图从非全文查询返回 `score` 时，所有结果都会返回相同的值，因为它们的相关性相同。

## LIMIT

`LIMIT` 子句用于限制返回的行数，格式为：

```sql
LIMIT (<count> | ALL)
```

其中：

`count`

是正整数或零，表示可能返回的最大结果数（实际匹配数可能少于该限制）。如果指定 `0`，则不返回任何结果。

`ALL`

表示没有限制，返回所有结果。

```sql
SELECT first_name, last_name, emp_no FROM emp LIMIT 1;
```

`TOP` 和 `LIMIT` 不能在同一查询中同时使用，否则会返回错误。

## PIVOT

`PIVOT` 子句对查询结果执行交叉表操作：它聚合结果并将行旋转为列。旋转的做法是把表达式中某一列（透视列）的唯一值变成输出中的多个列，这些列的值是表达式中其余列的聚合结果。

该子句可分为三部分：聚合、`FOR` 子句和 `IN` 子句。

`aggregation_expr` 子句指定一个包含聚合函数的表达式，应用于某个源列。目前只能提供一个聚合。

`FOR` 子句指定透视列：该列的不同值将成为要旋转的候选值集合。

`IN` 子句定义过滤器：此处提供的集合与 `FOR` 子句候选集合的交集将被旋转为附加到最终结果末尾的列标题。过滤器不能是子查询，必须在此提供事先获得的字面量值。

透视操作会对 `PIVOT` 子句中未指定的所有源列，连同通过 `IN` 子句过滤的值，执行隐式 `GROUP BY`。考虑以下语句：

```sql
SELECT * FROM test_emp PIVOT(SUM(salary) FOR languages IN(1,2)) LIMIT 5;
```

查询执行在逻辑上可分为以下步骤：

1. 对 `FOR` 子句中的列 `languages` 执行 `GROUP BY`；
2. 结果值通过 `IN` 子句提供的集合过滤；
3. 过滤后的列被透视，形成追加到结果中的两列标题：`1` 和 `2`；
4. 对源表 `test_emp` 中除 `salary`（聚合子句的一部分）和 `languages`（`FOR` 子句的一部分）之外的所有列执行 `GROUP BY`；
5. 这些追加列中的值是按相应语言分组的 `salary` 的 `SUM` 聚合。

要交叉表化的表值表达式也可以是子查询的结果：

```sql
SELECT * FROM(SELECT languages, gender, salary FROM test_emp)PIVOT(AVG(salary)FOR gender IN('F'));
```

透视列可以使用别名（为容纳空格需要加引号），可以带或不带 `AS`：

```sql
SELECT * FROM(SELECT languages, gender, salary FROM test_emp)PIVOT(AVG(salary)FOR gender IN('M' AS "XY",'F' "XX"));
```

生成的交叉表还可以应用 `ORDER BY` 和 `LIMIT` 子句：

```sql
SELECT * FROM(SELECT languages, gender, salary FROM test_emp)PIVOT(AVG(salary)FOR gender IN('F')) ORDER BY languages DESC LIMIT 4;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-syntax-select.html)
