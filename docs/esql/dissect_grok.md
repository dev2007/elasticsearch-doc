# 使用 DISSECT 和 GROK 处理数据（Data processing with DISSECT and GROK）

你的数据中可能包含想要结构化的非结构化字符串。这会让数据分析变得更容易。例如，日志消息中可能包含你想提取出来的 IP 地址，以便找出最活跃的 IP 地址。

Elasticsearch 可以在写入（索引）时或查询时对数据进行结构化。写入时可以使用 Dissect 和 Grok ingest 处理器，或 Logstash 的 Dissect 和 Grok 过滤器。查询时则可以使用 ES|QL 的 `DISSECT` 和 `GROK` 命令。

## DISSECT 还是 GROK？还是两者都用？

`DISSECT` 通过基于分隔符的模式来拆分字符串。`GROK` 的工作方式类似，但使用正则表达式。这使得 `GROK` 更强大，但通常也更慢。当数据是可靠重复的时候，`DISSECT` 效果很好。当你确实需要正则表达式的强大能力时（例如文本的结构逐行不同），`GROK` 是更好的选择。

你也可以将 `DISSECT` 和 `GROK` 结合起来用于混合场景。例如，某一行的某个部分是可靠重复的，但整行不是。此时 `DISSECT` 可以解构行中重复的部分，`GROK` 则可以用正则表达式处理剩余的字段值。

## 用 DISSECT 处理数据

`DISSECT` 处理命令将字符串与基于分隔符的模式进行匹配，并把指定的键提取为列。

例如，以下模式：

```
%{clientip} [%{@timestamp}] %{status}
```

匹配如下格式的日志行：

```
1.2.3.4 [2023-01-23T12:15:00.000Z] Connected
```

并会向输入表添加以下列：

| clientip:keyword | @timestamp:keyword | status:keyword |
| --- | --- | --- |
| 1.2.3.4 | 2023-01-23T12:15:00.000Z | Connected |

### DISSECT 模式

dissect 模式由字符串中将被丢弃的部分定义。在上面的例子中，第一个要丢弃的部分是一个空格。Dissect 找到这个空格，然后把直到该空格为止的内容赋值给 `clientip`。接着，dissect 匹配 `[` 和 `]`，并把 `[` 和 `]` 之间的内容赋值给 `@timestamp`。特别留意字符串中要丢弃的部分，将有助于构建成功的 dissect 模式。

可以使用空键（`%{}`）或命名的跳过键来匹配值，但不把该值包含在输出中。

所有匹配到的值都以 `keyword` 字符串数据类型输出。使用类型转换函数可以转换为其他数据类型。

Dissect 还支持可以改变默认行为的键修饰符。例如，你可以指示 dissect 忽略某些字段、追加字段、跳过填充等。

### 术语

- **dissect 模式**：描述文本格式的一组字段和分隔符。也称为一次解剖（dissection）。dissection 通过一组 `%{}` 节来描述：
  - `%{a} - %{b} - %{c}`
- **字段（field）**：从 `%{` 到 `}` 的文本（包含两端）。
- **分隔符（delimiter）**：`}` 与下一个 `%{` 之间的文本。除 `%{`、"非 `}`" 或 `}` 之外的任何字符集合都是分隔符。
- **键（key）**：`%{` 与 `}` 之间的文本，不包含 `?`、`+`、`&` 前缀和序数后缀。

示例：

- `%{?aaa}` — 键为 `aaa`
- `%{+bbb/3}` — 键为 `bbb`
- `%{&ccc}` — 键为 `ccc`

### 示例

下面的示例解析一个包含时间戳、一些文本和 IP 地址的字符串：

```esql
ROW a = "2023-01-23T12:15:00.000Z - some text - 127.0.0.1"
| DISSECT a """%{date} - %{msg} - %{ip}"""
| KEEP date, msg, ip
```

| date:keyword | msg:keyword | ip:keyword |
| --- | --- | --- |
| 2023-01-23T12:15:00.000Z | some text | 127.0.0.1 |

默认情况下，DISSECT 输出 `keyword` 字符串列。要转换为其他类型，请使用类型转换函数：

```esql
ROW a = "2023-01-23T12:15:00.000Z - some text - 127.0.0.1"
| DISSECT a """%{date} - %{msg} - %{ip}"""
| KEEP date, msg, ip
| EVAL date = TO_DATETIME(date)
```

| msg:keyword | ip:keyword | date:date |
| --- | --- | --- |
| some text | 127.0.0.1 | 2023-01-23T12:15:00.000Z |

### DISSECT 键修饰符

键修饰符可以改变解剖的默认行为。键修饰符可以出现在 `%{keyname}` 的左侧或右侧，但始终位于 `%{` 和 `}` 之内。例如 `%{+keyname ->}` 同时具有追加（append）和右填充（right padding）修饰符。

**表 83. Dissect 键修饰符**

| 修饰符 | 名称 | 位置 | 示例 | 描述 | 详情 |
| --- | --- | --- | --- | --- | --- |
| `->` | 跳过右填充 | （最）右侧 | `%{keyname1->}` | 跳过右侧的任何重复字符 | 链接 |
| `+` | 追加 | 左侧 | `%{+keyname} %{+keyname}` | 将两个或多个字段追加到一起 | 链接 |
| `+` 加 `/n` | 按顺序追加 | 左右两侧 | `%{+keyname/2} %{+keyname/1}` | 按指定顺序将两个或多个字段追加到一起 | 链接 |
| `?` | 命名的跳过键 | 左侧 | `%{?ignoreme}` | 在输出中跳过匹配到的值。行为与 `%{}` 相同 | 链接 |

#### 右填充修饰符（->）

执行解剖的算法非常严格，它要求模式中的所有字符都与源字符串匹配。例如，模式 `%{fookey} %{barkey}`（1 个空格）可以匹配字符串 `"foo bar"`（1 个空格），但无法匹配字符串 `"foo  bar"`（2 个空格），因为模式中只有 1 个空格而源字符串中有 2 个空格。

右填充修饰符可以解决这种情况。在模式 `%{fookey->} %{barkey}` 中添加右填充修饰符后，它将可以匹配 `"foo bar"`（1 个空格）、`"foo  bar"`（2 个空格），甚至 `"foo          bar"`（10 个空格）。

使用右填充修饰符可以允许 `%{keyname->}` 之后的字符重复出现。

右填充修饰符可以与任何其他修饰符一起放在任意键上。它应始终是最靠右的修饰符。例如：`%{+keyname/1->}` 和 `%{->}`。

例如：

```esql
ROW message="1998-08-10T17:15:42          WARN"
| DISSECT message """%{ts->} %{level}"""
```

| message:keyword | ts:keyword | level:keyword |
| --- | --- | --- |
| 1998-08-10T17:15:42          WARN | 1998-08-10T17:15:42 | WARN |

右填充修饰符也可以与空键一起使用，帮助跳过不需要的数据。例如，同样的输入字符串，如果用方括号包裹，就需要使用一个带右填充的空键来获得相同的结果。

例如：

```esql
ROW message="[1998-08-10T17:15:42]          [WARN]"
| DISSECT message """[%{ts}]%{->}[%{level}]"""
```

| message:keyword | ts:keyword | level:keyword |
| --- | --- | --- |
| [1998-08-10T17:15:42]          [WARN] | 1998-08-10T17:15:42 | WARN |

#### 追加修饰符（+）

Dissect 支持把两个或多个结果追加到一起输出。值按从左到右的顺序追加。可以指定追加分隔符。在这个例子中，追加分隔符定义为一个空格。

```esql
ROW message="john jacob jingleheimer schmidt"
| DISSECT message """%{+name} %{+name} %{+name} %{+name}""" APPEND_SEPARATOR=" "
```

| message:keyword | name:keyword |
| --- | --- |
| john jacob jingleheimer schmidt | john jacob jingleheimer schmidt |

#### 按顺序追加修饰符（+ 和 /n）

Dissect 支持把两个或多个结果追加到一起输出。值按照定义的顺序（/n）追加。可以指定追加分隔符。在这个例子中，追加分隔符定义为一个逗号。

```esql
ROW message="john jacob jingleheimer schmidt"
| DISSECT message """%{+name/2} %{+name/4} %{+name/3} %{+name/1}""" APPEND_SEPARATOR=","
```

| message:keyword | name:keyword |
| --- | --- |
| john jacob jingleheimer schmidt | schmidt,john,jingleheimer,jacob |

#### 命名的跳过键（?）

Dissect 支持在最终结果中忽略匹配到的值。这可以用空键 `%{}` 来实现，但为了可读性，你可能希望给这个空键起个名字。

可以使用 `{?name}` 语法的命名跳过键来做到这一点。在下面的查询中，`ident` 和 `auth` 不会添加到输出表中：

```esql
ROW message="1.2.3.4 - - 30/Apr/1998:22:00:52 +0000"
| DISSECT message """%{clientip} %{?ident} %{?auth} %{@timestamp}"""
```

| message:keyword | clientip:keyword | @timestamp:keyword |
| --- | --- | --- |
| 1.2.3.4 - - 30/Apr/1998:22:00:52 +0000 | 1.2.3.4 | 30/Apr/1998:22:00:52 +0000 |

### 限制

DISSECT 命令不支持引用键（reference keys）。

## 用 GROK 处理数据

`GROK` 处理命令将字符串与基于正则表达式的模式进行匹配，并把指定的键提取为列。

例如，以下模式：

```
%{IP:ip} \[%{TIMESTAMP_ISO8601:@timestamp}\] %{GREEDYDATA:status}
```

匹配如下格式的日志行：

```
1.2.3.4 [2023-01-23T12:15:00.000Z] Connected
```

把它们组合成 ES|QL 查询：

```esql
ROW a = "1.2.3.4 [2023-01-23T12:15:00.000Z] Connected"
| GROK a """%{IP:ip} \[%{TIMESTAMP_ISO8601:@timestamp}\] %{GREEDYDATA:status}"""
```

GROK 会向输入表添加以下列：

| @timestamp:keyword | ip:keyword | status:keyword |
| --- | --- | --- |
| 2023-01-23T12:15:00.000Z | 1.2.3.4 | Connected |

grok 模式中的特殊正则表达式字符（如 `[` 和 `]`）需要用 `\` 转义。例如，在前面的模式中：

```
%{IP:ip} \[%{TIMESTAMP_ISO8601:@timestamp}\] %{GREEDYDATA:status}
```

在 ES|QL 查询中，如果使用单引号表示字符串，反斜杠字符本身也是特殊字符，需要再用一个 `\` 转义。对于这个例子，对应的 ES|QL 查询变为：

```esql
ROW a = "1.2.3.4 [2023-01-23T12:15:00.000Z] Connected"
| GROK a "%{IP:ip} \\[%{TIMESTAMP_ISO8601:@timestamp}\\] %{GREEDYDATA:status}"
```

因此，一般来说，对 GROK 模式使用三引号 `"""` 更为方便，因为三引号字符串不需要对反斜杠进行转义。

```esql
ROW a = "1.2.3.4 [2023-01-23T12:15:00.000Z] Connected"
| GROK a """%{IP:ip} \[%{TIMESTAMP_ISO8601:@timestamp}\] %{GREEDYDATA:status}"""
```

### GROK 模式

grok 模式的语法是 `%{SYNTAX:SEMANTIC}`。

`SYNTAX` 是匹配你的文本的模式的名称。例如，`3.44` 会被 `NUMBER` 模式匹配，`55.3.244.1` 可能会被识别为 `IP` 模式。语法就是你如何匹配。

`SEMANTIC` 是你为匹配到的文本片段赋予的标识符。例如，`3.44` 可能是某个事件的持续时间，因此你可以简单地把它称为 `duration`。同样，字符串 `55.3.244.1` 可能标识发起请求的 `client`。

默认情况下，匹配到的值以 `keyword` 字符串数据类型输出。要转换某个语义（semantic）的数据类型，可在其后附加目标数据类型。例如 `%{NUMBER:num:int}`，它会把 `num` 语义从字符串转换为整数。目前唯一支持的转换是 `int` 和 `float`。其他类型请使用类型转换函数。

有关可用模式的概览，请参阅 GitHub。你也可以使用 REST API 检索所有模式的列表。

### 正则表达式

Grok 基于正则表达式。任何正则表达式在 grok 中同样有效。Grok 使用 Oniguruma 正则表达式库。完整的受支持正则表达式语法请参阅 Oniguruma GitHub 仓库。

### 自定义模式

如果 grok 没有你需要的模式，你可以使用 Oniguruma 的命名捕获（named capture）语法，它允许你匹配一段文本并将其保存为列：

```
(?<field_name>the pattern here)
```

例如，postfix 日志有一个队列 ID，它是一个 10 或 11 个字符的十六进制值。可以用下面的方式把它捕获到名为 `queue_id` 的列中：

```
(?<queue_id>[0-9A-F]{10,11})
```

### 示例

下面的示例解析一个包含时间戳、IP 地址、电子邮件地址和数字的字符串：

```esql
ROW a = "2023-01-23T12:15:00.000Z 127.0.0.1 some.email@foo.com 42"
| GROK a """%{TIMESTAMP_ISO8601:date} %{IP:ip} %{EMAILADDRESS:email} %{NUMBER:num}"""
| KEEP date, ip, email, num
```

| date:keyword | ip:keyword | email:keyword | num:keyword |
| --- | --- | --- | --- |
| 2023-01-23T12:15:00.000Z | 127.0.0.1 | some.email@foo.com | 42 |

默认情况下，GROK 输出 `keyword` 字符串列。通过在模式中的语义后面附加 `:type`，可以转换为 `int` 和 `float` 类型。例如 `{NUMBER:num:int}`：

```esql
ROW a = "2023-01-23T12:15:00.000Z 127.0.0.1 some.email@foo.com 42"
| GROK a """%{TIMESTAMP_ISO8601:date} %{IP:ip} %{EMAILADDRESS:email} %{NUMBER:num:int}"""
| KEEP date, ip, email, num
```

| date:keyword | ip:keyword | email:keyword | num:integer |
| --- | --- | --- | --- |
| 2023-01-23T12:15:00.000Z | 127.0.0.1 | some.email@foo.com | 42 |

对于其他类型转换，请使用类型转换函数：

```esql
ROW a = "2023-01-23T12:15:00.000Z 127.0.0.1 some.email@foo.com 42"
| GROK a """%{TIMESTAMP_ISO8601:date} %{IP:ip} %{EMAILADDRESS:email} %{NUMBER:num:int}"""
| KEEP date, ip, email, num
| EVAL date = TO_DATETIME(date)
```

| ip:keyword | email:keyword | num:integer | date:date |
| --- | --- | --- | --- |
| 127.0.0.1 | some.email@foo.com | 42 | 2023-01-23T12:15:00.000Z |

如果一个字段名被使用了不止一次，GROK 会创建一个多值列：

```esql
FROM addresses
| KEEP city.name, zip_code
| GROK zip_code """%{WORD:zip_parts} %{WORD:zip_parts}"""
```

| city.name:keyword | zip_code:keyword | zip_parts:keyword |
| --- | --- | --- |
| Amsterdam | 1016 ED | ["1016", "ED"] |
| San Francisco | CA 94108 | ["CA", "94108"] |
| Tokyo | 100-7014 | null |

### GROK 调试器

要编写和调试 grok 模式，你可以使用 Grok Debugger（Grok 调试器）。它提供了一个用示例数据测试模式的 UI。其底层使用的引擎与 GROK 命令相同。

### 限制

GROK 命令不支持配置自定义模式或多个模式。GROK 命令不受 Grok watchdog 设置的约束。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-process-data-with-dissect-and-grok.html)
