# ES|QL 语法参考（ES|QL syntax reference）

## 基本语法

一个 ES|QL 查询由一个源命令加上可选的一系列处理命令组成，用管道字符 `|` 分隔。例如：

```text
source-command
| processing-command1
| processing-command2
```

查询的结果是最后一个处理命令产生的表。

所有受支持命令、函数与操作符的概览参见「命令」与「函数和操作符」。

为提高可读性，本文档把每个处理命令放在单独一行。不过 ES|QL 查询也可以写成单行。以下查询与前面的查询等价：

```text
source-command | processing-command1 | processing-command2
```

## 标识符

标识符在以下情况下需要用反引号（`` ` ``）引用：

- 不以字母、`_` 或 `@` 开头
- 其他任何字符不是字母、数字或 `_`

例如：

```esql
FROM index
| KEEP `1.field`
```

当引用的函数别名本身使用了带引号的标识符时，带引号标识符的反引号需要用另一个反引号转义。例如：

```esql
FROM index
| STATS COUNT(`1.field`)
| EVAL my_count = `COUNT(``1.field``)`
```

## 字面量

ES|QL 目前支持数字和字符串字面量。

### 字符串字面量

字符串字面量是用双引号（`"`）定界的 Unicode 字符序列。

```esql
// 按字符串值过滤
FROM index
| WHERE first_name == "Georgi"
```

如果字面量字符串本身包含引号，需要转义（`\"`）。为方便起见，ES|QL 还支持三引号（`"""`）定界符：

```esql
ROW name = """Indiana "Indy" Jones"""
```

特殊字符 CR、LF 和 TAB 可以用惯用转义提供：`\r`、`\n`、`\t`。

### 数字字面量

数字字面量支持十进制和带指数标记（`e` 或 `E`）的科学计数法，可以以数字、小数点 `.` 或负号 `-` 开头：

```text
1969    -- 整数表示
3.14    -- 小数表示
.1234   -- 以小数点开头的小数表示
4E5     -- 科学计数法（带指数标记）
1.2e-3  -- 带小数点的科学计数法
-.1e2   -- 以负号开头的科学计数法
```

整数字面量会被隐式转换为 `integer`、`long` 或 `double` 类型——以第一个能容纳该字面量值的类型为准。

浮点数字面量会被隐式转换为 `double` 类型。

要获得不同类型的常量值，使用数值转换函数之一。

## 注释

ES|QL 使用 C++ 风格的注释：

- 双斜杠 `//` 用于单行注释
- `/*` 和 `*/` 用于块注释

```esql
// 查询 employees 索引
FROM employees
| WHERE height > 2
```

```esql
FROM /* 查询 employees 索引 */ employees
| WHERE height > 2
```

```esql
FROM employees
/* 查询
 * employees
 * 索引 */
| WHERE height > 2
```

## 时间跨度字面量

日期时间区间和时间跨度可以用时间跨度字面量表示。时间跨度字面量是数字与时间单位的组合。支持的时间单位见时间跨度单位。更多时间跨度用法的示例参见「在 ES|QL 中使用时间跨度」。

时间跨度字面量对空白不敏感。以下表达式全部有效：

- `1day`
- `1 day`
- `1 day`

## 函数命名参数

某些函数（如 `match`）使用命名参数提供额外选项。

命名参数允许指定名称-值对，语法如下：

```text
{"option_name": option_value, "another_option_name": another_value}
```

有效值类型为字符串、数字和布尔值。

使用 `match` 的示例：

```console
POST /_query
{
  "query": """
    FROM library
    | WHERE match(author, "Frank Herbert", {"minimum_should_match": 2, "operator": "AND"})
    | LIMIT 5
  """
}
```

也可以在函数命名参数中使用查询参数：

```console
POST /_query
{
  "query": """
    FROM library
    | EVAL year = DATE_EXTRACT("year", release_date)
    | WHERE page_count > ? AND match(author, ?, {"minimum_should_match": ?})
    | LIMIT 5
  """,
  "params": [300, "Frank Herbert", 2]
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-syntax.html)
