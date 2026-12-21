# ES|QL 时间跨度（ES|QL time spans）

时间跨度表示两个日期时间值之间的间隔。目前支持两种类型的时间跨度：

- `DATE_PERIOD` 指定以年、季度、月、周和天为单位的间隔
- `TIME_DURATION` 指定以小时、分钟、秒和毫秒为单位的间隔

时间跨度需要两个要素：一个整数值和一个时间单位。

时间跨度可与分组函数（例如 `BUCKET`）、标量函数（例如 `DATE_TRUNC`）以及算术运算符（例如 `+` 和 `-`）配合使用。使用 `TO_DATEPERIOD`、`TO_TIMEDURATION` 或类型转换运算符 `::DATE_PERIOD`、`::TIME_DURATION` 可将字符串转换为时间跨度。

## 在 ES|QL 中使用时间跨度的示例

与 `BUCKET` 配合使用：

```esql
FROM employees
| WHERE hire_date >= "1985-01-01T00:00:00Z" AND hire_date < "1986-01-01T00:00:00Z"
| STATS hires_per_week = COUNT(*) BY week = BUCKET(hire_date, 1 week)
| SORT week
```

| hires_per_week:long | week:date |
| --- | --- |
| 2 | 1985-02-18T00:00:00.000Z |
| 1 | 1985-05-13T00:00:00.000Z |
| 1 | 1985-07-08T00:00:00.000Z |
| 1 | 1985-09-16T00:00:00.000Z |
| 2 | 1985-10-14T00:00:00.000Z |
| 4 | 1985-11-18T00:00:00.000Z |

与 `DATE_TRUNC` 配合使用：

```esql
FROM employees
| KEEP first_name, last_name, hire_date
| EVAL year_hired = DATE_TRUNC(1 year, hire_date)
```

| first_name:keyword | last_name:keyword | hire_date:date | year_hired:date |
| --- | --- | --- | --- |
| Alejandro | McAlpine | 1991-06-26T00:00:00.000Z | 1991-01-01T00:00:00.000Z |
| Amabile | Gomatam | 1992-11-18T00:00:00.000Z | 1992-01-01T00:00:00.000Z |
| Anneke | Preusig | 1989-06-02T00:00:00.000Z | 1989-01-01T00:00:00.000Z |

与 `+` 和/或 `-` 配合使用：

```esql
FROM sample_data
| WHERE @timestamp > NOW() - 1 hour
```

| @timestamp:date | client_ip:ip | event_duration:long | message:keyword |
| --- | --- | --- | --- |

当时间跨度以字符串格式的命名参数提供时，可以使用 `TO_DATEPERIOD`、`::DATE_PERIOD`、`TO_TIMEDURATION` 或 `::TIME_DURATION` 将其转换为对应的时间跨度值，用于 `+` 和/或 `-` 等算术运算。

```console
POST /_query
{
   "query": """
   FROM employees
   | EVAL x = hire_date + ?timespan::DATE_PERIOD, y = hire_date - TO_DATEPERIOD(?timespan)
   """,
   "params": [{"timespan" : "1 day"}]
}
```

当时间跨度以字符串格式的命名参数提供时，在分组函数和标量函数（例如 `BUCKET` 和 `DATE_TRUNC`）中它会自动转换为对应的时间跨度值。

```console
POST /_query
{
   "query": """
   FROM employees
   | WHERE hire_date >= "1985-01-01T00:00:00Z" AND hire_date < "1986-01-01T00:00:00Z"
   | STATS hires_per_week = COUNT(*) BY week = BUCKET(hire_date, ?timespan)
   | SORT week
   """,
   "params": [{"timespan" : "1 week"}]
}
```

```console
POST /_query
{
   "query": """
   FROM employees
   | KEEP first_name, last_name, hire_date
   | EVAL year_hired = DATE_TRUNC(?timespan, hire_date)
   """,
   "params": [{"timespan" : "1 year"}]
}
```

## 支持的时间单位

| 时间单位 | 有效缩写 |
| --- | --- |
| year（年） | y, yr, years |
| quarter（季度） | q, quarters |
| month（月） | mo, months |
| week（周） | w, weeks |
| day（天） | d, days |
| hour（小时） | h, hours |
| minute（分钟） | min, minutes |
| second（秒） | s, sec, seconds |
| millisecond（毫秒） | ms, milliseconds |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-time-spans.html)
