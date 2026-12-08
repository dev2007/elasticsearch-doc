# 条件函数与表达式（Conditional Functions and Expressions）

## `CASE`

**语法：**

```sql
CASE WHEN condition THEN result
     [WHEN ...]
     [ELSE result]
END
```

**输入**：每个 `condition` 必须是求值为布尔值的表达式；每个 `result` 必须是单一值。

**输出**：第一个 `condition` 为 `true` 时返回对应的 `result`；如果没有条件匹配则返回 `ELSE` 的结果；如果没有 `ELSE` 子句则返回 `null`。

**描述**：CASE 表达式是一种通用条件表达式，类似其他语言中的 if/else。

```sql
SELECT CASE WHEN 1 > 0 THEN 'yes' ELSE 'no' END;
SELECT CASE WHEN 1 = 0 THEN 'yes' WHEN 1 < 2 THEN 'no' ELSE 'unknown' END;
```

## `COALESCE`

**语法：**

```sql
COALESCE(exp1, exp2, ...)
```

**输入**：表达式列表。

**输出**：列表中第一个非 `null` 参数的值。

**描述**：返回第一个非 null 参数。列表中至少需要一个参数；最后一个参数之后的参数不会被求值。

```sql
SELECT COALESCE(null, 1, 2);
SELECT COALESCE(null, null, 2);
```

## `GREATEST`

**语法：**

```sql
GREATEST(exp1, exp2, ...)
```

**输入**：数值或字符串类型的表达式列表。

**输出**：列表中最大的值。

**描述**：返回所有参数中的最大值。所有参数的类型必须一致，或者可以转换为通用类型。如果任一参数为 `null`，函数返回 `null`。

```sql
SELECT GREATEST(10, 9, 128, 257, "10");
```

## `IFNULL`

**语法：**

```sql
IFNULL(exp1, exp2)
```

**输入**：1. 要检查是否为 null 的表达式；2. 第一个参数为 null 时返回的值。

**输出**：如果第一个参数不为 `null`，返回第一个参数；否则返回第二个参数。

**描述**：`IFNULL` 是 `COALESCE` 的双参数特例。

```sql
SELECT IFNULL(null, 'elasticsearch');
```

## `IIF`

**语法：**

```sql
IIF(condition, true_value, false_value)
```

**输入**：1. 布尔条件；2. 条件为 true 时返回的值；3. 条件为 false 时返回的值。

**输出**：根据条件求值返回 `true_value` 或 `false_value`。

**描述**：`IIF` 与 `CASE` 类似，但只支持一个条件。

```sql
SELECT IIF(1 = 1, 'true', 'false');
```

## `ISNULL`

**语法：**

```sql
ISNULL(exp)
```

**输入**：表达式。

**输出**：如果表达式为 `null` 返回 `true`，否则返回 `false`。

**描述**：与 `IS NULL` 谓词等价。

```sql
SELECT ISNULL(null);
SELECT ISNULL('elasticsearch');
```

## `LEAST`

**语法：**

```sql
LEAST(exp1, exp2, ...)
```

**输入**：数值或字符串类型的表达式列表。

**输出**：列表中最小的值。

**描述**：返回所有参数中的最小值。所有参数的类型必须一致，或者可以转换为通用类型。如果任一参数为 `null`，函数返回 `null`。

```sql
SELECT LEAST(10, 9, 128, 257, 0);
```

## `NULLIF`

**语法：**

```sql
NULLIF(exp1, exp2)
```

**输入**：两个表达式。

**输出**：如果 `exp1` 和 `exp2` 相等，返回 `null`；否则返回 `exp1`。

**描述**：可用于避免除零错误等场景。

```sql
SELECT NULLIF(10, 10);
SELECT NULLIF(10, 5);
```

## `NVL`

**语法：**

```sql
NVL(exp1, exp2)
```

**输入**：1. 要检查是否为 null 的表达式；2. 第一个参数为 null 时返回的值。

**输出**：如果第一个参数不为 `null`，返回第一个参数；否则返回第二个参数。

**描述**：与 `IFNULL` 相同，但参数类型不同时可能返回 `null`，而 `IFNULL` 会尝试转换类型以避免这种情况。

```sql
SELECT NVL(null, 1);
SELECT NVL(null, array(1, 2, 3));
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-conditional.html)
