# 聚合函数（Aggregate Functions）

从一组输入值计算*单个*结果的函数。Elasticsearch SQL 只支持在分组（隐式或显式）时使用聚合函数。

## 通用聚合

### `AVG`

**语法**：`AVG(numeric_field)`

**输入**：数值字段。如果字段只包含 `null` 值，函数返回 `null`；否则忽略字段中的 `null` 值。

**输出**：`double` 数值

**描述**：返回输入值的平均值（算术平均数）。

```sql
SELECT AVG(salary) AS avg FROM emp;
```

### `COUNT`

**语法**：`COUNT(expression)`

**输入**：字段名、通配符（`*`）或任意数值。对于 `COUNT(*)` 或 `COUNT(<literal>)`，所有值都会被计入，包括 `null` 或缺失值；对于 `COUNT(<field_name>)`，不计入 `null` 值。

**输出**：数值

**描述**：返回输入值的总数（计数）。

```sql
SELECT COUNT(*) AS count FROM emp;
```

### `COUNT(ALL)`

**语法**：`COUNT(ALL field_name)`

**输入**：字段名。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。

**输出**：数值

**描述**：返回所有*非 null* 输入值的总数。`COUNT(<field_name>)` 与 `COUNT(ALL <field_name>)` 等价。

```sql
SELECT COUNT(ALL last_name) AS count_all,
       COUNT(DISTINCT last_name) count_distinct
FROM emp;
```

### `COUNT(DISTINCT)`

**语法**：`COUNT(DISTINCT field_name)`

**输入**：字段名。

**输出**：数值。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。

**描述**：返回输入值中*不同的非 null* 值的总数。

```sql
SELECT COUNT(DISTINCT hire_date) unique_hires, COUNT(hire_date) AS hires FROM emp;
```

### `FIRST` / `FIRST_VALUE`

**语法**：`FIRST(field_name [, ordering_field_name])`

**输入**：1. 聚合的目标字段；2. 可选，用于排序的字段。

**输出**：与输入相同的类型

**描述**：返回按 `ordering_field_name` 列排序后，`field_name` 输入列的第一个非 `null` 值（如果存在）。如果未提供 `ordering_field_name`，则只用 `field_name` 列排序。

```sql
SELECT FIRST(first_name) FROM emp;
SELECT gender, FIRST(first_name) FROM emp GROUP BY gender ORDER BY gender;
SELECT FIRST(first_name, birth_date) FROM emp;
```

`FIRST_VALUE` 是别名，可代替 `FIRST` 使用。

`FIRST` 不能用于 `HAVING` 子句。除非字段也另存为 keyword，否则 `FIRST` 不能用于 `text` 类型列。

### `LAST` / `LAST_VALUE`

**语法**：`LAST(field_name [, ordering_field_name])`

**输入**：1. 聚合的目标字段；2. 可选，用于排序的字段。

**输出**：与输入相同的类型

**描述**：与 `FIRST/FIRST_VALUE` 相反。返回按 `ordering_field_name` 列降序排序后，`field_name` 输入列的最后一个非 `null` 值（如果存在）。如果未提供 `ordering_field_name`，则只用 `field_name` 列排序。

```sql
SELECT LAST(first_name) FROM emp;
SELECT gender, LAST(first_name) FROM emp GROUP BY gender ORDER BY gender;
SELECT LAST(first_name, birth_date) FROM emp;
```

`LAST_VALUE` 是别名，可代替 `LAST` 使用。

`LAST` 不能用于 `HAVING` 子句。除非字段也另存为 keyword，否则 `LAST` 不能用于 `text` 类型列。

### `MAX`

**语法**：`MAX(field_name)`

**输入**：数值字段。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。

**输出**：与输入相同的类型

**描述**：返回字段 `field_name` 中输入值的最大值。

```sql
SELECT MAX(salary) AS max FROM emp;
```

对 `text` 或 `keyword` 类型字段使用 `MAX` 会被转换为 `LAST/LAST_VALUE`，因此不能用于 `HAVING` 子句。

### `MIN`

**语法**：`MIN(field_name)`

**输入**：数值字段。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。

**输出**：与输入相同的类型

**描述**：返回字段 `field_name` 中输入值的最小值。

```sql
SELECT MIN(salary) AS min FROM emp;
```

对 `text` 或 `keyword` 类型字段使用 `MIN` 会被转换为 `FIRST/FIRST_VALUE`，因此不能用于 `HAVING` 子句。

### `SUM`

**语法**：`SUM(field_name)`

**输入**：数值字段。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。

**输出**：整数输入返回 `bigint`，浮点数返回 `double`

**描述**：返回字段 `field_name` 中输入值的总和。

```sql
SELECT SUM(salary) AS sum FROM emp;
```

## 统计聚合

### `KURTOSIS`

**语法**：`KURTOSIS(field_name)`，输入为数值字段，输出为 `double`。

**描述**：量化字段 `field_name` 中输入值分布的形状（峰度）。

`KURTOSIS` 不能用在标量函数或操作符之上，只能直接用于字段。

### `MAD`

**语法**：`MAD(field_name)`，输入为数值字段，输出为 `double`。

**描述**：衡量字段 `field_name` 中输入值的可变性（中位绝对偏差）。

### `PERCENTILE`

**语法**：

```sql
PERCENTILE(
    field_name,
    percentile [,
    method [,
    method_parameter]])
```

**输入**：1. 数值字段；2. 数值表达式，必须是常量且不能基于字段，为 `null` 时返回 `null`；3. 可选字符串字面量，百分位算法，可为 `tdigest` 或 `hdr`，默认 `tdigest`；4. 可选数值字面量，配置算法：`tdigest` 为 `compression`，`hdr` 为 `number_of_significant_value_digits`，默认与底层算法一致。

**输出**：`double` 数值

**描述**：返回字段 `field_name` 中输入值的第 n 百分位（由参数指定）。

```sql
SELECT languages, PERCENTILE(salary, 95) AS "95th" FROM emp GROUP BY languages;
```

### `PERCENTILE_RANK`

**语法**：

```sql
PERCENTILE_RANK(
    field_name,
    value [,
    method [,
    method_parameter]])
```

**输入**：与 `PERCENTILE` 类似，第一个参数是数值字段，第二个参数是要计算百分位排名的常量值，第三、四个参数指定算法及其参数。

**输出**：`double` 数值

**描述**：返回字段 `field_name` 中输入值相对于给定值的百分位排名。

```sql
SELECT languages, PERCENTILE_RANK(salary, 65000) AS rank FROM emp GROUP BY languages;
```

### `SKEWNESS`

**语法**：`SKEWNESS(field_name)`，输入为数值字段，输出为 `double`。

**描述**：量化字段 `field_name` 中输入值分布的不对称性（偏度）。

`SKEWNESS` 不能用在标量函数之上，只能直接用于字段。

### `STDDEV_POP`

**语法**：`STDDEV_POP(field_name)`，输入为数值字段，输出为 `double`。

**描述**：返回字段 `field_name` 中输入值的总体标准差。

### `STDDEV_SAMP`

**语法**：`STDDEV_SAMP(field_name)`，输入为数值字段，输出为 `double`。

**描述**：返回字段 `field_name` 中输入值的样本标准差。

### `SUM_OF_SQUARES`

**语法**：`SUM_OF_SQUARES(field_name)`，输入为数值字段，输出为 `double`。

**描述**：返回字段 `field_name` 中输入值的平方和。

### `VAR_POP`

**语法**：`VAR_POP(field_name)`，输入为数值字段，输出为 `double`。

**描述**：返回字段 `field_name` 中输入值的总体方差。

### `VAR_SAMP`

**语法**：`VAR_SAMP(field_name)`，输入为数值字段，输出为 `double`。

**描述**：返回字段 `field_name` 中输入值的样本方差。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-aggs.html)
