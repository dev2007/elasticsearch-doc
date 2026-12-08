# 日期/时间与间隔函数及操作符（Date/Time and Interval Functions and Operators）

Elasticsearch SQL 支持日期和时间类型、间隔以及一组相关的函数和操作符。

## 日期与时间函数

以下函数接受日期/时间类型（`DATE`、`TIME`、`DATETIME`、`INTERVAL` 等）并从中提取成分或执行转换。

### 当前日期与时间

| 函数 | 语法 | 描述 |
|---|---|---|
| `CURRENT_DATE` / `CURDATE` | `CURRENT_DATE()` | 返回当前日期，格式为 `yyyy-MM-dd`。 |
| `CURRENT_TIME` / `CURTIME` | `CURRENT_TIME([precision])` | 返回当前时间，格式为 `HH:mm:ss[.SSS]`。 |
| `CURRENT_TIMESTAMP` / `NOW` | `CURRENT_TIMESTAMP([precision])` | 返回当前日期和时间，格式为 `yyyy-MM-dd HH:mm:ss[.SSS]`。 |
| `TODAY` | `TODAY()` | 返回当前日期，与 `CURRENT_DATE()` 相同。 |

### 提取日期/时间成分

| 函数 | 语法 | 描述 |
|---|---|---|
| `DAY` / `DAYOFMONTH` / `DOM` | `DAY(dateExp)` | 返回月份中的第几天（1–31）。 |
| `DAYNAME` / `DAY_NAME` | `DAYNAME(dateExp)` | 返回星期名称，如 `Monday`。 |
| `DAYOFWEEK` / `DOW` | `DAYOFWEEK(dateExp)` | 返回星期几的数字（1=Sunday，7=Saturday）。 |
| `DAYOFYEAR` / `DOY` | `DAYOFYEAR(dateExp)` | 返回一年中的第几天（1–366）。 |
| `HOUR` / `HOUR_OF_DAY` | `HOUR(timeExp)` | 返回小时（0–23）。 |
| `MINUTE` / `MINUTE_OF_HOUR` | `MINUTE(timeExp)` | 返回分钟（0–59）。 |
| `SECOND` / `SECOND_OF_MINUTE` | `SECOND(timeExp)` | 返回秒（0–59）。 |
| `MONTH` / `MONTH_OF_YEAR` | `MONTH(dateExp)` | 返回月份（1–12）。 |
| `MONTHNAME` / `MONTH_NAME` | `MONTHNAME(dateExp)` | 返回月份名称，如 `January`。 |
| `QUARTER` | `QUARTER(dateExp)` | 返回季度（1–4）。 |
| `WEEK` / `WEEK_OF_YEAR` | `WEEK(dateExp)` | 返回一年中的第几周（1–53）。 |
| `YEAR` | `YEAR(dateExp)` | 返回年份。 |
| `ISO_DAY_OF_WEEK` / `ISODAYOFWEEK` / `IDOW` | `ISO_DAY_OF_WEEK(dateExp)` | 返回 ISO 星期几（1=Monday，7=Sunday）。 |
| `ISO_WEEK_OF_YEAR` / `ISOWEEKOFYEAR` / `IWOY` / `IW` | `ISO_WEEK_OF_YEAR(dateExp)` | 返回 ISO 周数。 |

```sql
SELECT YEAR('2018-05-19T11:23:45Z') AS year;
SELECT DAYOFYEAR('2018-05-19T11:23:45Z') AS dayofyear;
SELECT MONTHNAME('2018-05-19T11:23:45Z') AS monthname;
```

### 格式化与解析

| 函数 | 语法 | 描述 |
|---|---|---|
| `DATE_FORMAT` / `DATETIME_FORMAT` / `FORMAT` | `DATE_FORMAT(dateExp, pattern)` | 按指定模式把日期/时间格式化为字符串。 |
| `DATE_PARSE` / `DATETIME_PARSE` | `DATE_PARSE(stringExp, pattern)` | 按指定模式把字符串解析为日期/时间。 |
| `TIME_PARSE` | `TIME_PARSE(stringExp, pattern)` | 按指定模式把字符串解析为时间。 |
| `TO_CHAR` / `TO_TIMESTAMP` | `TO_CHAR(dateExp, pattern)` | 把日期/时间按模式转换为字符串。 |

```sql
SELECT DATE_FORMAT('2018-05-19T11:23:45Z', 'yyyy/MM/dd') AS format;
SELECT DATE_PARSE('05/19/2018', 'MM/dd/yyyy') AS parse;
```

支持的模式符号包括 `G`（era）、`y`/`yy`/`yyyy`（年）、`M`/`MM`/`MMM`/`MMMM`（月）、`d`/`dd`（日）、`Q`/`QQ`（季度）、`E`/`EEEE`（星期）、`D`（一年中的第几天）、`w`/`ww`（周）、`W`（月内周）、`Y`（week year）、`H`/`HH`（24 小时）、`h`/`hh`（12 小时）、`k`/`kk`、`K`/`KK`、`m`/`mm`（分）、`s`/`ss`（秒）、`S`/`SSS`（毫秒）、`A`/`AA`/`AAA`（毫秒）、`n`/`nn`/`nnn`（纳秒）、`N`/`NN`/`NNN`（纳秒）、`z`/`zz`/`zzzz`（时区名）、`Z`/`ZZ`/`ZZZ`（时区偏移）、`x`/`xx`/`xxx`、`X`/`XX`/`XXX`。文字部分需用单引号引用。

### 截断

| 函数 | 语法 | 描述 |
|---|---|---|
| `DATE_TRUNC` / `DATETRUNC` | `DATE_TRUNC(interval, dateExp)` | 把日期/时间截断到指定间隔的边界。间隔可为 `YEAR`、`QUARTER`、`MONTH`、`WEEK`、`DAY`、`HOUR`、`MINUTE`、`SECOND` 等，或使用 `INTERVAL` 字面量。 |

```sql
SELECT DATE_TRUNC('MONTH', '2018-05-19T11:23:45Z') AS trunc;
SELECT DATETRUNC(INTERVAL '10' MINUTE, '2018-05-19T11:23:45Z') AS trunc;
```

### 日期与时间算术

| 函数 | 语法 | 描述 |
|---|---|---|
| `DATE_ADD` / `DATEADD` / `TIMESTAMP_ADD` / `TIMESTAMPADD` | `DATE_ADD(dateExp, interval)` | 在日期/时间上加一个时间间隔。 |
| `DATE_DIFF` / `DATEDIFF` / `TIMESTAMP_DIFF` / `TIMESTAMPDIFF` | `DATE_DIFF(dateExp1, dateExp2, interval)` | 返回两个日期/时间之间按指定间隔单位计量的差值。 |

```sql
SELECT DATE_ADD('2018-05-19T11:23:45Z', INTERVAL '1' DAY) AS plus;
SELECT DATE_DIFF('2019-05-19', '2018-05-19', YEAR) AS diff;
SELECT DATE_DIFF('2018-06-19T11:23:45Z', '2018-05-19T11:23:45Z', DAY) AS diff;
```

## 间隔类型与操作符

间隔表示一段时间，可用 `INTERVAL` 字面量创建：

```sql
SELECT INTERVAL '1' YEAR AS interval_year;
SELECT INTERVAL '1-2' YEAR TO MONTH AS interval_year_to_month;
SELECT INTERVAL '1 2' DAY TO HOUR AS interval_day_to_hour;
SELECT INTERVAL '1 2:03:04' DAY TO SECOND AS interval_day_to_second;
SELECT INTERVAL '2:03' HOUR TO MINUTE AS interval_hour_to_minute;
```

支持的间隔类型包括 `INTERVAL_YEAR`、`INTERVAL_MONTH`、`INTERVAL_DAY`、`INTERVAL_HOUR`、`INTERVAL_MINUTE`、`INTERVAL_SECOND`、`INTERVAL_YEAR_TO_MONTH`、`INTERVAL_DAY_TO_HOUR`、`INTERVAL_DAY_TO_MINUTE`、`INTERVAL_DAY_TO_SECOND`、`INTERVAL_HOUR_TO_MINUTE`、`INTERVAL_HOUR_TO_SECOND`、`INTERVAL_MINUTE_TO_SECOND`。

间隔可与日期/时间值进行加减：

```sql
SELECT '2018-05-19T11:23:45Z' + INTERVAL '1' DAY AS plus;
SELECT '2018-05-19T11:23:45Z' - INTERVAL '1' HOUR AS minus;
SELECT INTERVAL '1' DAY + INTERVAL '2' HOUR AS sum;
SELECT INTERVAL '1' DAY * 2 AS product;
SELECT INTERVAL '1' DAY / 2 AS quotient;
```

也可以对间隔取负：

```sql
SELECT -INTERVAL '1' DAY AS minus;
```

### 间隔与日期/时间的组合限制

- 只能对 `DATE`/`DATETIME` 加年、月、日等间隔；对 `TIME` 只能加小于一天的间隔。
- 两个间隔相加时，结果类型由两者中最高精度决定；不同类别的间隔不能相加（例如 YEARS 与 DAYS）。
- 间隔乘以或除以数值时返回相同类型的间隔。

## 常见示例

```sql
SELECT YEAR('2018-05-19T11:23:45Z') AS year,
       MONTH('2018-05-19T11:23:45Z') AS month,
       DAYOFMONTH('2018-05-19T11:23:45Z') AS day;
```

```sql
SELECT HOUR('11:23:45') AS hour, MINUTE('11:23:45') AS minute;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-datetime.html)
