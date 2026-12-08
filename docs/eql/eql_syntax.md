# EQL 语法参考（EQL syntax reference）

## 基础语法

EQL 查询需要一个 **event category** 和一个匹配的 **condition**，二者通过 `where` 关键字连接。

```eql
event_category where condition
```

event category 是 event category field 的一个索引值。默认情况下，EQL search API 使用 ECS 的 `event.category` 字段。可以通过 API 的 `event_category_field` 参数指定其他 event category field。

例如，以下 EQL 查询匹配 event category 为 `process` 且 `process.name` 为 `svchost.exe` 的事件：

```eql
process where process.name == "svchost.exe"
```

### 匹配任意 event category

要匹配任意 event category，使用 `any` 关键字。也可以使用 `any` 搜索没有 event category field 的文档。

例如，以下 EQL 查询匹配任何 `network.protocol` 字段值为 `http` 的文档：

```eql
any where network.protocol == "http"
```

### 转义 event category

使用双引号 `"` 或三个双引号 `"""` 转义以下 event categories：

- 包含特殊字符，例如 hyphen `-` 或 dot `.`
- 包含空格
- 以数字开头

```eql
".my.event.category"
"my-event-category"
"my event category"
"6eventcategory"
```

```eql
""".my.event.category"""
"""my-event-category"""
"""my event category"""
"""6eventcategory"""
```

### 转义字段名

使用反引号 `` ` `` 转义以下字段名：

- 包含 hyphen `-`
- 包含空格
- 以数字开头

```eql
`my-field`
`my field`
`6myfield`
```

如果字段名中包含反引号，使用双反引号 `` `` `` 转义：

```eql
my`field -> `my``field`
```

## 条件（Conditions）

condition 由事件必须匹配的一个或多个条件组成。可以使用运算符指定和组合 condition。大多数 EQL 运算符默认区分大小写。

### 比较运算符

```eql
<   <=   ==   :   !=   >=   >
```

| 运算符 | 说明 |
|:--|:--|
| `<` | 小于。左侧值小于右侧值返回 true。 |
| `<=` | 小于或等于。 |
| `==` | 等于，区分大小写。左右值相等返回 true，不支持通配符。 |
| `:` | 等于，不区分大小写。只能比较字符串，支持通配符和 list lookup。 |
| `!=` | 不等于，区分大小写。不支持通配符。 |
| `>=` | 大于或等于。比较字符串时使用区分大小写的字典序。 |
| `>` | 大于。比较字符串时使用区分大小写的字典序。 |

`=` 不支持作为相等运算符。使用 `==` 或 `:`。

### 模式比较关键字

```eql
my_field like  "VALUE*"         // case-sensitive wildcard matching
my_field like~ "value*"         // case-insensitive wildcard matching

my_field regex  "VALUE[^Z].?"   // case-sensitive regex matching
my_field regex~ "value[^z].?"   // case-insensitive regex matching
```

| 关键字 | 说明 |
|:--|:--|
| `like` | 区分大小写的 wildcard matching。只能比较字符串，支持 list lookup。不区分大小写使用 `like~`。 |
| `regex` | 区分大小写的 regular expression matching。只能比较字符串，支持 list lookup。不区分大小写使用 `regex~`。 |

### 比较的限制

不能链式比较，应使用逻辑运算符连接多个比较。

不支持：

```eql
foo < bar <= baz
```

支持改写为：

```eql
foo < bar and bar <= baz
```

也不能将字段与另一个字段比较，即使字段经过函数修改也不允许。支持将字段与静态值比较：

```eql
process where process.parent.name == "foo"
```

不支持字段与字段比较，以下查询会返回错误：

```eql
process where process.parent.name == "foo" and process.parent.name == process.name
```

可改写为两个字段分别与静态值比较：

```eql
process where process.parent.name == "foo" and process.name == "foo"
```

### 逻辑运算符

```eql
and  or  not
```

| 运算符 | 说明 |
|:--|:--|
| `and` | 左右条件都为 true 时返回 true。 |
| `or` | 左右条件任一为 true 时返回 true。 |
| `not` | 右侧条件为 false 时返回 true。 |

### 查找（Lookup）运算符

```eql
my_field in ("Value-1", "VALUE2", "VAL3")                 // case-sensitive
my_field in~ ("value-1", "value2", "val3")                // case-insensitive

my_field not in ("Value-1", "VALUE2", "VAL3")             // case-sensitive
my_field not in~ ("value-1", "value2", "val3")            // case-insensitive

my_field : ("value-1", "value2", "val3")                  // case-insensitive

my_field like  ("Value-*", "VALUE2", "VAL?")              // case-sensitive
my_field like~ ("value-*", "value2", "val?")              // case-insensitive

my_field regex  ("[vV]alue-[0-9]", "VALUE[^2].?", "VAL3") // case-sensitive
my_field regex~  ("value-[0-9]", "value[^2].?", "val3")   // case-insensitive
```

| 运算符 / 关键字 | 说明 |
|:--|:--|
| `in` | 区分大小写。值包含在列表中返回 true。不区分大小写用 `in~`。 |
| `not in` | 区分大小写。值不包含在列表中返回 true。不区分大小写用 `not in~`。 |
| `:` | 不区分大小写。字符串包含在列表中返回 true，只能比较字符串。 |
| `like` | 区分大小写。字符串匹配列表中的 wildcard pattern 返回 true，只能比较字符串。不区分大小写用 `like~`。 |
| `regex` | 区分大小写。字符串匹配列表中的 regex pattern 返回 true，只能比较字符串。不区分大小写用 `regex~`。 |

### 数学运算符

```eql
+  -  *  /  %
```

| 运算符 | 说明 |
|:--|:--|
| `+` | 加法 |
| `-` | 减法 |
| `*` | 乘法 |
| `/` | 除法。若被除数和除数都是整数，返回的浮点数会向下取整。可将任一操作数转为 float 避免取整。 |
| `%` | 取模，返回除法后的余数。 |

示例：`process.args_count` 是 long integer 字段。用户可能期望以下查询只匹配 `process.args_count` 为 4 的事件：

```eql
process where ( 4 / process.args_count ) == 1
```

但该查询也会匹配 `process.args_count` 为 3 的事件，因为 `4 / 3` 得到 `1.333...`，向下取整为 1。若只匹配 `4`，转为 float：

```eql
process where ( 4.0 / process.args_count ) == 1
```

### 匹配任意 condition

仅按 event category 匹配事件，使用 `where true`。

匹配任意 `file` 事件：

```eql
file where true
```

匹配任意事件：

```eql
any where true
```

## 可选字段（Optional fields）

默认情况下，EQL 查询只能包含待搜索数据集中存在的字段。字段存在意味着它具有 explicit、dynamic 或 runtime mapping。如果查询包含不存在的字段，会返回错误。

如果不确定字段是否存在，使用 `?` 操作符将字段标记为 optional。如果 optional 字段不存在，查询会将其替换为 `null`，而不是返回错误。

示例：`user.id` 是 optional 字段。

```eql
network where ?user.id != null
```

如果数据集中存在 `user.id`，查询匹配任何包含 `user.id` 值的 network 事件；如果不存在，EQL 将其解释为：

```eql
network where null != null
```

此时不匹配任何事件。

### 检查字段是否存在

匹配包含任意字段值的事件：

```eql
?my_field != null
```

匹配不包含字段值的事件：

```eql
?my_field == null
```

## 字符串（Strings）

字符串使用双引号，不支持单引号字符串。

```eql
"hello world"
```

### 转义字符串中的特殊字符

字符串中的特殊字符必须使用前导反斜杠 `\` 转义。

```eql
"example \r of \" escaped \n characters"
```

| 转义序列 | 字面字符 |
|:--|:--|
| `\n` | 换行 newline / linefeed |
| `\r` | 回车 carriage return |
| `\t` | Tab |
| `\\` | 反斜杠 `\` |
| `\"` | 双引号 `"` |

可以使用十六进制 `\u{XXXXXXXX}` 转义 Unicode 字符。十六进制值长度为 2–8 个字符，大小写不敏感，短于 8 个字符时左侧补零。例如 right-to-left mark，RLM：

```eql
\u{200f}
\u{200F}
\u{0000200f}
```

单引号 `'` 保留供未来使用。不能使用 `\'` 表示字面字符串，应使用转义双引号 `\"`。

### 原始字符串（Raw strings）

Raw strings 将特殊字符（例如反斜杠）视为字面字符，使用三个双引号 `"""`。

```eql
"""Raw string with a literal double quote " and blackslash \ included"""
```

raw string 不能包含三个连续双引号 `"""`。如需包含，使用普通字符串并用 `\"` 转义：

```eql
"String containing \"\"\" three double quotes"
```

## 通配符（Wildcards）

对于使用 `:` 运算符或 `like` 关键字的字符串比较，可以使用 `*` 和 `?` 通配符。

`*` 匹配零个或多个字符：

```eql
my_field : "doc*"     // Matches "doc", "docs", or "document" but not "DOS"
my_field : "*doc"     // Matches "adoc" or "asciidoc"
my_field : "d*c"      // Matches "doc" or "disc"

my_field like "DOC*"  // Matches "DOC", "DOCS", "DOCs", or "DOCUMENT" but not "DOS"
my_field like "D*C"   // Matches "DOC", "DISC", or "DisC"
```

`?` 匹配恰好一个字符：

```eql
my_field : "doc?"     // Matches "docs" but not "doc", "document", or "DOS"
my_field : "?doc"     // Matches "adoc" but not "asciidoc"
my_field : "d?c"      // Matches "doc" but not "disc"

my_field like "DOC?"  // Matches "DOCS" or "DOCs" but not "DOC", "DOCUMENT", or "DOS"
my_field like "D?c"   // Matches "DOC" but not "DISC"
```

`:` 运算符和 `like` 关键字也支持 list lookup 中的通配符：

```eql
my_field : ("doc*", "f*o", "ba?", "qux")
my_field like ("Doc*", "F*O", "BA?", "QUX")
```

## Sequences

EQL sequences 用于描述和匹配有序事件序列。sequence 中每一项都是 event category 和 event condition，放在方括号 `[ ]` 中。事件按升序时间顺序列出，最近事件在最后。

```eql
sequence
  [ event_category_1 where condition_1 ]
  [ event_category_2 where condition_2 ]
  ...
```

示例：匹配以下有序事件序列：1. event category 为 `file`；2. `file.extension` 为 `exe`；3. 随后是 event category 为 `process` 的事件。

```eql
sequence
  [ file where file.extension == "exe" ]
  [ process where true ]
```

### with maxspan 语句

使用 `with maxspan` 将 sequence 限制在指定时间跨度内。所有匹配 sequence 的事件必须发生在该持续时间内，从第一个事件的时间戳开始计算。`maxspan` 接受 time value 参数。

```eql
sequence with maxspan=30s
  [ event_category_1 where condition_1 ] by field_baz
  [ event_category_2 where condition_2 ] by field_bar
  ...
```

示例：`maxspan=15m` 表示匹配 sequence 中所有事件必须发生在第一个事件时间戳后的 15 分钟内。

```eql
sequence with maxspan=15m
  [ file where file.extension == "exe" ]
  [ process where true ]
```

### 缺失事件（Missing events）

使用 `!` 匹配缺失事件：在时间受限 sequence 中，不匹配给定条件的事件。

```eql
sequence with maxspan=1h
  [ event_category_1 where condition_1 ]
  ![ event_category_2 where condition_2 ]
  [ event_category_3 where condition_3 ]
  ...
```

规则：

- missing event clause 可以位于 sequence 开头、结尾或中间，可与 positive event clauses 任意组合。
- 一个 sequence 可以有多个 missing event clauses，但必须至少有一个 positive clause。
- 当存在 missing event clauses 时，`with maxspan` 是必需的。

示例：查找 logon 事件后 5 秒内没有 logoff 事件的序列：

```eql
sequence by host.name, user.name with maxspan=5s
  [ authentication where event.code : "4624" ]
  ![ authentication where event.code : "4647" ]
```

### by 关键字

在 sequence 查询中使用 `by` 关键字，只匹配共享相同值的事件，即使这些值位于不同字段中。这些共享值称为 join keys。如果 join key 在所有事件中位于同一字段，可使用 `sequence by`。

```eql
sequence by field_foo
  [ event_category_1 where condition_1 ] by field_baz
  [ event_category_2 where condition_2 ] by field_bar
  ...
```

以下 sequence 匹配：事件共享相同 `user.name`，且 `file` 事件的 `file.path` 等于后续 `process` 事件的 `process.executable`。

```eql
sequence
  [ file where file.extension == "exe" ] by user.name, file.path
  [ process where true ] by user.name, process.executable
```

由于 `user.name` 在所有事件中共享，可以用 `sequence by`：

```eql
sequence by user.name
  [ file where file.extension == "exe" ] by file.path
  [ process where true ] by process.executable
```

可组合 `sequence by` 和 `with maxspan`：

```eql
sequence by user.name with maxspan=15m
  [ file where file.extension == "exe" ]
  [ process where true ]
```

### optional by 字段

默认情况下，join key 必须是非空字段值。要允许 null join keys，使用 `?` 将 by field 标记为 optional。

```eql
sequence by process.pid, ?process.entity_id
  [process where process.name == "regsvr32.exe"]
  [network where true]
```

- `process.pid`：共享相同值，排除 null；如果字段不存在，查询返回错误。
- `?process.entity_id`：共享相同值，包括 null；如果事件不含该字段，则视为 null。

### until 关键字

使用 `until` 指定 sequence 的 expiration event。如果 expiration event 发生在 sequence 的匹配事件之间，sequence 过期且不算匹配；如果发生在匹配事件之后，sequence 仍然算匹配。expiration event 不包含在结果中。

```eql
sequence
  [ event_category_1 where condition_1 ]
  [ event_category_2 where condition_2 ]
  ...
until [ event_category_3 where condition_3 ]
```

示例数据集序列按共享 ID 分组：`A, B`、`A, B, C`、`A, C, B`。查询 event A 后跟 event B，event C 作为 expiration event：

```eql
sequence by ID
  A
  B
until C
```

匹配 `A, B` 和 `A, B, C`，不匹配 `A, C, B`。

`until` 对 Windows 事件日志中的进程序列很有用，因为 PID 只在进程运行期间唯一，进程终止后 PID 可被重用。

```eql
sequence by process.pid
  [ process where event.type == "start" and process.name == "cmd.exe" ]
  [ process where file.extension == "exe" ]
until [ process where event.type == "stop" ]
```

### with runs 语句

使用 `with runs` 在 sequence 中连续运行相同事件条件。

```eql
sequence
  [ process where event.type == "creation" ]
  [ library where process.name == "regsvr32.exe" ] with runs=3
  [ registry where true ]
```

等价于：

```eql
sequence
  [ process where event.type == "creation" ]
  [ library where process.name == "regsvr32.exe" ]
  [ library where process.name == "regsvr32.exe" ]
  [ library where process.name == "regsvr32.exe" ]
  [ registry where true ]
```

`runs` 值必须在 1 到 100 之间（含边界）。`with runs` 可与 `by` 一起使用。

## Samples

EQL samples 用于描述和匹配时间顺序无序的事件序列。sample 中所有事件共享一个或多个由 `by` 指定的字段值作为 join keys。每个 sample item 是 event category 和 event condition，放在方括号中。事件按它们匹配的 filter 顺序列出。

```eql
sample by join_key
  [ event_category_1 where condition_1 ]
  [ event_category_2 where condition_2 ]
  ...
```

示例：返回最多 10 个具有唯一 `host` 值的 samples。

```eql
sample by host
  [ file where file.extension == "exe" ]
  [ process where true ]
```

Sample queries：

- 不考虑事件的时间顺序。
- 不支持 `with maxspan`、`with runs`、`until`。

## 函数（Functions）

可以使用 EQL functions 转换数据类型、执行数学运算、操作字符串等。支持的函数列表见「EQL 函数参考」。

### 不区分大小写的函数

大多数 EQL functions 默认区分大小写。要使函数不区分大小写，在函数名后使用 `~`。

```eql
stringContains(process.name,".exe")  // Matches ".exe" but not ".EXE" or ".Exe"
stringContains~(process.name,".exe") // Matches ".exe", ".EXE", or ".Exe"
```

### 函数如何影响搜索性能

在 EQL 查询中使用函数可能导致搜索速度变慢。如果经常使用函数转换索引数据，可以在索引时完成转换以加快搜索，但这通常会降低索引速度。

示例：索引包含 `file.path` 字段，用户常使用 `endsWith` 匹配扩展名：

```eql
file where endsWith(file.path,".exe") or endsWith(file.path,".dll")
```

优化方式：向索引添加只包含扩展名的 `file.extension` 字段，使用 ingest pipeline 中的 `grok` processor 在索引前从 `file.path` 提取扩展名。之后用户可改为：

```eql
file where file.extension in ("exe", "dll")
```

建议在生产部署前测试和基准测试索引变更。

## Pipes

EQL pipes 对 EQL 查询返回的事件进行过滤、聚合和后处理。Pipes 使用管道符 `|` 分隔。

```eql
event_category where condition | pipe
```

示例：使用 `tail` pipe 仅返回最近 10 个匹配事件：

```eql
authentication where agent.id == 4624
| tail 10
```

可以将一个 pipe 的输出传递给另一个 pipe，在单个查询中使用多个 pipes。

## 限制

- **EQL 使用 fields 参数**：EQL 使用 search API 的 `fields` 参数检索字段值，适用于 `fields` 的限制也适用于 EQL。例如禁用 `_source` 时无法检索值。
- **比较字段**：不能使用 comparison operators 将字段与另一个字段比较，即使字段通过函数修改也不允许。
- **不支持 text 字段**：EQL 搜索不支持 `text` 字段。要搜索 text 字段，使用 EQL search API 的 Query DSL `filter` 参数。
- **nested 字段**：不能使用 EQL 搜索 nested field 或其 sub-fields。包含 nested field mappings 的 data streams 和 indices 在其他方面仍受支持。

## 与 Endgame EQL 语法的区别

- Elasticsearch EQL 中大多数运算符区分大小写。
- 函数区分大小写，不区分大小写函数使用 `~`，例如 `endsWith~(process_name, ".exe")`。
- 不区分大小写相等比较使用 `:` 运算符，`*` 和 `?` 都被识别为通配符。
- `==` 和 `!=` 不展开通配符。
- wildcard matching：区分大小写用 `like`，不区分大小写用 `like~`，`:` 等价于 `like~`。
- regex matching 使用 `regex` 或 `regex~`。
- `=` 不能替代 `==`，不支持单引号字符串，raw strings 使用三个双引号 `"""`。
- Elasticsearch EQL 不支持：数组函数（`arrayContains`、`arrayCount`、`arraySearch`）、`match` 函数、Joins、lineage 相关关键字（`child of`、`descendant of`、`event of`），以及 pipes `count`、`filter`、`sort`、`unique`、`unique_count`。

## Sequence 查询如何处理匹配

Sequence queries 不会查找所有潜在匹配。对于大型事件数据集，这样太慢且成本太高。相反，sequence query 使用**状态机**处理 pending sequence matches：

- sequence query 中每个 event item 是状态机中的一个 state。
- 每个 state 同一时间只能有一个 pending sequence。
- 如果两个 pending sequences 同时位于同一 state，最新的 sequence 会覆盖较旧的 sequence。
- 如果查询包含 by fields，则针对每个唯一 by field 值使用单独的状态机。

示例数据集包含以下按时间升序排列的 process events：

```text
1: user.name=root,   process.name=attrib
2: user.name=root,   process.name=attrib
3: user.name=elkbee, process.name=bash
4: user.name=root,   process.name=bash
5: user.name=root,   process.name=bash
6: user.name=elkbee, process.name=attrib
7: user.name=root,   process.name=attrib
8: user.name=elkbee, process.name=bash
9: user.name=root,   process.name=cat
10: user.name=elkbee, process.name=cat
11: user.name=root,   process.name=cat
```

查询：

```eql
sequence by user.name
  [process where process.name == "attrib"]
  [process where process.name == "bash"]
  [process where process.name == "cat"]
```

状态对应：State A = `attrib`，State B = `bash`，Complete = `cat`。因为使用 `by user.name`，会为每个唯一值（`root` 和 `elkbee`）创建独立状态机。

状态变化摘要：

- ID 1：为 `root` 创建 sequence `[1]` 到 State A。
- ID 2：为 `root` 创建 sequence `[2]` 到 State A，覆盖 `[1]`。
- ID 3：`elkbee` 无 pending sequence，无操作。
- ID 4：`root` 的 `[2]` 从 State A 移到 State B，变为 `[2, 4]`。
- ID 5：`root` 的 State A 为空，无操作。
- ID 6：为 `elkbee` 创建 sequence `[6]` 到 State A。
- ID 7：为 `root` 创建 sequence `[7]` 到 State A；State B 仍为 `[2, 4]`。
- ID 8：`elkbee` 的 `[6, 8]` 移到 State B。
- ID 9：`root` 的 `[2, 4, 9]` 完成；State B 清空；`[7]` 仍在 State A。
- ID 10：`elkbee` 的 `[6, 8, 10]` 完成；State A 和 State B 清空。
- ID 11：无操作。

最终匹配：`root` = `[2, 4, 9]`，`elkbee` = `[6, 8, 10]`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/eql-syntax.html)
