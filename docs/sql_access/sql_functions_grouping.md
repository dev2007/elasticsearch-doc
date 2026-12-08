# 分组函数（Grouping Functions）

用于创建特殊分组（也称分桶）的函数，因此必须作为分组的一部分使用。

## HISTOGRAM

**语法：**

```sql
HISTOGRAM(
    numeric_exp,
    numeric_interval)

HISTOGRAM(
    date_exp,
    date_time_interval)
```

**输入**：

- 数值表达式（通常是字段）。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。
- 数值间隔。为 `null` 时返回 `null`。
- 日期/时间表达式（通常是字段）。如果字段只包含 `null` 值，函数返回 `null`；否则忽略 `null` 值。
- 日期/时间间隔。为 `null` 时返回 `null`。

**输出**：按给定间隔划分的非空桶或分组。

**描述**：histogram 函数接受所有匹配的值，并按给定间隔的固定大小把它们划分到桶中，大致公式为：

```text
bucket_key = Math.floor(value / interval) * interval
```

SQL 中的 histogram 不会像传统 histogram 或 date histogram 那样为缺失的间隔返回空桶。这种行为在概念上不适合 SQL，因为 SQL 把所有缺失值视为 null；因此 histogram 把所有缺失值放入 null 组。

直方图可用于数值字段：

```sql
SELECT HISTOGRAM(salary, 5000) AS h FROM emp GROUP BY h;
```

也可用于日期/时间字段：

```sql
SELECT HISTOGRAM(birth_date, INTERVAL 1 YEAR) AS h, COUNT(*) AS c FROM emp GROUP BY h;
```

只要返回类型是数值，histogram 内部也支持表达式：

```sql
SELECT HISTOGRAM(salary % 100, 10) AS h, COUNT(*) AS c FROM emp GROUP BY h;
```

注意 histogram（以及一般分组函数）允许自定义表达式，但不能在 `GROUP BY` 中对它们再应用函数。也就是说下面的语句**不**允许：

```sql
SELECT MONTH(HISTOGRAM(birth_date), 2)) AS h, COUNT(*) as c FROM emp GROUP BY h ORDER BY h DESC;
```

因为它需要两次分组（先做 histogram，再对 histogram 组应用函数）。可以改写查询，把表达式移到 histogram 内部：

```sql
SELECT HISTOGRAM(MONTH(birth_date), 2) AS h, COUNT(*) as c FROM emp GROUP BY h ORDER BY h DESC;
```

当 SQL 中的 histogram 应用于 `DATE` 类型而非 `DATETIME` 时，指定的间隔会被截断为天的整数倍。例如 `HISTOGRAM(CAST(birth_date AS DATE), INTERVAL '2 3:04' DAY TO MINUTE)` 实际使用的间隔是 `INTERVAL '2' DAY`；如果指定间隔小于 1 天，例如 `HISTOGRAM(CAST(birth_date AS DATE), INTERVAL '20' HOUR)`，则使用 `INTERVAL '1' DAY`。

日期/时间 HISTOGRAM 的所有间隔在其 date_histogram 聚合定义中使用固定间隔，但 `INTERVAL '1' YEAR`、`INTERVAL '1' MONTH` 和 `INTERVAL '1' DAY` 除外，它们使用日历间隔。选择日历间隔是为了让 YEAR、MONTH 和 DAY 分组的结果更直观。例如 YEAR 的日历间隔把一年视为从该年 1 月 1 日开始的桶，而固定间隔把一年视为固定毫秒数；使用固定间隔时，2019 年 2 月 5 日会落入从 2018 年 12 月 20 日开始的桶，Elasticsearch 会返回 2018 年，这不符合直觉。日历间隔下，2019 年 2 月 5 日会正确落入 2019 年的桶。

SQL 中的 histogram 不能应用于 `TIME` 类型。例如目前不支持 `HISTOGRAM(CAST(birth_date AS TIME), INTERVAL '10' MINUTES)`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-grouping.html)
