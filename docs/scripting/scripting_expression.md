# Lucene expressions 语言（Lucene expressions language）

Lucene 的 expressions 会把 JavaScript 表达式编译为字节码，专为高性能自定义排序和评分函数设计，默认对内联脚本和存储脚本启用。

## 性能

Expressions 的设计目标是拥有与自定义 Lucene 代码相当的性能。这种性能来自比其他脚本引擎更低的每文档开销：expressions 做了更多「前置」工作。

这使得执行速度非常快，甚至比编写原生脚本更快。

## 语法

Expressions 只支持 JavaScript 语法的一个子集：单个表达式。可用的操作符和函数详见 expressions 模块文档。

表达式脚本中可以访问以下变量：

- 文档字段，如 `doc['myfield'].value`
- 字段支持的变量和方法，如 `doc['myfield'].empty`
- 传入脚本的参数，如 `mymodifier`
- 当前文档的评分 `_score`（仅在用于 `script_score` 时可用）

可以把 Expressions 脚本用于 `script_score`、`script_fields`、排序脚本和数值聚合脚本，只需把 `lang` 参数设为 `expression`。

## 数值字段 API

| 表达式 | 描述 |
|---|---|
| `doc['field_name'].value` | 字段值，作为 double 返回 |
| `doc['field_name'].empty` | 布尔值，表示该字段在文档中是否没有值 |
| `doc['field_name'].length` | 该文档中值的数量 |
| `doc['field_name'].min()` | 该文档中字段的最小值 |
| `doc['field_name'].max()` | 该文档中字段的最大值 |
| `doc['field_name'].median()` | 该文档中字段的中位数 |
| `doc['field_name'].avg()` | 该文档中值的平均值 |
| `doc['field_name'].sum()` | 该文档中值的总和 |

当文档完全缺少该字段时，默认值被视为 0。也可以改用其他值，例如 `doc['myfield'].empty ? 100 : doc['myfield'].value`。

当文档对该字段有多个值时，默认返回最小值。也可以选择其他值，例如 `doc['myfield'].sum()`。

布尔字段以数值形式暴露：true 映射为 1，false 映射为 0。例如：

```text
doc['on_sale'].value ? doc['price'].value * 0.5 : doc['price'].value
```

## 日期字段 API

日期字段被视为自 1970 年 1 月 1 日以来的毫秒数，并支持上述数值字段 API，另外还可访问以下日期专用字段：

| 表达式 | 描述 |
|---|---|
| `doc['field_name'].date.centuryOfEra` | 世纪（1–2920000） |
| `doc['field_name'].date.dayOfMonth` | 月份中的第几天（1–31） |
| `doc['field_name'].date.dayOfWeek` | 星期几（1–7，1 表示周一） |
| `doc['field_name'].date.dayOfYear` | 一年中的第几天（1 表示 1 月 1 日） |
| `doc['field_name'].date.era` | 纪元：公元前为 0，公元为 1 |
| `doc['field_name'].date.hourOfDay` | 小时（0–23） |
| `doc['field_name'].date.millisOfDay` | 一天中的毫秒数（0–86399999） |
| `doc['field_name'].date.millisOfSecond` | 一秒中的毫秒数（0–999） |
| `doc['field_name'].date.minuteOfDay` | 一天中的分钟数（0–1439） |
| `doc['field_name'].date.minuteOfHour` | 一小时中的分钟数（0–59） |
| `doc['field_name'].date.monthOfYear` | 一年中的月份（1–12，1 表示一月） |
| `doc['field_name'].date.secondOfDay` | 一天中的秒数（0–86399） |
| `doc['field_name'].date.secondOfMinute` | 一分钟中的秒数（0–59） |
| `doc['field_name'].date.year` | 年份（-292000000 到 292000000） |
| `doc['field_name'].date.yearOfCentury` | 世纪中的年份（1–100） |
| `doc['field_name'].date.yearOfEra` | 纪元中的年份（1–292000000） |

下例展示日期字段 `date0` 与 `date1` 之间相差的年数：

```text
doc['date1'].date.year - doc['date0'].date.year
```

## geo_point 字段 API

| 表达式 | 描述 |
|---|---|
| `doc['field_name'].empty` | 布尔值，表示该字段在文档中是否没有值 |
| `doc['field_name'].lat` | 地理点的纬度 |
| `doc['field_name'].lon` | 地理点的经度 |

下例计算到华盛顿特区的距离（公里）：

```text
haversin(38.9072, 77.0369, doc['field_name'].lat, doc['field_name'].lon)
```

示例中的坐标也可以作为参数传给脚本，例如基于用户的地理位置。

## 限制

与其他脚本语言相比，存在一些限制：

- 只能访问数值、布尔、日期和 `geo_point` 字段。
- 不能使用 stored fields。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting-expression.html)
