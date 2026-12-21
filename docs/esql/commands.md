# ES|QL 命令（ES|QL commands）

本页是所有 ES|QL 命令的参考文档。以下示例使用 [Getting started](./getting_started) 中创建的样例数据。

## 源命令

### FROM

`FROM` 源命令返回一个包含来自数据流、索引或别名数据的表。

**语法**

```text
FROM index_pattern [METADATA fields]
```

**参数**

- `index_pattern` — 索引、数据流或别名的列表。支持通配符与日期数学。
- `fields` — 要检索的元数据字段逗号分隔列表。

**描述**

`FROM` 源命令返回一个包含来自数据流、索引或别名数据的表。结果表中的每一行代表一个文档。每列对应一个字段，可通过该字段名访问。

默认情况下，没有显式 `LIMIT` 的 ES|QL 查询使用 1000 的隐式限制，`FROM` 也适用。不带 LIMIT 的 FROM 命令：

```esql
FROM employees
```

等效于：

```esql
FROM employees
| LIMIT 1000
```

**示例**

```esql
FROM employees
```

可以使用日期数学引用索引、别名和数据流——对时间序列数据很有用，例如访问今天的索引：

```esql
FROM <logs-{now/d}>
```

用逗号分隔的列表或通配符查询多个数据流、索引或别名：

```esql
FROM employees-00001,other-employees-*
```

用 `<remote_cluster_name>:<target>` 格式查询远程集群上的数据流和索引：

```esql
FROM cluster_one:employees-00001,cluster_two:other-employees-*
```

使用可选的 `METADATA` 指令启用元数据字段：

```esql
FROM employees METADATA _id
```

用双引号（`"`）或三个双引号（`"""`）转义包含特殊字符的索引名：

```esql
FROM "this=that", """this[that"""
```

### ROW

`ROW` 源命令生成一行包含你指定的一个或多个列的值。可用于测试。

**语法**

```text
ROW column1 = value1[, ..., columnN = valueN]
```

**参数**

- `columnX` — 列名。重复的列名只有最右边的会创建列。
- `valueX` — 列的值。可以是字面量、表达式或函数。

**示例**

```esql
ROW a = 1, b = "two", c = null
```

用方括号创建多值列：

```esql
ROW a = [2, 1]
```

ROW 支持使用函数：

```esql
ROW a = ROUND(1.23, 0)
```

### SHOW

`SHOW` 源命令返回部署及其能力的相关信息。

**语法**

```text
SHOW item
```

**参数**

- `item` — 只能是 `INFO`。

**示例**

用 `SHOW INFO` 返回部署的版本、构建日期与哈希：

```esql
SHOW INFO
```

## 处理命令

### DISSECT

`DISSECT` 支持从字符串提取结构化数据。

**语法**

```text
DISSECT input "pattern" [APPEND_SEPARATOR="<separator>"]
```

**参数**

- `input` — 包含要结构化字符串的列。如果列有多个值，DISSECT 会处理每个值。
- `pattern` — dissect 模式。如果字段名与现有列冲突，现有列会被丢弃。如果字段名被使用多次，只有最右边的重复项会创建列。
- `<separator>` — 使用 append 修饰符时追加值之间的分隔符字符串。

**描述**

`DISSECT` 让你从字符串提取结构化数据。DISSECT 按基于定界符的模式匹配字符串，并把指定的键提取为列。

dissect 模式的语法参见「使用 DISSECT 处理数据」。

**示例**

解析包含时间戳、文本和 IP 地址的字符串：

```esql
ROW a = "2023-01-23T12:15:00.000Z - some text - 127.0.0.1"
| DISSECT a """%{date} - %{msg} - %{ip}"""
| KEEP date, msg, ip
```

默认输出 keyword 字符串列。要转换为其他类型，使用类型转换函数：

```esql
ROW a = "2023-01-23T12:15:00.000Z - some text - 127.0.0.1"
| DISSECT a """%{date} - %{msg} - %{ip}"""
| KEEP date, msg, ip
| EVAL date = TO_DATETIME(date)
```

### DROP

`DROP` 处理命令移除一列或多列。

**语法**

```text
DROP columns
```

**参数**

- `columns` — 要移除的列逗号分隔列表。支持通配符。

**示例**

```esql
FROM employees
| DROP height
```

可以用通配符删除名称匹配模式的所有列：

```esql
FROM employees
| DROP height*
```

### ENRICH

`ENRICH` 让你用充实策略把现有索引的数据添加为新列。

**语法**

```text
ENRICH policy [ON match_field] [WITH [new_name1 = ]field1, [new_name2 = ]field2, ...]
```

**参数**

- `policy` — 充实策略名称。需要先创建并执行充实策略。
- `match_field` — 匹配字段。ENRICH 用其值在充实索引中查找记录。未指定时在充实策略中定义的 match_field 同名列上执行匹配。
- `fieldX` — 充实索引中作为新列添加到结果的充实字段。如果同名列已存在，会被新列替换。未指定时添加策略中定义的每个充实字段。与充实字段同名的列会被丢弃，除非该充实字段被重命名。
- `new_nameX` — 用于更改每个充实字段所添加列的名称。默认为充实字段名。如果与新名称同名的列存在，将被丢弃。同一名称出现多次时只有最右边的重复项创建新列。

**描述**

`ENRICH` 让你用充实策略把现有索引的数据添加为新列。设置策略的信息参见「数据充实」。

使用 ENRICH 前需要先创建并执行充实策略。

**示例**

以下示例用 `languages_policy` 充实策略为策略中定义的每个充实字段添加新列。匹配使用策略中定义的 match_field，要求输入表有同名列（此例为 `language_code`）：

```esql
ROW language_code = "1"
| ENRICH languages_policy
```

要用与策略中 match_field 不同名称的列作为匹配字段，使用 `ON <column-name>`：

```esql
ROW a = "1"
| ENRICH languages_policy ON a
```

默认添加策略中定义的每个充实字段。要显式选择添加的充实字段，使用 `WITH <field1>, <field2>, ...`：

```esql
ROW a = "1"
| ENRICH languages_policy ON a WITH language_name
```

用 `WITH new_name=<field1>` 重命名添加的列：

```esql
ROW a = "1"
| ENRICH languages_policy ON a WITH name = language_name
```

发生名称冲突时，新创建的列会覆盖现有列。

### EVAL

`EVAL` 处理命令支持追加包含计算值的新列。

**语法**

```text
EVAL [column1 =] value1[, ..., [columnN =] valueN]
```

**参数**

- `columnX` — 列名。如果同名列已存在，现有列会被丢弃。列名使用多次时只有最右边的重复项创建列。
- `valueX` — 列的值。可以是字面量、表达式或函数，可以使用其左侧定义的列。

**描述**

`EVAL` 处理命令支持追加包含计算值的新列。EVAL 支持多种计算值的函数，更多信息参见「函数」。

**示例**

```esql
FROM employees
| SORT emp_no
| KEEP first_name, last_name, height
| EVAL height_feet = height * 3.281, height_cm = height * 100
```

如果指定列已存在，现有列会被丢弃，新列追加到表：

```esql
FROM employees
| SORT emp_no
| KEEP first_name, last_name, height
| EVAL height = height * 3.281
```

输出列名可以省略。省略时新列名等于表达式本身。以下查询添加名为 `height*3.281` 的列：

```esql
FROM employees
| SORT emp_no
| KEEP first_name, last_name, height
| EVAL height * 3.281
```

因为该名称包含特殊字符，在后续命令中使用时需要用反引号（`` ` ``）引用：

```esql
FROM employees
| EVAL height * 3.281
| STATS avg_height_feet = AVG(`height * 3.281`)
```

### GROK

`GROK` 支持从字符串提取结构化数据。

**语法**

```text
GROK input "pattern"
```

**参数**

- `input` — 包含要结构化字符串的列。如果列有多个值，GROK 会处理每个值。
- `pattern` — grok 模式。如果字段名与现有列冲突，现有列会被丢弃。如果字段名使用多次，将创建一个多值列，字段名每次出现对应一个值。

**描述**

`GROK` 让你从字符串提取结构化数据。GROK 基于正则表达式把字符串与模式匹配，并把指定的模式提取为列。

grok 模式的语法参见「使用 GROK 处理数据」。

**示例**

解析包含时间戳、IP 地址、邮箱地址和数字的字符串：

```esql
ROW a = "2023-01-23T12:15:00.000Z 127.0.0.1 some.email@foo.com 42"
| GROK a """%{TIMESTAMP_ISO8601:date} %{IP:ip} %{EMAILADDRESS:email} %{NUMBER:num}"""
| KEEP date, ip, email, num
```

默认输出 keyword 字符串列。通过在模式中的语义后附加 `:type` 可以转换 int 和 float 类型，例如 `{NUMBER:num:int}`：

```esql
ROW a = "2023-01-23T12:15:00.000Z 127.0.0.1 some.email@foo.com 42"
| GROK a """%{TIMESTAMP_ISO8601:date} %{IP:ip} %{EMAILADDRESS:email} %{NUMBER:num:int}"""
| KEEP date, ip, email, num
```

其他类型转换使用类型转换函数：

```esql
ROW a = "2023-01-23T12:15:00.000Z 127.0.0.1 some.email@foo.com 42"
| GROK a """%{TIMESTAMP_ISO8601:date} %{IP:ip} %{EMAILADDRESS:email} %{NUMBER:num:int}"""
| KEEP date, ip, email, num
| EVAL date = TO_DATETIME(date)
```

字段名使用多次时，GROK 会创建多值列：

```esql
FROM addresses
| KEEP city.name, zip_code
| GROK zip_code """%{WORD:zip_parts} %{WORD:zip_parts}"""
```

### KEEP

`KEEP` 处理命令支持指定返回哪些列及返回顺序。

**语法**

```text
KEEP columns
```

**参数**

- `columns` — 要保留的列逗号分隔列表。支持通配符。当现有列匹配多个通配符或列名时的行为见下文。

**描述**

`KEEP` 处理命令支持指定返回哪些列及返回顺序。

当字段名匹配多个表达式时应用优先级规则。字段按出现顺序添加。如果一个字段匹配多个表达式，以下优先级规则适用（从高到低）：

1. 完整字段名（无通配符）
2. 部分通配符表达式（例如 `fieldNam*`）
3. 仅通配符（`*`）

如果一个字段匹配两个同等优先级的表达式，最右边的表达式获胜。

**示例**

按指定顺序返回列：

```esql
FROM employees
| KEEP emp_no, first_name, last_name, height
```

可以用通配符返回名称匹配模式的所有列：

```esql
FROM employees
| KEEP h*
```

单独的星号通配符（`*`）表示所有不匹配其他参数的列。

以下查询先返回所有以 h 开头的列，然后是其他所有列：

```esql
FROM employees
| KEEP h*, *
```

以下示例展示字段名匹配多个表达式时优先级规则的行为。

完整字段名优先于通配符表达式：

```esql
FROM employees
| KEEP first_name, last_name, first_name*
```

通配符表达式优先级相同，但最后一个获胜（尽管更不具体）：

```esql
FROM employees
| KEEP first_name*, last_name, first_na*
```

简单通配符 `*` 优先级最低。输出顺序由其他参数决定：

```esql
FROM employees
| KEEP *, first_name
```

### LIMIT

`LIMIT` 处理命令限制返回的行数。

**语法**

```text
LIMIT max_number_of_rows
```

**参数**

- `max_number_of_rows` — 返回的最大行数。

**描述**

例如：

```esql
FROM index | WHERE field = "value"
```

等效于：

```esql
FROM index | WHERE field = "value" | LIMIT 1000
```

无论 LIMIT 命令的值如何，查询返回的行数不超过 10,000 行。这是一个可配置的上限。

要突破此限制：

- 通过修改查询只返回相关数据来缩小结果集。用 `WHERE` 选择更小的数据子集。
- 把查询后的处理转移到查询本身。可以用 ES|QL `STATS` 命令在查询中聚合数据。

上限只适用于查询输出的行数，不适用于它处理的文档数：查询在完整数据集上运行。

考虑以下两个查询：

```esql
FROM index | WHERE field0 == "value" | LIMIT 20000
```

和

```esql
FROM index | STATS AVG(field1) BY field2 | LIMIT 20000
```

两种情况下，第一个查询按 field0 的过滤或第二个查询按 field2 的分组都应用于索引中的全部文档，无论其数量或索引大小。但两个查询最多返回 10,000 行，即使有更多行可返回。

默认与最大限制可以用以下动态集群设置更改：

- `esql.query.result_truncation_default_size`
- `esql.query.result_truncation_max_size`

但这样做有权衡：更大的结果集带来更高的内存压力和更长的处理时间；集群内和跨集群的节点间流量也可能增加。

这些限制与「分页搜索结果」实施的限制类似：

| 功能 | Search | ES|QL |
|---|---|---|
| 默认返回结果数 | 10 | 1,000 |
| 默认上限 | 10,000 | 10,000 |
| 指定结果数 | size | LIMIT |
| 更改默认结果数 | n/a | esql.query.result_truncation_default_size |
| 更改默认上限 | index-max-result-window | esql.query.result_truncation_max_size |

**示例**

```esql
FROM employees
| SORT emp_no ASC
| LIMIT 5
```

### LOOKUP JOIN

> 此功能处于技术预览阶段，未来版本中可能会更改或移除。

`LOOKUP JOIN` 支持把另一个索引（即查找索引）的数据添加到 ES|QL 查询结果中，简化数据丰富和分析工作流。

LOOKUP JOIN 命令的概述（包括用例、前提条件与当前限制）参见高级落地页「LOOKUP JOIN」。

**语法**

```text
FROM <source_index>
| LOOKUP JOIN <lookup_index> ON <field_name>
```

**参数**

- `lookup_index` — 查找索引的名称。必须是具体索引名——不支持通配符、别名与远程集群引用。用于查找的索引必须配置了 lookup index mode 设置。
- `field_name` — 连接所依据的字段。该字段必须同时存在于当前查询结果和查找索引中。如果字段包含多值条目，这些条目不会匹配任何内容（这些行的新增字段将为 null）。

**描述**

`LOOKUP JOIN` 命令通过在查找索引中查找与结果行具有相同连接字段值的文档，为 ES|QL 查询结果表添加新列。

结果表中每个基于连接字段匹配到查找索引文档的行，匹配文档的所有字段都作为新列添加到该行。

如果查找索引中的多个文档匹配结果中的一行，输出将包含每个匹配组合对应的一行。

使用 LOOKUP JOIN 的重要信息参见使用说明。

**示例**

IP 威胁关联——查看是否有源 IP 匹配已知恶意地址：

```esql
FROM firewall_logs
| LOOKUP JOIN threat_list ON source.IP
```

只筛选有匹配 threat_list 条目的行，用查找索引中的字段配合 `WHERE ... IS NOT NULL`：

```esql
FROM firewall_logs
| LOOKUP JOIN threat_list ON source.IP
| WHERE threat_level IS NOT NULL
```

主机元数据关联——为每台主机拉取环境或归属详情与指标数据关联：

```esql
FROM system_metrics
| LOOKUP JOIN host_inventory ON host.name
| LOOKUP JOIN employees ON host.name
```

服务归属映射——显示日志的负责团队或升级信息，加快分诊和事件响应：

```esql
FROM app_logs
| LOOKUP JOIN service_owners ON service_id
```

要连接的行较少时 LOOKUP JOIN 通常更快。ES|QL 会尽可能在 LOOKUP JOIN 之前执行 WHERE 子句。以下两个示例结果相同（WHERE 在 LOOKUP JOIN 之前或之后均可），优化器会在执行时把过滤器移到查找之前：

```esql
FROM Left
| WHERE Language IS NOT NULL
| LOOKUP JOIN Right ON Key
```

```esql
FROM Left
| LOOKUP JOIN Right ON Key
| WHERE Language IS NOT NULL
```

### MV_EXPAND

> 此功能处于技术预览阶段，未来版本中可能会更改或移除。

`MV_EXPAND` 处理命令把多值列展开为每个值一行，复制其他列。

**语法**

```text
MV_EXPAND column
```

**参数**

- `column` — 要展开的多值列。

MV_EXPAND 产生的输出行可以是任意顺序，可能不遵守前面的 SORT 命令。要保证特定顺序，在任何 MV_EXPAND 命令之后放置 SORT。

**示例**

```esql
ROW a=[1,2,3], b="b", j=["a","b"]
| MV_EXPAND a
```

### RENAME

`RENAME` 处理命令重命名一列或多列。

**语法**

```text
RENAME old_name1 AS new_name1[, ..., old_nameN AS new_nameN]
```

**参数**

- `old_nameX` — 要重命名的列名。
- `new_nameX` — 列的新名称。如果与现有列名冲突，现有列被丢弃。如果多列重命名为同一名称，除最右边的列外全部丢弃。

**描述**

`RENAME` 处理命令重命名一列或多列。如果新名称的列已存在，会被新列替换。

**示例**

```esql
FROM employees
| KEEP first_name, last_name, still_hired
| RENAME  still_hired AS employed
```

一个 RENAME 命令可以重命名多列：

```esql
FROM employees
| KEEP first_name, last_name
| RENAME first_name AS fn, last_name AS ln
```

### SORT

`SORT` 处理命令按一列或多列对表排序。

**语法**

```text
SORT column1 [ASC/DESC][NULLS FIRST/NULLS LAST][, ..., columnN [ASC/DESC][NULLS FIRST/NULLS LAST]]
```

**参数**

- `columnX` — 排序所依据的列。

**描述**

`SORT` 处理命令按一列或多列对表排序。

默认排序为升序。用 `ASC` 或 `DESC` 显式指定排序顺序。

排序键相同的两行视为相等。可以提供额外的排序表达式作为并列打破依据。

对多值列排序时，升序使用最小值，降序使用最大值。

默认情况下 null 值被视为大于任何其他值：升序时 null 排最后，降序时 null 排最前。可以用 `NULLS FIRST` 或 `NULLS LAST` 更改。

**示例**

```esql
FROM employees
| KEEP first_name, last_name, height
| SORT height
```

用 ASC 显式升序：

```esql
FROM employees
| KEEP first_name, last_name, height
| SORT height DESC
```

提供额外排序表达式作为并列打破依据：

```esql
FROM employees
| KEEP first_name, last_name, height
| SORT height DESC, first_name ASC
```

用 NULLS FIRST 把 null 值排最前：

```esql
FROM employees
| KEEP first_name, last_name, height
| SORT first_name ASC NULLS FIRST
```

### STATS

`STATS` 处理命令按公共值对行分组，并对分组行计算一个或多个聚合值。

**语法**

```text
STATS [column1 =] expression1 [WHERE boolean_expression1][,
      ...,
      [columnN =] expressionN [WHERE boolean_expressionN]]
      [BY grouping_expression1[, ..., grouping_expressionN]]
```

**参数**

- `columnX` — 聚合值的返回名称。省略时名称等于对应表达式。多列同名时忽略除最右侧外的全部同名列。
- `expressionX` — 计算聚合值的表达式。
- `grouping_expressionX` — 输出分组依据值的表达式。如果其名称与某个计算列重合，该列会被忽略。
- `boolean_expressionX` — 行纳入对应表达式求值必须满足的条件。

计算聚合时会跳过单个 null 值。

**描述**

`STATS` 处理命令按公共值对行分组，并对分组行计算一个或多个聚合值。每个聚合值的计算可以用 WHERE 过滤组内的行。省略 BY 时输出表恰好包含一行，聚合应用于整个数据集。

支持的聚合函数：

- AVG
- COUNT
- COUNT_DISTINCT
- MAX
- MEDIAN
- MEDIAN_ABSOLUTE_DEVIATION
- MIN
- PERCENTILE
- ST_CENTROID_AGG（技术预览）
- ST_EXTENT_AGG（技术预览）
- STD_DEV
- SUM
- TOP
- VALUES
- WEIGHTED_AVG

支持的分组函数：

- BUCKET
- CATEGORIZE（技术预览。需要白金版许可。）

不带任何分组的 STATS 比带分组快得多。

对单个表达式分组目前比对多个表达式分组优化得多。部分测试中，对单个 keyword 列分组比对两个 keyword 列分组快五倍。不要试图用 CONCAT 之类把两列合并再分组来绕过——那不会更快。

**示例**

计算统计值并按另一列的值分组：

```esql
FROM employees
| STATS count = COUNT(emp_no) BY languages
| SORT languages
```

省略 BY 返回一行，聚合应用于整个数据集：

```esql
FROM employees
| STATS avg_lang = AVG(languages)
```

可以计算多个值：

```esql
FROM employees
| STATS avg_lang = AVG(languages), max_lang = MAX(languages)
```

用 WHERE 子句过滤进入聚合的行：

```esql
FROM employees
| STATS avg50s = AVG(salary)::LONG WHERE birth_date < "1960-01-01",
        avg60s = AVG(salary)::LONG WHERE birth_date >= "1960-01-01"
        BY gender
| SORT gender
```

聚合可以混合带过滤与不带过滤，分组也是可选的：

```esql
FROM employees
| EVAL Ks = salary / 1000 // thousands
| STATS under_40K = COUNT(*) WHERE Ks < 40,
        inbetween = COUNT(*) WHERE 40 <= Ks AND Ks < 60,
        over_60K  = COUNT(*) WHERE 60 <= Ks,
        total     = COUNT(*)
```

如果分组键是多值的，输入行会出现在所有组中：

```esql
ROW i=1, a=["a", "b"] | STATS MIN(i) BY a | SORT a ASC
```

也可以按多个值分组：

```esql
FROM employees
| EVAL hired = DATE_FORMAT("yyyy", hire_date)
| STATS avg_salary = AVG(salary) BY hired, languages.long
| EVAL avg_salary = ROUND(avg_salary)
| SORT hired, languages.long
```

如果所有分组键都是多值的，输入行会出现在所有组中：

```esql
ROW i=1, a=["a", "b"], b=[2, 3] | STATS MIN(i) BY a, b | SORT a ASC, b ASC
```

聚合函数和分组表达式都接受其他函数。这对在多值列上使用 STATS 很有用。例如计算平均薪资变化，可以先用 MV_AVG 对每个员工的多个值求平均，再把结果用于 AVG 函数：

```esql
FROM employees
| STATS avg_salary_change = ROUND(AVG(MV_AVG(salary_change)), 10)
```

按表达式分组的示例：按员工姓氏首字母分组：

```esql
FROM employees
| STATS my_count = COUNT() BY LEFT(last_name, 1)
| SORT `LEFT(last_name, 1)`
```

输出列名可以省略。省略时新列名等于表达式。以下查询返回名为 `AVG(salary)` 的列：

```esql
FROM employees
| STATS AVG(salary)
```

因为该名称包含特殊字符，在后续命令中使用时需要用反引号（`` ` ``）引用：

```esql
FROM employees
| STATS AVG(salary)
| EVAL avg_salary_rounded = ROUND(`AVG(salary)`)
```

### WHERE

`WHERE` 处理命令生成的表包含输入表中满足条件的所有行。

**语法**

```text
WHERE expression
```

**参数**

- `expression` — 布尔表达式。

**示例**

```esql
FROM employees
| KEEP first_name, last_name, still_hired
| WHERE still_hired == true
```

如果 still_hired 是布尔字段，可简化为：

```esql
FROM employees
| KEEP first_name, last_name, still_hired
| WHERE still_hired
```

用日期数学从特定时间范围检索数据。例如检索最近一小时的日志：

```esql
FROM sample_data
| WHERE @timestamp > NOW() - 1 hour
```

WHERE 支持各种函数，例如 LENGTH 函数：

```esql
FROM employees
| KEEP first_name, last_name, height
| WHERE LENGTH(first_name) < 4
```

所有函数的完整列表参见「函数概览」。

NULL 比较使用 `IS NULL` 与 `IS NOT NULL` 谓词：

```esql
FROM employees
| WHERE birth_date IS NULL
| KEEP first_name, last_name
| SORT first_name
| LIMIT 3
```

```esql
FROM employees
| WHERE is_rehired IS NOT NULL
| STATS COUNT(emp_no)
```

用 `LIKE` 基于通配符的字符串模式过滤数据。LIKE 通常作用于运算符左侧的字段，但也可以作用于常量（字面量）表达式。运算符右侧表示模式。

支持的通配符字符：

- `*` 匹配零个或多个字符。
- `?` 匹配一个字符。

支持的类型：

| str | pattern | result |
|---|---|---|
| keyword | keyword | boolean |
| text | keyword | boolean |

```esql
FROM employees
| WHERE first_name LIKE """?b*"""
| KEEP first_name, last_name
```

匹配字面字符 `*` 和 `.` 需要转义。转义字符是反斜杠 `\`。由于反斜杠在字符串字面量中也是特殊字符，需要进一步转义。

```esql
ROW message = "foo * bar"
| WHERE message LIKE "foo \\* bar"
```

为减少转义开销，建议使用三引号字符串 `"""`：

```esql
ROW message = "foo * bar"
| WHERE message LIKE """foo \* bar"""
```

用 `RLIKE` 基于正则表达式的字符串模式过滤数据。RLIKE 通常作用于运算符左侧的字段，但也可以作用于常量（字面量）表达式。运算符右侧表示模式。

支持的类型同 LIKE。

```esql
FROM employees
| WHERE first_name RLIKE """.leja.*"""
| KEEP first_name, last_name
```

匹配特殊字符（如 `.`、`*`、`(... )`）需要转义。转义字符是反斜杠 `\`。由于反斜杠在字符串字面量中也是特殊字符，需要进一步转义。

```esql
ROW message = "foo ( bar"
| WHERE message RLIKE "foo \\( bar"
```

为减少转义开销，建议使用三引号字符串 `"""`：

```esql
ROW message = "foo ( bar"
| WHERE message RLIKE """foo \( bar"""
```

`IN` 运算符允许测试字段或表达式是否等于字面量、字段或表达式列表中的某个元素：

```esql
ROW a = 1, b = 4, c = 3
| WHERE c-a IN (3, b / 2, a)
```

所有运算符的完整列表参见「运算符」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-commands.html)
