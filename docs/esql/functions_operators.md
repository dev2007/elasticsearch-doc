# ES|QL 函数和操作符（ES|QL functions and operators）

ES|QL 提供了一套全面的函数和操作符用于处理数据。参考文档分为以下类别：

**函数概览**

- *聚合函数*：AVG、COUNT、COUNT_DISTINCT、MAX、MEDIAN、MEDIAN_ABSOLUTE_DEVIATION、MIN、PERCENTILE、ST_CENTROID_AGG（技术预览）、ST_EXTENT_AGG（技术预览）、STD_DEV、SUM、TOP、VALUES、WEIGHTED_AVG
- *分组函数*：BUCKET、CATEGORIZE（技术预览——注意：需要白金版许可）
- *条件函数和表达式*：CASE、COALESCE、GREATEST、LEAST
- *日期和时间函数*：DATE_DIFF、DATE_EXTRACT、DATE_FORMAT、DATE_PARSE、DATE_TRUNC、NOW
- *IP 函数*：CIDR_MATCH、IP_PREFIX
- *数学函数*：ABS、ACOS、ASIN、ATAN、ATAN2、CBRT、CEIL、COS、COSH、E、EXP、FLOOR、HYPOT、LOG、LOG10、PI、POW、ROUND、SIGNUM、SIN、SINH、SQRT、TAN、TANH、TAU
- *搜索函数*：KQL（技术预览）、MATCH（技术预览）、QSTR（技术预览）
- *空间函数*：ST_DISTANCE、ST_INTERSECTS、ST_DISJOINT、ST_CONTAINS、ST_WITHIN、ST_X、ST_Y、ST_ENVELOPE（技术预览）、ST_XMAX（技术预览）、ST_XMIN（技术预览）、ST_YMAX（技术预览）、ST_YMIN（技术预览）
- *字符串函数*：BIT_LENGTH、BYTE_LENGTH、CONCAT、ENDS_WITH、FROM_BASE64、HASH、LEFT、LENGTH、LOCATE、LTRIM、MD5、REPEAT、REPLACE、REVERSE、RIGHT、RTRIM、SHA1、SHA256、SPACE、SPLIT、STARTS_WITH、SUBSTRING、TO_BASE64、TO_LOWER、TO_UPPER、TRIM
- *类型转换函数*：TO_BOOLEAN、TO_CARTESIANPOINT、TO_CARTESIANSHAPE、TO_DATEPERIOD（技术预览）、TO_DATETIME、TO_DATE_NANOS、TO_DEGREES、TO_DOUBLE、TO_GEOPOINT、TO_GEOSHAPE、TO_INTEGER、TO_IP、TO_LONG、TO_RADIANS、TO_STRING、TO_TIMEDURATION（技术预览）、TO_UNSIGNED_LONG（技术预览）、TO_VERSION
- *多值函数*：MV_APPEND、MV_AVG、MV_CONCAT、MV_COUNT、MV_DEDUPE、MV_FIRST、MV_LAST、MV_MAX、MV_MEDIAN、MV_MEDIAN_ABSOLUTE_DEVIATION、MV_MIN、MV_PERCENTILE、MV_PSERIES_WEIGHTED_SUM、MV_SORT、MV_SLICE、MV_SUM、MV_ZIP

**操作符概览**

- 操作符
  - 二元操作符
  - 一元操作符
  - 逻辑操作符
  - IS NULL 与 IS NOT NULL 谓词
  - Cast（`::`）
  - IN
  - LIKE
  - RLIKE
  - 搜索操作符（技术预览）

## 条件函数和表达式

条件函数以 if-else 方式求值并返回其参数之一。ES|QL 支持以下条件函数：

- CASE
- COALESCE
- GREATEST
- LEAST

### CASE

**语法**

```text
CASE(condition, trueValue, elseValue)
```

**参数**

- `condition` — 条件。
- `trueValue` — 对应条件第一个求值为 true 时返回的值。没有条件匹配时返回默认值。
- `elseValue` — 没有条件求值为 true 时返回的值。

**描述**

接受成对的条件和值。函数返回第一个求值为 true 的条件所属的值。如果参数个数为奇数，最后一个参数是默认值，在没有条件匹配时返回。如果参数个数为偶数且没有条件匹配，函数返回 null。

**示例**

判断员工是单语、双语还是多语：

```esql
FROM employees
| EVAL type = CASE(
    languages <= 1, "monolingual",
    languages <= 2, "bilingual",
     "polyglot")
| KEEP emp_no, languages, type
```

基于日志消息计算总连接成功率：

```esql
FROM sample_data
| EVAL successful = CASE(
    STARTS_WITH(message, "Connected to"), 1,
    message == "Connection error", 0
  )
| STATS success_rate = AVG(successful)
```

把每小时错误率计算为日志消息总数的百分比：

```esql
FROM sample_data
| EVAL error = CASE(message LIKE "*error*", 1, 0)
| EVAL hour = DATE_TRUNC(1 hour, @timestamp)
| STATS error_rate = AVG(error) by hour
| SORT hour
```

### COALESCE

**语法**

```text
COALESCE(first, rest)
```

**参数**

- `first` — 求值的表达式。
- `rest` — 其他求值的表达式。

**描述**

返回其参数中第一个不为 null 的值。如果所有参数都为 null，返回 null。

**示例**

```esql
ROW a=null, b="b"
| EVAL COALESCE(a, b)
```

### GREATEST

**语法**

```text
GREATEST(first, rest)
```

**参数**

- `first` — 要求值的第一个列。
- `rest` — 要求值的其余列。

**描述**

返回多个列中的最大值。类似 MV_MAX，但设计为一次对多列运行。

对 keyword 或 text 字段运行时，返回按字母顺序最后的字符串。对布尔列运行时，任一值为 true 则返回 true。

**示例**

```esql
ROW a = 10, b = 20
| EVAL g = GREATEST(a, b)
```

### LEAST

**语法**

```text
LEAST(first, rest)
```

**参数**

- `first` — 要求值的第一个列。
- `rest` — 要求值的其余列。

**描述**

返回多个列中的最小值。类似 MV_MIN，但设计为一次对多列运行。

**示例**

```esql
ROW a = 10, b = 20
| EVAL l = LEAST(a, b)
```

## 日期和时间函数

ES|QL 支持以下日期时间函数：

- DATE_DIFF
- DATE_EXTRACT
- DATE_FORMAT
- DATE_PARSE
- DATE_TRUNC
- NOW

### DATE_DIFF

**语法**

```text
DATE_DIFF(unit, startTimestamp, endTimestamp)
```

**参数**

- `unit` — 时间差单位。
- `startTimestamp` — 表示开始时间戳的字符串。
- `endTimestamp` — 表示结束时间戳的字符串。

**描述**

用 endTimestamp 减去 startTimestamp 并返回以 unit 为倍数的差值。如果 startTimestamp 晚于 endTimestamp，返回负值。

日期时间差值单位：

| unit | 缩写 |
|---|---|
| year | years, yy, yyyy |
| quarter | quarters, qq, q |
| month | months, mm, m |
| dayofyear | dy, y |
| day | days, dd, d |
| week | weeks, wk, ww |
| weekday | weekdays, dw |
| hour | hours, hh |
| minute | minutes, mi, n |
| second | seconds, ss, s |
| millisecond | milliseconds, ms |
| microsecond | microseconds, mcs |
| nanosecond | nanoseconds, ns |

注意：虽然该函数支持的单位与 ES|QL 支持的时间跨度字面量有重叠，但这两个集合是独立的，不可互换。同样，支持的缩写与其他成熟产品中该函数的实现共享，不一定与 Elasticsearch 使用的日期时间命名法一致。

**示例**

```esql
ROW date1 = TO_DATETIME("2023-12-02T11:00:00.000Z"), date2 = TO_DATETIME("2023-12-02T11:00:00.001Z")
| EVAL dd_ms = DATE_DIFF("microseconds", date1, date2)
```

按日历单位（如年、月等）相减时只计算完整流逝的单位。要避免这一点并获得余数，直接切换到下一个更小的单位并相应地进行日期计算：

```esql
ROW end_23=TO_DATETIME("2023-12-31T23:59:59.999Z"),
  start_24=TO_DATETIME("2024-01-01T00:00:00.000Z"),
    end_24=TO_DATETIME("2024-12-31T23:59:59.999")
| EVAL end23_to_start24=DATE_DIFF("year", end_23, start_24)
| EVAL end23_to_end24=DATE_DIFF("year", end_23, end_24)
| EVAL start_to_end_24=DATE_DIFF("year", start_24, end_24)
```

### DATE_EXTRACT

**语法**

```text
DATE_EXTRACT(datePart, date)
```

**参数**

- `datePart` — 要提取的日期部分。可以是：aligned_day_of_week_in_month、aligned_day_of_week_in_year、aligned_week_of_month、aligned_week_of_year、ampm_of_day、clock_hour_of_ampm、clock_hour_of_day、day_of_month、day_of_week、day_of_year、epoch_day、era、hour_of_ampm、hour_of_day、instant_seconds、micro_of_day、micro_of_second、milli_of_day、milli_of_second、minute_of_day、minute_of_hour、month_of_year、nano_of_day、nano_of_second、offset_seconds、proleptic_month、second_of_day、second_of_minute、year 或 year_of_era。这些值的描述参见 java.time.temporal.ChronoField。为 null 时函数返回 null。
- `date` — 日期表达式。为 null 时函数返回 null。

**描述**

提取日期的各个部分，如年、月、日、小时。

**示例**

```esql
ROW date = DATE_PARSE("yyyy-MM-dd", "2022-05-06")
| EVAL year = DATE_EXTRACT("year", date)
```

查找任意日期在营业时间之外（上午 9 点前或下午 5 点后）发生的所有事件：

```esql
FROM sample_data
| WHERE DATE_EXTRACT("hour_of_day", @timestamp) < 9 AND DATE_EXTRACT("hour_of_day", @timestamp) >= 17
```

### DATE_FORMAT

**语法**

```text
DATE_FORMAT(dateFormat, date)
```

**参数**

- `dateFormat` — 日期格式（可选）。未指定格式时使用 yyyy-MM-dd'T'HH:mm:ss.SSSZ 格式。为 null 时函数返回 null。
- `date` — 日期表达式。为 null 时函数返回 null。

**描述**

按提供的格式返回日期的字符串表示。

**示例**

```esql
FROM employees
| KEEP first_name, last_name, hire_date
| EVAL hired = DATE_FORMAT("yyyy-MM-dd", hire_date)
```

### DATE_PARSE

**语法**

```text
DATE_PARSE(datePattern, dateString)
```

**参数**

- `datePattern` — 日期格式。语法参见 DateTimeFormatter 文档。为 null 时函数返回 null。
- `dateString` — 字符串形式的日期表达式。为 null 或空字符串时函数返回 null。

**描述**

用第一个参数指定的格式解析第二个参数，返回日期。

**示例**

```esql
ROW date_string = "2022-05-06"
| EVAL date = DATE_PARSE("yyyy-MM-dd", date_string)
```

### DATE_TRUNC

**语法**

```text
DATE_TRUNC(interval, date)
```

**参数**

- `interval` — 区间；用时间跨度字面量语法表示。
- `date` — 日期表达式。

**描述**

把日期向下取整到最近的区间。

**示例**

```esql
FROM employees
| KEEP first_name, last_name, hire_date
| EVAL year_hired = DATE_TRUNC(1 year, hire_date)
```

结合 STATS 创建日期直方图，例如每年的招聘人数：

```esql
FROM employees
| EVAL year = DATE_TRUNC(1 year, hire_date)
| STATS hires = COUNT(emp_no) BY year
| SORT year
```

或每小时错误率：

```esql
FROM sample_data
| EVAL error = CASE(message LIKE "*error*", 1, 0)
| EVAL hour = DATE_TRUNC(1 hour, @timestamp)
| STATS error_rate = AVG(error) by hour
| SORT hour
```

### NOW

**语法**

```text
NOW()
```

**描述**

返回当前日期和时间。

**示例**

```esql
ROW current_date = NOW()
```

检索最近一小时的日志：

```esql
FROM sample_data
| WHERE @timestamp > NOW() - 1 hour
```

## IP 函数

ES|QL 支持以下 IP 函数：

- CIDR_MATCH
- IP_PREFIX

### CIDR_MATCH

**语法**

```text
CIDR_MATCH(ip, blockX)
```

**参数**

- `ip` — ip 类型的 IP 地址（支持 IPv4 与 IPv6）。
- `blockX` — 用于测试 IP 的 CIDR 块。

**描述**

如果提供的 IP 包含在提供的某个 CIDR 块中，返回 true。

**示例**

```esql
FROM hosts
| WHERE CIDR_MATCH(ip1, "127.0.0.2/32", "127.0.0.3/32")
| KEEP card, host, ip0, ip1
```

### IP_PREFIX

**语法**

```text
IP_PREFIX(ip, prefixLengthV4, prefixLengthV6)
```

**参数**

- `ip` — ip 类型的 IP 地址（支持 IPv4 与 IPv6）。
- `prefixLengthV4` — IPv4 地址的前缀长度。
- `prefixLengthV6` — IPv6 地址的前缀长度。

**描述**

把 IP 截断到给定的前缀长度。

**示例**

```esql
row ip4 = to_ip("1.2.3.4"), ip6 = to_ip("fe80::cae2:65ff:fece:feb9")
| eval ip4_prefix = ip_prefix(ip4, 24, 0), ip6_prefix = ip_prefix(ip6, 0, 112);
```

## 数学函数

ES|QL 支持以下数学函数：ABS、ACOS、ASIN、ATAN、ATAN2、CBRT、CEIL、COS、COSH、E、EXP、FLOOR、HYPOT、LOG、LOG10、PI、POW、ROUND、SIGNUM、SIN、SINH、SQRT、TAN、TANH、TAU。

### ABS

**语法**

```text
ABS(number)
```

**描述**

返回绝对值。参数为 null 时返回 null。

**示例**

```esql
ROW number = -1.0
| EVAL abs_number = ABS(number)
```

```esql
FROM employees
| KEEP first_name, last_name, height
| EVAL abs_height = ABS(0.0 - height)
```

### ACOS

**语法**

```text
ACOS(number)
```

**描述**

返回反余弦。

### ASIN

**语法**

```text
ASIN(number)
```

**描述**

返回反正弦。

### ATAN

**语法**

```text
ATAN(number)
```

**描述**

返回反正切。

### ATAN2

**语法**

```text
ATAN2(numberY, numberX)
```

**描述**

返回坐标 (numberX, numberY) 的反正切。

### CBRT

**语法**

```text
CBRT(number)
```

**描述**

返回数字的立方根。输入可以是任何数值，返回值始终为 double。无穷大的立方根为 null。

**示例**

```esql
ROW d = 1000.0
| EVAL c = cbrt(d)
```

### CEIL

**语法**

```text
CEIL(number)
```

**描述**

把数字向上取整到最近的整数。对 long（含 unsigned）与 integer 是空操作；对 double 类似 Math.ceil 选取最接近整数的 double 值。

**示例**

```esql
ROW a=1.8
| EVAL a=CEIL(a)
```

### COS

**语法**

```text
COS(angle)
```

**描述**

返回余弦。

### COSH

**语法**

```text
COSH(number)
```

**描述**

返回双曲余弦。

### E

**语法**

```text
E()
```

**描述**

返回欧拉数。

**示例**

```esql
ROW E()
```

### EXP

**语法**

```text
EXP(number)
```

**描述**

返回 e 的给定 number 次幂的值。

**示例**

```esql
ROW d = 5.0
| EVAL s = EXP(d)
```

### FLOOR

**语法**

```text
FLOOR(number)
```

**描述**

把数字向下取整到最近的整数。对 long（含 unsigned）与 integer 是空操作；对 double 类似 Math.floor 选取最接近整数的 double 值。

**示例**

```esql
ROW a=1.8
| EVAL a=FLOOR(a)
```

### HYPOT

**语法**

```text
HYPOT(number1, number2)
```

**描述**

返回两个数的斜边值。输入可以是任何数值，返回值始终为 double。无穷大的斜边为 null。

**示例**

```esql
ROW a = 3.0, b = 4.0
| EVAL c = HYPOT(a, b)
```

### LOG

**语法**

```text
LOG(base, number)
```

**描述**

返回值以 base 为底的对数。未提供 base 时返回自然对数（以 e 为底）。输入可以是任何数值，返回值始终为 double。零、负数的对数以及底数为 1 时返回 null 并发出警告。

**示例**

```esql
ROW base = 2.0, value = 8.0
| EVAL s = LOG(base, value)
```

```esql
row value = 100
| EVAL s = LOG(value);
```

### LOG10

**语法**

```text
LOG10(number)
```

**描述**

返回值以 10 为底的对数。输入可以是任何数值，返回值始终为 double。0 与负数的对数返回 null 并发出警告。

**示例**

```esql
ROW d = 1000.0
| EVAL s = LOG10(d)
```

### PI

**语法**

```text
PI()
```

**描述**

返回 Pi，即圆的周长与直径之比。

**示例**

```esql
ROW PI()
```

### POW

**语法**

```text
POW(base, exponent)
```

**描述**

返回 base 的 exponent 次幂的值。double 结果仍可能溢出；此时返回 null。指数可以是分数，类似执行开方——例如指数 0.5 给出底数的平方根。

**示例**

```esql
ROW base = 2.0, exponent = 2
| EVAL result = POW(base, exponent)
```

```esql
ROW base = 4, exponent = 0.5
| EVAL s = POW(base, exponent)
```

### ROUND

**语法**

```text
ROUND(number, decimals)
```

**描述**

把数字四舍五入到指定的小数位数。默认 0，返回最近的整数。精度为负数时，四舍五入到小数点左侧的位数。

**示例**

```esql
FROM employees
| KEEP first_name, last_name, height
| EVAL height_ft = ROUND(height * 3.281, 1)
```

### SIGNUM

**语法**

```text
SIGNUM(number)
```

**描述**

返回给定数字的符号。负数返回 -1，0 返回 0，正数返回 1。

**示例**

```esql
ROW d = 100.0
| EVAL s = SIGNUM(d)
```

### SIN

**语法**

```text
SIN(angle)
```

**描述**

返回正弦。

### SINH

**语法**

```text
SINH(number)
```

**描述**

返回双曲正弦。

### SQRT

**语法**

```text
SQRT(number)
```

**描述**

返回数字的平方根。输入可以是任何数值，返回值始终为 double。负数与无穷大的平方根为 null。

**示例**

```esql
ROW d = 100.0
| EVAL s = SQRT(d)
```

### TAN

**语法**

```text
TAN(angle)
```

**描述**

返回正切。

### TANH

**语法**

```text
TANH(number)
```

**描述**

返回双曲正切。

### TAU

**语法**

```text
TAU()
```

**描述**

返回圆的周长与半径之比。

**示例**

```esql
ROW TAU()
```

## 全文搜索函数

全文函数用于在字段中搜索文本。查询在搜索前会经过文本分析。

全文函数可用于匹配多值字段。包含与全文查询匹配的值的多值字段被视为匹配该查询。

全文搜索的限制信息参见全文搜索限制。

ES|QL 支持以下全文搜索函数（均为技术预览）：

- KQL
- MATCH
- QSTR

### KQL

> 不要在生产环境中使用。此功能处于技术预览阶段，未来版本中可能会更改或移除。

**语法**

```text
KQL(query)
```

**参数**

- `query` — KQL 查询字符串格式的查询字符串。

**描述**

执行 KQL 查询。如果提供的 KQL 查询字符串匹配该行，返回 true。

**示例**

```esql
FROM books
| WHERE KQL("author: Faulkner")
| KEEP book_no, author
| SORT book_no
| LIMIT 5
```

### MATCH

> 不要在生产环境中使用。此功能处于技术预览阶段，未来版本中可能会更改或移除。

**语法**

```text
MATCH(field, query, options)
```

**参数**

- `field` — 查询针对的字段。
- `query` — 要在提供的字段中查找的值。
- `options` — （可选）作为函数命名参数的 match 额外选项。更多信息参见 match 查询。

**描述**

用 MATCH 对指定字段执行 match 查询。使用 MATCH 等效于使用 Elasticsearch Query DSL 中的 match 查询。MATCH 可用于 text 家族字段（如 text 与 semantic_text）以及其他字段类型（如 keyword、布尔、日期和数值类型）。MATCH 可以用函数命名参数指定 match 查询的额外选项，支持所有 match 查询参数。要使用简化语法，可以用 `:` 匹配操作符代替 MATCH。如果提供的查询匹配该行，MATCH 返回 true。

**支持的函数命名参数**

| 名称 | 类型 | 描述 |
|---|---|---|
| fuzziness | keyword | 匹配允许的最大编辑距离。 |
| auto_generate_synonyms_phrase_query | boolean | 为 true 时，自动为多词同义词创建 match phrase 查询。默认 true。 |
| analyzer | keyword | 用于把查询值中的文本转换为分词的分析器。默认为字段映射的索引期分析器；未映射时使用索引的默认分析器。 |
| minimum_should_match | integer | 文档被返回必须匹配的最小子句数。 |
| zero_terms_query | keyword | 分析器移除所有分词（如使用 stop filter）时，指示返回全部文档还是不返回。默认 none。 |
| boost | float | 用于降低或提高查询相关性评分的浮点数。默认 1.0。 |
| fuzzy_transpositions | boolean | 为 true 时，模糊匹配的编辑包括两个相邻字符的移位（ab → ba）。默认 true。 |
| fuzzy_rewrite | keyword | 用于重写查询的方法。有效值与更多信息参见 rewrite 参数。fuzziness 参数不为 0 时，match 查询默认使用 top_terms_blended_freqs_${max_expansions} 的 fuzzy_rewrite 方法。 |
| prefix_length | integer | 模糊匹配时保持不变的起始字符数。默认 0。 |
| lenient | boolean | 为 false 时返回基于格式的错误，例如为数值字段提供文本查询值。默认 false。 |
| operator | keyword | 用于解释查询值中文本的布尔逻辑。默认 OR。 |
| max_expansions | integer | 查询可扩展到的最大词条数。默认 50。 |

**示例**

```esql
FROM books
| WHERE MATCH(author, "Faulkner")
| KEEP book_no, author
| SORT book_no
| LIMIT 5
```

```esql
FROM books
| WHERE MATCH(title, "Hobbit Back Again", {"operator": "AND"})
| KEEP title;
```

### QSTR

> 不要在生产环境中使用。此功能处于技术预览阶段，未来版本中可能会更改或移除。

**语法**

```text
QSTR(query)
```

**参数**

- `query` — Lucene 查询字符串格式的查询字符串。

**描述**

执行 query string 查询。如果提供的查询字符串匹配该行，返回 true。

**示例**

```esql
FROM books
| WHERE QSTR("author: Faulkner")
| KEEP book_no, author
| SORT book_no
| LIMIT 5
```

## 空间函数

ES|QL 支持以下空间函数：ST_DISTANCE、ST_INTERSECTS、ST_DISJOINT、ST_CONTAINS、ST_WITHIN、ST_X、ST_Y、ST_ENVELOPE（技术预览）、ST_XMAX（技术预览）、ST_XMIN（技术预览）、ST_YMAX（技术预览）、ST_YMIN（技术预览）。

### ST_DISTANCE

**语法**

```text
ST_DISTANCE(geomA, geomB)
```

**参数**

- `geomA` — geo_point 或 cartesian_point 类型的表达式。为 null 时函数返回 null。
- `geomB` — geo_point 或 cartesian_point 类型的表达式。为 null 时函数返回 null。第二个参数必须与第一个具有相同的坐标系——不能混合 geo_point 与 cartesian_point 参数。

**描述**

计算两点之间的距离。对笛卡尔几何，这是与原始坐标同单位的勾股距离；对地理几何，这是沿大圆的圆周距离（米）。

**示例**

```esql
FROM airports
| WHERE abbrev == "CPH"
| EVAL distance = ST_DISTANCE(location, city_location)
| KEEP abbrev, name, location, city_location, distance
```

### ST_INTERSECTS

**语法**

```text
ST_INTERSECTS(geomA, geomB)
```

**参数**

- `geomA` — geo_point、cartesian_point、geo_shape 或 cartesian_shape 类型的表达式。为 null 时函数返回 null。
- `geomB` — 同上类型。为 null 时函数返回 null。第二个参数必须与第一个具有相同的坐标系——不能混合 geo_* 与 cartesian_* 参数。

**描述**

如果两个几何相交则返回 true。只要它们有任何公共点（包括内部点——沿线的点或面内的点）即相交。这是 ST_DISJOINT 函数的反函数。数学表示：ST_Intersects(A, B) ⇔ A ⋂ B ≠ ∅。

**示例**

```esql
FROM airports
| WHERE ST_INTERSECTS(location, TO_GEOSHAPE("POLYGON((42 14, 43 14, 43 15, 42 15, 42 14))"))
```

### ST_DISJOINT

**语法**

```text
ST_DISJOINT(geomA, geomB)
```

**参数**

同 ST_INTERSECTS。

**描述**

返回两个几何或几何列是否不相交。这是 ST_INTERSECTS 函数的反函数。数学表示：ST_Disjoint(A, B) ⇔ A ⋂ B = ∅。

**示例**

```esql
FROM airport_city_boundaries
| WHERE ST_DISJOINT(city_boundary, TO_GEOSHAPE("POLYGON((-10 -60, 120 -60, 120 60, -10 60, -10 -60))"))
| KEEP abbrev, airport, region, city, city_location
```

### ST_CONTAINS

**语法**

```text
ST_CONTAINS(geomA, geomB)
```

**参数**

同 ST_INTERSECTS。

**描述**

返回第一个几何是否包含第二个几何。这是 ST_WITHIN 函数的反函数。

**示例**

```esql
FROM airport_city_boundaries
| WHERE ST_CONTAINS(city_boundary, TO_GEOSHAPE("POLYGON((109.35 18.3, 109.45 18.3, 109.45 18.4, 109.35 18.4, 109.35 18.3))"))
| KEEP abbrev, airport, region, city, city_location
```

### ST_WITHIN

**语法**

```text
ST_WITHIN(geomA, geomB)
```

**参数**

同 ST_INTERSECTS。

**描述**

返回第一个几何是否在第二个几何之内。这是 ST_CONTAINS 函数的反函数。

**示例**

```esql
FROM airport_city_boundaries
| WHERE ST_WITHIN(city_boundary, TO_GEOSHAPE("POLYGON((109.1 18.15, 109.6 18.15, 109.6 18.65, 109.1 18.65, 109.1 18.15))"))
| KEEP abbrev, airport, region, city, city_location
```

### ST_X

**语法**

```text
ST_X(point)
```

**参数**

- `point` — geo_point 或 cartesian_point 类型的表达式。为 null 时函数返回 null。

**描述**

从提供的点提取 x 坐标。如果点是 geo_point 类型，等效于提取经度值。

**示例**

```esql
ROW point = TO_GEOPOINT("POINT(42.97109629958868 14.7552534006536)")
| EVAL x =  ST_X(point), y = ST_Y(point)
```

### ST_Y

**语法**

```text
ST_Y(point)
```

**参数**

- `point` — geo_point 或 cartesian_point 类型的表达式。为 null 时函数返回 null。

**描述**

从提供的点提取 y 坐标。如果点是 geo_point 类型，等效于提取纬度值。

**示例**

```esql
ROW point = TO_GEOPOINT("POINT(42.97109629958868 14.7552534006536)")
| EVAL x =  ST_X(point), y = ST_Y(point)
```

### ST_ENVELOPE / ST_XMAX / ST_XMIN / ST_YMAX / ST_YMIN

以上五个函数（技术预览）分别返回几何的包络、最大/最小 x 坐标、最大/最小 y 坐标，语法与 ST_X/ST_Y 类似。

## 字符串函数

ES|QL 支持以下字符串函数：BIT_LENGTH、BYTE_LENGTH、CONCAT、ENDS_WITH、FROM_BASE64、HASH、LEFT、LENGTH、LOCATE、LTRIM、MD5、REPEAT、REPLACE、REVERSE、RIGHT、RTRIM、SHA1、SHA256、SPACE、SPLIT、STARTS_WITH、SUBSTRING、TO_BASE64、TO_LOWER、TO_UPPER、TRIM。

### BIT_LENGTH

**语法**

```text
BIT_LENGTH(string)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回字符串的位长度。所有字符串均为 UTF-8，单个字符可能占用多个字节。

**示例**

```esql
FROM airports
| WHERE country == "India"
| KEEP city
| EVAL fn_length = LENGTH(city), fn_bit_length = BIT_LENGTH(city)
```

### BYTE_LENGTH

**语法**

```text
BYTE_LENGTH(string)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回字符串的字节长度。所有字符串均为 UTF-8，单个字符可能占用多个字节。

**示例**

```esql
FROM airports
| WHERE country == "India"
| KEEP city
| EVAL fn_length = LENGTH(city), fn_byte_length = BYTE_LENGTH(city)
```

### CONCAT

**语法**

```text
CONCAT(string1, string2)
```

**参数**

- `string1` / `string2` — 要连接的字符串。

**描述**

连接两个或多个字符串。

**示例**

```esql
FROM employees
| KEEP first_name, last_name
| EVAL fullname = CONCAT(first_name, " ", last_name)
```

### ENDS_WITH

**语法**

```text
ENDS_WITH(str, suffix)
```

**参数**

- `str` — 字符串表达式。为 null 时函数返回 null。
- `suffix` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回一个布尔值，指示 keyword 字符串是否以另一个字符串结尾。

**示例**

```esql
FROM employees
| KEEP last_name
| EVAL ln_E = ENDS_WITH(last_name, "d")
```

### FROM_BASE64

**语法**

```text
FROM_BASE64(string)
```

**参数**

- `string` — base64 字符串。

**描述**

解码 base64 字符串。

**示例**

```esql
row a = "ZWxhc3RpYw=="
| eval d = from_base64(a)
```

### HASH

**语法**

```text
HASH(algorithm, input)
```

**参数**

- `algorithm` — 要使用的哈希算法。
- `input` — 要哈希的输入。

**描述**

使用多种算法（如 MD5、SHA、SHA-224、SHA-256、SHA-384、SHA-512）计算输入的哈希。

**示例**

```esql
FROM sample_data
| WHERE message != "Connection error"
| EVAL md5 = hash("md5", message), sha256 = hash("sha256", message)
| KEEP message, md5, sha256;
```

### LEFT

**语法**

```text
LEFT(string, length)
```

**参数**

- `string` — 从中返回子字符串的字符串。
- `length` — 要返回的字符数。

**描述**

返回从 string 左侧开始提取 length 个字符的子字符串。

**示例**

```esql
FROM employees
| KEEP last_name
| EVAL left = LEFT(last_name, 3)
| SORT last_name ASC
| LIMIT 5
```

### LENGTH

**语法**

```text
LENGTH(string)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回字符串的字符长度。所有字符串均为 UTF-8，单个字符可能占用多个字节。

**示例**

```esql
FROM airports
| WHERE country == "India"
| KEEP city
| EVAL fn_length = LENGTH(city)
```

### LOCATE

**语法**

```text
LOCATE(string, substring, start)
```

**参数**

- `string` — 输入字符串。
- `substring` — 要在输入字符串中定位的子字符串。
- `start` — 起始索引。

**描述**

返回一个整数，指示 keyword 子字符串在另一个字符串中的位置。找不到子字符串时返回 0。注意字符串位置从 1 开始。

**示例**

```esql
row a = "hello"
| eval a_ll = locate(a, "ll")
```

### LTRIM

**语法**

```text
LTRIM(string)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。

**描述**

移除字符串的前导空白。

**示例**

```esql
ROW message = "   some text  ",  color = " red "
| EVAL message = LTRIM(message)
| EVAL color = LTRIM(color)
| EVAL message = CONCAT("'", message, "'")
| EVAL color = CONCAT("'", color, "'")
```

### MD5

**语法**

```text
MD5(input)
```

**参数**

- `input` — 要哈希的输入。

**描述**

计算输入的 MD5 哈希。

**示例**

```esql
FROM sample_data
| WHERE message != "Connection error"
| EVAL md5 = md5(message)
| KEEP message, md5;
```

### REPEAT

**语法**

```text
REPEAT(string, number)
```

**参数**

- `string` — 字符串表达式。
- `number` — 重复次数。

**描述**

返回由 string 与自身连接指定次数构成的字符串。

**示例**

```esql
ROW a = "Hello!"
| EVAL triple_a = REPEAT(a, 3);
```

### REPLACE

**语法**

```text
REPLACE(string, regex, newString)
```

**参数**

- `string` — 字符串表达式。
- `regex` — 正则表达式。
- `newString` — 替换字符串。

**描述**

该函数把字符串 str 中正则表达式 regex 的任何匹配替换为替换字符串 newStr。

**示例**

把所有出现的 "World" 替换为 "Universe"：

```esql
ROW str = "Hello World"
| EVAL str = REPLACE(str, "World", "Universe")
| KEEP str
```

### REVERSE

**语法**

```text
REVERSE(str)
```

**参数**

- `str` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回一个表示输入字符串逆序的新字符串。

如果 Elasticsearch 运行在低于 20 的 JDK 版本上，将无法正确反转字素簇（Grapheme Clusters）。Elastic Cloud 与 Elasticsearch 捆绑的 JDK 都使用较新的 JDK。但如果你显式切换到较旧的 JDK，会看到 "👍🏽😊" 被反转成 "🏽👍😊" 而非正确的 "😊👍🏽"。

REVERSE 也支持 unicode！它在反转时保持 unicode 字素簇完整：

```esql
ROW bending_arts = "💧🪨🔥💨" | EVAL bending_arts_reversed = REVERSE(bending_arts);
```

**示例**

```esql
ROW message = "Some Text" | EVAL message_reversed = REVERSE(message);
```

### RIGHT

**语法**

```text
RIGHT(string, length)
```

**参数**

- `string` — 从中返回子字符串的字符串。
- `length` — 要返回的字符数。

**描述**

返回从 str 右侧开始提取 length 个字符的子字符串。

**示例**

```esql
FROM employees
| KEEP last_name
| EVAL right = RIGHT(last_name, 3)
| SORT last_name ASC
| LIMIT 5
```

### RTRIM

**语法**

```text
RTRIM(string)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。

**描述**

移除字符串的尾部空白。

**示例**

```esql
ROW message = "   some text  ",  color = " red "
| EVAL message = RTRIM(message)
| EVAL color = RTRIM(color)
| EVAL message = CONCAT("'", message, "'")
| EVAL color = CONCAT("'", color, "'")
```

### SHA1

**语法**

```text
SHA1(input)
```

**参数**

- `input` — 要哈希的输入。

**描述**

计算输入的 SHA1 哈希。

**示例**

```esql
FROM sample_data
| WHERE message != "Connection error"
| EVAL sha1 = sha1(message)
| KEEP message, sha1;
```

### SHA256

**语法**

```text
SHA256(input)
```

**参数**

- `input` — 要哈希的输入。

**描述**

计算输入的 SHA256 哈希。

**示例**

```esql
FROM sample_data
| WHERE message != "Connection error"
| EVAL sha256 = sha256(message)
| KEEP message, sha256;
```

### SPACE

**语法**

```text
SPACE(number)
```

**参数**

- `number` — 结果中空格的数量。

**描述**

返回由 number 个空格组成的字符串。

**示例**

```esql
ROW message = CONCAT("Hello", SPACE(1), "World!");
```

### SPLIT

**语法**

```text
SPLIT(string, delim)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。
- `delim` — 定界符。当前仅支持单字节定界符。

**描述**

把单值字符串拆分为多个字符串。

**示例**

```esql
ROW words="foo;bar;baz;qux;quux;corge"
| EVAL word = SPLIT(words, ";")
```

### STARTS_WITH

**语法**

```text
STARTS_WITH(str, prefix)
```

**参数**

- `str` — 字符串表达式。为 null 时函数返回 null。
- `prefix` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回一个布尔值，指示 keyword 字符串是否以另一个字符串开头。

**示例**

```esql
FROM employees
| KEEP last_name
| EVAL ln_S = STARTS_WITH(last_name, "B")
```

### SUBSTRING

**语法**

```text
SUBSTRING(string, start, length)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。
- `start` — 起始位置。
- `length` — 从起始位置开始的子字符串长度。可选；省略时返回 start 之后的全部位置。

**描述**

返回由起始位置和可选长度指定的字符串子字符串。

**示例**

返回每个姓氏的前三个字符：

```esql
FROM employees
| KEEP last_name
| EVAL ln_sub = SUBSTRING(last_name, 1, 3)
```

负的起始位置被解释为相对于字符串末尾。返回每个姓氏的最后三个字符：

```esql
FROM employees
| KEEP last_name
| EVAL ln_sub = SUBSTRING(last_name, -3, 3)
```

省略 length 时，substring 返回字符串的其余部分。返回除第一个字符外的所有字符：

```esql
FROM employees
| KEEP last_name
| EVAL ln_sub = SUBSTRING(last_name, 2)
```

### TO_BASE64

**语法**

```text
TO_BASE64(string)
```

**参数**

- `string` — 字符串。

**描述**

把字符串编码为 base64 字符串。

**示例**

```esql
row a = "elastic"
| eval e = to_base64(a)
```

### TO_LOWER

**语法**

```text
TO_LOWER(str)
```

**参数**

- `str` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回表示输入字符串转换为小写的新字符串。

**示例**

```esql
ROW message = "Some Text"
| EVAL message_lower = TO_LOWER(message)
```

### TO_UPPER

**语法**

```text
TO_UPPER(str)
```

**参数**

- `str` — 字符串表达式。为 null 时函数返回 null。

**描述**

返回表示输入字符串转换为大写的新字符串。

**示例**

```esql
ROW message = "Some Text"
| EVAL message_upper = TO_UPPER(message)
```

### TRIM

**语法**

```text
TRIM(string)
```

**参数**

- `string` — 字符串表达式。为 null 时函数返回 null。

**描述**

移除字符串的前导与尾部空白（等效于同时执行 LTRIM 与 RTRIM）。

## 类型转换函数

ES|QL 支持以下类型转换函数：

- TO_BOOLEAN — 把值转换为 boolean。
- TO_CARTESIANPOINT — 把值转换为 cartesian_point。
- TO_CARTESIANSHAPE — 把值转换为 cartesian_shape。
- TO_DATEPERIOD（技术预览）— 把值转换为 date_period。
- TO_DATETIME — 把值转换为 date。
- TO_DATE_NANOS — 把值转换为纳秒精度的日期。
- TO_DEGREES — 把弧度转换为度。
- TO_DOUBLE — 把值转换为 double。
- TO_GEOPOINT — 把值转换为 geo_point。
- TO_GEOSHAPE — 把值转换为 geo_shape。
- TO_INTEGER — 把值转换为 integer。
- TO_IP — 把字符串转换为 IP 值。
- TO_LONG — 把值转换为 long。
- TO_RADIANS — 把度转换为弧度。
- TO_STRING — 把值转换为字符串。
- TO_TIMEDURATION（技术预览）— 把值转换为 time_duration。
- TO_UNSIGNED_LONG（技术预览）— 把值转换为 unsigned long。
- TO_VERSION — 把字符串转换为 version 值。

> 提示：ES|QL 支持从字符串字面量到某些数据类型的隐式转换，参见「隐式类型转换」。

**语法**（所有 TO_* 函数统一）

```text
TO_X(field)
```

**参数**

- `field` — 输入值。输入可以是单值或多值列，或表达式。

**描述与示例**

各函数把输入值转换为目标类型。转换失败（如日期字符串不符合格式）时结果为 null，并在响应中添加 _Warning_ 头，提供失败来源与原因信息（仅记录前 20 个失败）。

**TO_DATETIME**：把输入值转换为 date 值。字符串只有在符合 `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` 格式时才能成功转换。要转换其他格式的日期，使用 `DATE_PARSE`。注意用此函数从纳秒精度转换为毫秒精度时，纳秒日期是被截断而非四舍五入。如果输入参数是数值类型，其值将被解释为自 Unix epoch 以来的毫秒数。

```esql
ROW string = ["1953-09-02T00:00:00.000Z", "1964-06-02T00:00:00.000Z", "1964-06-02 00:00:00"]
| EVAL datetime = TO_DATETIME(string)
```

注意此例中源多值字段的最后一个值未被转换——因为日期格式不符合时转换结果为 null 并产生 Warning 头：

```text
"Line 1:112: evaluation of [TO_DATETIME(string)] failed, treating result as null. Only first 20 failures recorded."
"java.lang.IllegalArgumentException: failed to parse date field [1964-06-02 00:00:00] with format [yyyy-MM-dd'T'HH:mm:ss.SSS'Z']"
```

```esql
ROW int = [0, 1]
| EVAL dt = TO_DATETIME(int)
```

**TO_STRING**：把输入值转换为字符串。示例：

```esql
ROW a = 123
| EVAL s = TO_STRING(a)
```

**TO_INTEGER**：把输入值转换为 integer（输入为 long/double/keyword 等均可；非整数值会截断或产生 null 告警）。

**TO_IP**：把字符串转换为 IP 值。示例（来自 Getting started）：

```esql
FROM sample_data
| EVAL client_ip = TO_STRING(client_ip)
| ENRICH clientip_policy ON client_ip WITH env
```

**TO_DEGREES / TO_RADIANS**：把弧度转换为度 / 把度转换为弧度。

**TO_BOOLEAN**：把值转换为 boolean。

**TO_LONG / TO_DOUBLE**：把值转换为 long / double。

**TO_UNSIGNED_LONG（技术预览）**：把值转换为 unsigned long。

**TO_VERSION**：把字符串转换为 version 值（用于版本比较）。

**TO_DATE_NANOS**：把值转换为纳秒精度的日期。

**TO_DATEPERIOD（技术预览）**：把值转换为 date_period（时间跨度字面量语法）。

**TO_TIMEDURATION（技术预览）**：把值转换为 time_duration。

**TO_GEOPOINT / TO_GEOSHAPE / TO_CARTESIANPOINT / TO_CARTESIANSHAPE**：把值转换为对应的空间类型（如 WKT 字符串）。

## 多值函数

ES|QL 支持以下多值函数：MV_APPEND、MV_AVG、MV_CONCAT、MV_COUNT、MV_DEDUPE、MV_FIRST、MV_LAST、MV_MAX、MV_MEDIAN、MV_MEDIAN_ABSOLUTE_DEVIATION、MV_MIN、MV_PERCENTILE、MV_PSERIES_WEIGHTED_SUM、MV_SORT、MV_SLICE、MV_SUM、MV_ZIP。

所有 MV_* 函数语法统一为 `MV_X(field, ...)`，`field` 参数为输入值（可以是单值或多值列或表达式）。

> 注意：null 被解释为空集合。要拒绝「未知」或缺失的值，请在调用函数前检查 null，例如：`WHERE field2 IS NOT null AND MV_CONTAINS(field1, field2)`。

### 操作函数（返回多值）

- **`MV_APPEND`** — 把两个多值字段追加在一起。
- **`MV_DEDUPE`** — 从多值字段移除重复值。
- **`MV_SORT`** — 对多值字段中的值排序。
- **`MV_SLICE`** — 使用起始和结束索引返回多值字段的子集。

### 转换函数

- **`MV_ZIP`** — 用分隔符组合两个多值字段的值。

### 归约函数

**选择函数**

- **`MV_FIRST`** — 返回多值字段的第一个值。
- **`MV_LAST`** — 返回多值字段的最后一个值。
- **`MV_MIN`** — 返回多值字段中的最小值。
- **`MV_MAX`** — 返回多值字段中的最大值。

**聚合函数（数值）**

- **`MV_AVG`** — 对多值字段中的值求平均。
- **`MV_SUM`** — 计算多值字段中所有值的和。
- **`MV_MEDIAN`** — 计算多值字段中所有值的中位数。
- **`MV_MEDIAN_ABSOLUTE_DEVIATION`** — 计算多值字段的中位数绝对偏差。
- **`MV_PERCENTILE`** — 计算多值字段中所有值的百分位数。
- **`MV_PSERIES_WEIGHTED_SUM`** — 计算多值字段的 P 系列加权和。

**聚合函数（字符串）**

- **`MV_CONCAT`** — 用分隔符连接多值字符串。

**统计函数**

- **`MV_COUNT`** — 统计多值字段中的值的数量。

## 操作符

ES|QL 操作符用于对一个或多个表达式执行运算或比较。

- **二元操作符**：相等 `==`、不等 `!=`、小于 `<`、小于等于 `<=`、大于 `>`、大于等于 `>=`、加 `+`、减 `-`、乘 `*`、除 `/`、取模 `%`
- **一元操作符**：取负 `-`
- **逻辑操作符**：`AND`、`OR`、`NOT`
- **后缀操作符**：`IS NULL`、`IS NOT NULL`
- **中缀操作符**：Cast `::`、`IN`、`LIKE`、`RLIKE`、匹配操作符 `:`（技术预览）

### 比较操作符（`==`、`!=`、`<`、`<=`、`>`、`>=`）

检查两个字段的相等/不等/大小关系。如果任一字段是[多值字段](./multivalued_fields)，结果为 `null`。

> 注意：当比较的一侧是常量、另一侧是索引中同时具有 mapping-index 与 doc-values 的字段时，此操作会被下推到底层搜索索引。

支持的类型（布尔、date/date_nanos 组合、double/integer/long 组合、ip、keyword/text 组合、unsigned_long、version 等，结果均为 boolean）。

### 算术操作符（`+`、`-`、`*`、`/`、`%`）

- **加 `+`**：两个数相加。支持 date 与 date_period/time_duration 的组合运算。
- **减 `-`**：从一个值减去另一个值。可以从 date 中减去时间跨度或日期区间，但不能从一个 date 减去另一个 date。要获得两个日期的差值，使用 [`DATE_DIFF`](#)。
- **乘 `*`**：两个数相乘。
- **除 `/`**：一个数除以另一个数。注意：两个整数类型相除会得到向 0 取整的整数结果。如需浮点除法，用 Cast（`::`）把其中一个参数转换为 `DOUBLE`。
- **取模 `%`**：一个数除以另一个数并返回余数。

如果任一字段是[多值字段](./multivalued_fields)，结果为 `null`。

### 一元操作符

唯一的一元操作符是取负（`-`）。支持 date_period、double、integer、long、time_duration 类型。

### 逻辑操作符

支持 `AND`、`OR`、`NOT`。

要了解 `NULL` 如何影响布尔逻辑与过滤，参见「使用 ES|QL 处理 NULL 值」。

### IS NULL 与 IS NOT NULL

NULL 比较使用 `IS NULL` 与 `IS NOT NULL` 谓词。

```esql
FROM employees
| WHERE birth_date IS NULL
```

```esql
FROM employees
| WHERE is_rehired IS NOT NULL
| STATS COUNT(emp_no)
```

### Cast（`::`）

`::` 操作符为 `TO_<type>` 转换函数提供了方便的替代语法。

```esql
ROW ver = CONCAT(("0"::INT + 1)::STRING, ".2.3")::VERSION
```

### IN

`IN` 操作符允许测试字段或表达式是否等于字面量、字段或表达式列表中的某个元素。

```esql
ROW a = 1, b = 4, c = 3
| WHERE c-a IN (3, b / 2, a)
```

### LIKE

用 `LIKE` 基于通配符的字符串模式过滤数据。`LIKE` 通常作用于运算符左侧的字段，但也可以作用于常量（字面量）表达式。运算符右侧表示模式。

支持的通配符字符：

- `*` 匹配零个或多个字符。
- `?` 匹配一个字符。

当用于 `text` 字段时，`LIKE` 把字段当作 `keyword` 处理，不使用分析器——模式匹配是大小写敏感的，必须匹配索引的精确字符串。要执行全文搜索，使用 `MATCH` 或 `QSTR` 函数。

匹配字面字符 `*` 与 `?` 需要转义（反斜杠 `\`）。为减少转义开销，建议使用三引号字符串 `"""`。模式也可以是任意常量表达式（如 `CONCAT` 调用）或 REST 查询占位符。

### RLIKE

用 `RLIKE` 基于正则表达式的字符串模式过滤数据。行为与 LIKE 类似：用于 `text` 字段时按 `keyword` 处理、不使用分析器；特殊字符需要转义；建议使用三引号字符串；模式可以是常量表达式或 REST 查询占位符。

### 匹配操作符（`:`，技术预览）

用匹配操作符（`:`）执行全文搜索并过滤匹配给定查询字符串的行。它在指定字段或表达式上执行 match 查询，等效于 [MATCH 函数](#)。如果提供的查询匹配该行则返回 true。

匹配操作符也可以搜索没有索引支持的表达式，如 `EVAL` 或 `STATS` 产生的计算列——此时逐行扫描求值，在大数据集上可能较慢。

对多值列，只要有单个值匹配查询字符串，表达式即为 `TRUE`：

```esql
FROM books
| WHERE author:"Faulkner"
```

也可以用于 `keyword` 列过滤多值：

```esql
FROM employees
| WHERE job_positions:"Internship"
| KEEP emp_no, job_positions
```

在 `semantic_text` 字段上用匹配操作符进行语义搜索的示例（包含元数据字段 `_score` 并按其排序以按相关性取回结果）：

```esql
FROM books METADATA _score
| WHERE semantic_title:"Shakespeare"
| SORT _score DESC
| KEEP _score, semantic_title
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-functions-operators.html)
