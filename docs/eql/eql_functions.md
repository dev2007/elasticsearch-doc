# EQL 函数参考（EQL function reference）

Elasticsearch 支持以下 EQL 函数。

:::note 说明
原文中标记 `†` 的参数表示“该参数接受多个参数”。大多数函数默认区分大小写，要使其不区分大小写，可在函数名后加 `~`（如 `endsWith~`）。
:::

## add

返回两个提供的加数之和。

语法：`add(<addend>,<addend>)`

- `<addend>`：（必需，integer、float 或 `null`）要相加的加数，必须提供两个。为 `null` 时返回 `null`。字段参数仅支持 `numeric` 类型。
- 返回类型：integer、float 或 `null`

```text
add(4,5)// returns 9
add(4,0.5)// returns 4.5
add(0.5,0.25)// returns 0.75
add(4,-2)// returns 2
add(-2,-2)// returns -4
// process.args_count = 4
add(process.args_count,5)// returns 9
add(process.args_count,0.5)// returns 4.5
// process.parent.args_count = 2
add(process.args_count, process.parent.args_count)// returns 6
// null handling
add(null,4)// returns null
add(4,null)// returns null
add(null, process.args_count)// returns null
add(process.args_count, null)// returns null
```

## between

从源字符串中提取位于给定 `left` 与 `right` 文本之间的子字符串。默认区分大小写。

语法：`between(<source>,<left>,<right>[,<greedy_matching>])`

- `<source>`：（必需，string 或 `null`）源字符串，空字符串返回 `""`。字段支持 `keyword` 类型族或带 `keyword` 子字段的 `text` 字段。
- `<left>`：（必需，string）子字符串左侧的文本，应包含空白。
- `<right>`：（必需，string）子字符串右侧的文本，应包含空白。
- `<greedy_matching>`：（可选，Boolean）为 `true` 时匹配尽可能长的子字符串（类似 `.*`），为 `false` 时匹配尽可能短的子字符串（类似 `.*?`），默认 `false`。
- 返回类型：string 或 `null`

```text
// file.path = "C:\\Windows\\System32\\cmd.exe"
between(file.path,"System32\\\\",".exe")// returns "cmd"
between(file.path,"system32\\\\",".exe")// returns ""
between(file.path,"workspace\\\\",".exe")// returns ""
// Make matching case-insensitive
between~(file.path,"system32\\\\",".exe")// returns "cmd"
// Greedy matching defaults to false.
between(file.path,"\\\\","\\\\",false)// returns "Windows"
// Sets greedy matching to true
between(file.path,"\\\\","\\\\",true)// returns "Windows\\System32"
// empty source string
between("","System32\\\\",".exe")// returns ""
between("","","")// returns ""
// null handling
between(null,"System32\\\\",".exe")// returns null
```

## cidrMatch

如果 IP 地址包含在一个或多个提供的 CIDR 块中，则返回 `true`。

语法：`cidrMatch(<ip_address>, <cidr_block>[, ...])`

- `<ip_address>`：（必需，string 或 `null`）IP 地址，支持 IPv4 和 IPv6。字段仅支持 `ip` 类型。
- `<cidr_block>`：（必需†，string 或 `null`）要搜索的 CIDR 块，接受多个参数。
- 返回类型：boolean 或 `null`

```text
// source.address = "192.168.152.12"
cidrMatch(source.address,"192.168.0.0/16")// returns true
cidrMatch(source.address,"192.168.0.0/16","10.0.0.0/8")// returns true
cidrMatch(source.address,"10.0.0.0/8")// returns false
cidrMatch(source.address,"10.0.0.0/8","10.128.0.0/9")// returns false
// null handling
cidrMatch(null,"10.0.0.0/8")// returns null
cidrMatch(source.address,null)// returns null
```

## concat

返回由提供的值拼接而成的字符串。

语法：`concat(<value>[,<value>])`

- `<value>`：（必需†）要拼接的值，接受多个参数。任一参数为 `null` 返回 `null`。字段参数不支持 `text` 类型。
- 返回类型：string 或 `null`

```text
concat("process is ","regsvr32.exe")// returns "process is regsvr32.exe"
concat("regsvr32.exe"," ",42)// returns "regsvr32.exe 42"
concat("regsvr32.exe"," ",42.5)// returns "regsvr32.exe 42.5"
concat("regsvr32.exe"," ",true)// returns "regsvr32.exe true"
concat("regsvr32.exe")// returns "regsvr32.exe"
// process.name = "regsvr32.exe"
concat(process.name," ",42)// returns "regsvr32.exe 42"
concat("process is ", process.name)// returns "process is regsvr32.exe"
// process.arg_count = 4
concat(process.name," ", process.arg_count)// returns "regsvr32.exe 4"
// null handling
concat(null,"regsvr32.exe")// returns null
concat(process.name,null)// returns null
concat(null)// returns null
```

## divide

返回被除数除以除数的商。如果被除数和除数都是整数，会将返回的浮点数向下取整到最近整数；为避免取整，可将任一值转为浮点数。

语法：`divide(<dividend>,<divisor>)`

- `<dividend>`：（必需，integer、float 或 `null`）被除数。字段仅支持 `numeric` 类型。
- `<divisor>`：（必需，integer、float 或 `null`）除数，不能为 `0`。字段仅支持 `numeric` 类型。
- 返回类型：integer、float 或 `null`

`process.args_count` 是 `long` 整数字段。用户可能期望以下查询只匹配 `process.args_count = 4`：

```text
process where divide(4, process.args_count)==1
```

但它也会匹配 `3`，因为 `divide(4,3)` 得 `1.333...`，整数运算向下取整为 `1`。若只匹配 `4`，应使用浮点数 `divide(4.0, process.args_count)==1`。

```text
divide(4,2)// returns 2
divide(4,3)// returns 1
divide(4,3.0)// returns 1.333...
divide(4,0.5)// returns 8
divide(0.5,4)// returns 0.125
divide(0.5,0.25)// returns 2.0
divide(4,-2)// returns -2
divide(-4,-2)// returns 2
// process.args_count = 4
divide(process.args_count,2)// returns 2
divide(process.args_count,3.0)// returns 1.333...
divide(12, process.args_count)// returns 3
// process.parent.args_count = 2
divide(process.args_count, process.parent.args_count)// returns 2
// null handling
divide(null,4)// returns null
divide(4,null)// returns null
```

## endsWith

如果源字符串以提供的子字符串结尾，则返回 `true`。默认区分大小写。

语法：`endsWith(<source>,<substring>)`

- `<source>`：（必需，string 或 `null`）源字符串。字段支持 `keyword` 类型族或带 `keyword` 子字段的 `text` 字段。
- `<substring>`：（必需，string 或 `null`）要搜索的子字符串。
- 返回类型：boolean 或 `null`

```text
endsWith("regsvr32.exe",".exe")// returns true
endsWith("regsvr32.exe",".EXE")// returns false
endsWith("regsvr32.exe",".dll")// returns false
endsWith("","")// returns true
// Make matching case-insensitive
endsWith~("regsvr32.exe",".EXE")// returns true
// file.name = "regsvr32.exe"
endsWith(file.name,".exe")// returns true
endsWith(file.name,".dll")// returns false
// file.extension = ".exe"
endsWith("regsvr32.exe", file.extension)// returns true
// null handling
endsWith("regsvr32.exe",null)// returns null
endsWith(null,".exe")// returns null
endsWith(null,null)// returns null
```

## indexOf

返回提供的子字符串在源字符串中的第一个位置。默认区分大小写。如果提供可选起始位置，则返回该位置或之后第一次出现的位置。

语法：`indexOf(<source>,<substring>[,<start_pos>])`

- `<source>`：（必需，string 或 `null`）源字符串。
- `<substring>`：（必需，string 或 `null`）要搜索的子字符串。参数为 `null` 或源串不含该子串时返回 `null`。
- `<start_pos>`：（可选，integer 或 `null`）匹配起始位置，默认 `0`，位置从零开始。负偏移按 `0` 处理。为 `null` 或大于 `<source>` 长度时返回 `null`。字段仅支持 `long`、`integer`、`short`、`byte`。
- 返回类型：integer 或 `null`

```text
// url.domain = "subdomain.example.com"
indexOf(url.domain,"d")// returns 3
indexOf(url.domain,"D")// returns null
indexOf(url.domain,".")// returns 9
indexOf(url.domain,".",9)// returns 9
indexOf(url.domain,".",10)// returns 17
indexOf(url.domain,".",-6)// returns 9
// Make matching case-insensitive
indexOf~(url.domain,"D")// returns 4
// empty strings
indexOf("","")// returns 0
indexOf(url.domain,"",9)// returns 9
indexOf(url.domain,"",10)// returns 10
indexOf(url.domain,"",-6)// returns 0
// missing substrings
indexOf(url.domain,"z")// returns null
// start position is higher than string length
indexOf(url.domain,".",30)// returns null
// null handling
indexOf(null,".",9)// returns null
indexOf(url.domain,null,9)// returns null
indexOf(url.domain,".",null)// returns null
```

## length

返回提供字符串的字符长度，包括空白和标点。

语法：`length(<string>)`

- `<string>`：（必需，string 或 `null`）要计算长度的字符串，空字符串返回 `0`。字段支持 `keyword` 类型族或带 `keyword` 子字段的 `text` 字段。
- 返回类型：integer 或 `null`

```text
length("explorer.exe")// returns 12
length("start explorer.exe")// returns 18
length("")// returns 0
length(null)// returns null
// process.name = "regsvr32.exe"
length(process.name)// returns 12
```

## modulo

返回被除数除以除数后的余数。

语法：`modulo(<dividend>,<divisor>)`

- `<dividend>`：（必需，integer、float 或 `null`）被除数，浮点数返回 `0`。字段仅支持 `numeric` 类型。
- `<divisor>`：（必需，integer、float 或 `null`）除数，不能为 `0`。字段仅支持 `numeric` 类型。
- 返回类型：integer、float 或 `null`

```text
modulo(10,6)// returns 4
modulo(10,5)// returns 0
modulo(10,0.5)// returns 0
modulo(10,-6)// returns 4
modulo(-10,-6)// returns -4
// process.args_count = 10
modulo(process.args_count,6)// returns 4
modulo(106, process.args_count)// returns 6
modulo(process.args_count,0.5)// returns 0
// process.parent.args_count = 6
modulo(process.args_count, process.parent.args_count)// returns 4
// null handling
modulo(null,5)// returns null
modulo(7,null)// returns null
```

## multiply

返回两个提供的因子的乘积。

语法：`multiply(<factor>,<factor>)`

- `<factor>`：（必需，integer、float 或 `null`）要相乘的因子，必须提供两个。字段仅支持 `numeric` 类型。
- 返回类型：integer、float 或 `null`

```text
multiply(2,2)// returns 4
multiply(0.5,2)// returns 1
multiply(0.25,2)// returns 0.5
multiply(-2,2)// returns -4
multiply(-2,-2)// returns 4
// process.args_count = 2
multiply(process.args_count,2)// returns 4
multiply(0.5, process.args_count)// returns 1
// process.parent.args_count = 3
multiply(process.args_count, process.parent.args_count)// returns 6
// null handling
multiply(null,2)// returns null
multiply(2,null)// returns null
```

## number

将字符串转换为对应的 integer 或 float。

语法：`number(<string>[,<base_num>])`

- `<string>`：（必需，string 或 `null`）要转换的字符串，可以是整数（如 `"42"`）、浮点数（如 `"9.5"`）或指定进制的整数（如十六进制 `"0xDECAFBAD"`）。以 `0x` 开头会自动识别为十六进制（默认 `<base_num>` 为 `16`）。支持 `-` 和 `+`，符号与数字间不能有空格，忽略前后空白，不支持空字符串。字段支持 `keyword` 类型族或带 `keyword` 子字段的 `text` 字段。
- `<base_num>`：（可选，integer 或 `null`）转换进制。`<string>` 以 `0x` 开头时默认 `16`，否则默认 `10`。不支持字段参数。
- 返回类型：integer、float 或 `null`

```text
number("1337")// returns 1337
number("42.5")// returns 42.5
number("deadbeef",16)// returns 3735928559
number("0xdeadbeef")// returns 3735928559
number("+1337")// returns 1337
number("-1337")// returns -1337
number("  1337  ")// returns 1337
// process.pid = "1337"
number(process.pid)// returns 1337
// null handling
number(null)// returns null
number("0xdeadbeef",null)// returns 3735928559
number("1337",null)// returns 1337
```

## startsWith

如果源字符串以提供的子字符串开头，则返回 `true`。默认区分大小写。

语法：`startsWith(<source>,<substring>)`

- `<source>`：（必需，string 或 `null`）源字符串。
- `<substring>`：（必需，string 或 `null`）要搜索的子字符串。
- 返回类型：boolean 或 `null`

```text
startsWith("regsvr32.exe","regsvr32")// returns true
startsWith("regsvr32.exe","Regsvr32")// returns false
startsWith("regsvr32.exe","explorer")// returns false
startsWith("","")// returns true
// Make matching case-insensitive
startsWith~("regsvr32.exe","Regsvr32")// returns true
// process.name = "regsvr32.exe"
startsWith(process.name,"regsvr32")// returns true
startsWith(process.name,"explorer")// returns false
// null handling
startsWith("regsvr32.exe",null)// returns null
startsWith(null,"regsvr32")// returns null
startsWith(null,null)// returns null
```

## string

将值转换为字符串。

语法：`string(<value>)`

- `<value>`：（必需）要转换的值，为 `null` 时返回 `null`。字段参数不支持 `text` 类型。
- 返回类型：string 或 `null`

```text
string(42)// returns "42"
string(42.5)// returns "42.5"
string("regsvr32.exe")// returns "regsvr32.exe"
string(true)// returns "true"
string(null)// returns null
```

## stringContains

如果源字符串包含提供的子字符串，则返回 `true`。默认区分大小写。

语法：`stringContains(<source>,<substring>)`

- `<source>`：（必需，string 或 `null`）要搜索的源字符串。
- `<substring>`：（必需，string 或 `null`）要搜索的子字符串。
- 返回类型：boolean 或 `null`

```text
// process.command_line = "start regsvr32.exe"
stringContains(process.command_line,"regsvr32")// returns true
stringContains(process.command_line,"Regsvr32")// returns false
stringContains(process.command_line,"start ")// returns true
stringContains(process.command_line,"explorer")// returns false
// Make matching case-insensitive
stringContains~(process.command_line,"Regsvr32")// returns false
// process.name = "regsvr32.exe"
stringContains(command_line, process.name)// returns true
// empty strings
stringContains("","")// returns false
stringContains(process.command_line,"")// returns false
// null handling
stringContains(null,"regsvr32")// returns null
stringContains(process.command_line,null)// returns null
```

## substring

根据提供的起始和结束位置，从源字符串中提取子字符串。如果未提供结束位置，则提取剩余字符串。

语法：`substring(<source>,<start_pos>[,<end_pos>])`

- `<source>`：（必需，string）源字符串。
- `<start_pos>`：（必需，integer）提取起始位置，从零开始，支持负偏移。若高于 `<end_pos>` 或字符串长度，返回空字符串。
- `<end_pos>`：（可选，integer）不包含该位置的结束位置，从零开始，支持负偏移。未提供时返回剩余字符串。
- 返回类型：string

```text
substring("start regsvr32.exe",6)// returns "regsvr32.exe"
substring("start regsvr32.exe",0,5)// returns "start"
substring("start regsvr32.exe",6,14)// returns "regsvr32"
substring("start regsvr32.exe",-4)// returns ".exe"
substring("start regsvr32.exe",-4,-1)// returns ".ex"
```

## subtract

返回被减数减去减数后的差。

语法：`subtract(<minuend>,<subtrahend>)`

- `<minuend>`：（必需，integer、float 或 `null`）被减数。字段仅支持 `numeric` 类型。
- `<subtrahend>`：（可选，integer、float 或 `null`）减数，为 `null` 时返回 `null`。字段仅支持 `numeric` 类型。
- 返回类型：integer、float 或 `null`

```text
subtract(10,2)// returns 8
subtract(10.5,0.5)// returns 10
subtract(1,0.2)// returns 0.8
subtract(-2,4)// returns -8
subtract(-2,-4)// returns 8
// process.args_count = 10
subtract(process.args_count,6)// returns 4
subtract(15, process.args_count)// returns 5
subtract(process.args_count,0.5)// returns 9.5
// process.parent.args_count = 6
subtract(process.args_count, process.parent.args_count)// returns 4
// null handling
subtract(null,2)// returns null
subtract(2,null)// returns null
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/eql-function-ref.html)
