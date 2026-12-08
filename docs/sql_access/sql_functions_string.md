# 字符串函数（String Functions）

所有函数都能正确处理 null 和空字符串，除非另有说明。

## `ASCII`

**语法**：`ASCII(stringExp)`　**输入**：字符串表达式，为 `null` 时返回 `null`　**输出**：integer　**描述**：返回输入字符串第一个字符的 ASCII 码。输入为空字符串时返回 0。

```sql
SELECT ASCII('Elasticsearch') AS ascii;
```

## `BIT_LENGTH`

**语法**：`BIT_LENGTH(stringExp)`　**输入**：字符串表达式　**输出**：integer　**描述**：返回字符串中 Unicode 字符编码所需的位数，即 `OCTET_LENGTH(stringExp) * 8`。

```sql
SELECT BIT_LENGTH('Elasticsearch') AS bit_length;
```

## `CHAR`

**语法**：`CHAR(code)`　**输入**：ASCII 码整数表达式　**输出**：字符串　**描述**：返回 ASCII 码对应的字符。若码值超出有效范围则返回空字符串。

```sql
SELECT CHAR(65) AS char;
```

## `CHAR_LENGTH` / `CHARACTER_LENGTH`

**语法**：`CHAR_LENGTH(stringExp)`, `CHARACTER_LENGTH(stringExp)`　**输入**：字符串表达式　**输出**：integer　**描述**：返回字符串中的字符数。

```sql
SELECT CHARACTER_LENGTH('Elasticsearch') AS character_length;
```

## `CONCAT`

**语法**：`CONCAT(stringExp1, stringExp2, ..., stringExpN)`　**输入**：字符串表达式列表，支持可变参数（至少两个）　**输出**：字符串　**描述**：返回所有参数拼接后的字符串。

```sql
SELECT CONCAT('Elastic', 'search') AS concat;
```

## `INSERT`

**语法**：`INSERT(stringExp, start, length, replacement)`　**输入**：

- 要修改的字符串；
- 开始位置（从 1 开始）；
- 要替换的字符数；
- 用于替换的字符串。

**输出**：字符串　**描述**：从 `start` 位置开始，删除 `length` 个字符并插入 `replacement`。超出字符串长度的替换会被截断。

```sql
SELECT INSERT('12345', 1, 3, 'abc') AS insert;
```

## `LCASE`

**语法**：`LCASE(stringExp)`　**输入**：字符串表达式　**输出**：字符串　**描述**：把字符串转换为小写，等价于 `LOWER`。

```sql
SELECT LCASE('Elasticsearch') AS lcase;
```

## `LEFT`

**语法**：`LEFT(stringExp, length)`　**输入**：字符串表达式和长度（可为字符串，会自动转换为整数）　**输出**：字符串　**描述**：返回字符串最左边的 `length` 个字符；长度大于字符串长度时返回整个字符串。

```sql
SELECT LEFT('Elasticsearch', 5) AS left;
```

## `LENGTH`

**语法**：`LENGTH(stringExp)`　**输入**：字符串表达式　**输出**：integer　**描述**：返回字符串中的字符数，等价于 `CHAR_LENGTH`。

```sql
SELECT LENGTH('Elasticsearch') AS length;
```

## `LOCATE`

**语法**：

```sql
LOCATE(
    pattern,
    stringExp [,
    start [,
    length]])
```

**输入**：

- 要搜索的子串；
- 被搜索的字符串；
- 可选起始位置（默认 1）；
- 可选，限制从起始位置开始检查的字符数。

**输出**：integer　**描述**：返回模式第一次出现的位置（从 1 开始），未找到时返回 0。与 `POSITION` 类似但参数顺序相反且支持 `start`。

```sql
SELECT LOCATE('search', 'Elasticsearch') AS locate;
SELECT LOCATE('search', 'Elasticsearch', 5) AS locate;
```

## `LTRIM`

**语法**：`LTRIM(stringExp [, characters])`　**输入**：字符串表达式及可选的待删除字符集合　**输出**：字符串　**描述**：删除字符串开头的空白或指定字符。

```sql
SELECT LTRIM('   Elasticsearch') AS ltrim;
SELECT LTRIM('*** Elasticsearch', '*') AS ltrim;
```

## `OCTET_LENGTH`

**语法**：`OCTET_LENGTH(stringExp)`　**输入**：字符串表达式　**输出**：integer　**描述**：返回字符串的字节数，即 `CHAR_LENGTH(stringExp) * 4`。

```sql
SELECT OCTET_LENGTH('Elasticsearch') AS octet_length;
```

## `POSITION`

**语法**：

```sql
POSITION(
    pattern IN stringExp)
```

**输入**：要搜索的子串与被搜索的字符串　**输出**：integer　**描述**：返回子串第一次出现的位置（从 1 开始），未找到时返回 0。

```sql
SELECT POSITION('search' IN 'Elasticsearch') AS position;
```

## `REPEAT`

**语法**：`REPEAT(stringExp, count)`　**输入**：字符串表达式和重复次数　**输出**：字符串　**描述**：把字符串重复指定次数。

```sql
SELECT REPEAT('A', 3) AS repeat;
```

## `REPLACE`

**语法**：`REPLACE(stringExp, pattern, replacement)`　**输入**：字符串表达式、要替换的子串、替换后的字符串　**输出**：字符串　**描述**：把字符串中所有匹配的子串替换为指定字符串。

```sql
SELECT REPLACE('Elasticsearch', 'search', 'X') AS replace;
```

## `RIGHT`

**语法**：`RIGHT(stringExp, length)`　**输入**：字符串表达式和长度　**输出**：字符串　**描述**：返回字符串最右边的 `length` 个字符；长度大于字符串长度时返回整个字符串。

```sql
SELECT RIGHT('Elasticsearch', 5) AS right;
```

## `RTRIM`

**语法**：`RTRIM(stringExp [, characters])`　**输入**：字符串表达式及可选的待删除字符集合　**输出**：字符串　**描述**：删除字符串末尾的空白或指定字符。

```sql
SELECT RTRIM('Elasticsearch   ') AS rtrim;
SELECT RTRIM('Elasticsearch ***', '*') AS rtrim;
```

## `SPACE`

**语法**：`SPACE(count)`　**输入**：整数表达式，指定空格数　**输出**：字符串　**描述**：返回由指定数量空格组成的字符串。

```sql
SELECT CONCAT(SPACE(3), 'Elasticsearch') AS space;
```

## `STARTS_WITH`

**语法**：`STARTS_WITH(stringExp, prefixExp)`　**输入**：字符串表达式和前缀表达式　**输出**：boolean　**描述**：检查字符串是否以指定前缀开头。

```sql
SELECT STARTS_WITH('Elasticsearch', 'Elastic') AS starts_with;
```

## `SUBSTRING`

**语法**：

```sql
SUBSTRING(
    stringExp FROM start [FOR length])

SUBSTRING(
    stringExp,
    start [,
    length])
```

**输入**：字符串表达式、起始位置（从 1 开始）和可选长度　**输出**：字符串　**描述**：从字符串中指定位置提取指定长度的子串。

```sql
SELECT SUBSTRING('Elasticsearch', 2, 5) AS substring;
```

## `TRIM`

**语法**：

```sql
TRIM([[LEADING | TRAILING | BOTH] [characters] FROM stringExp])
```

**输入**：字符串表达式、可选的修剪方向（默认 `BOTH`）和可选的待删除字符集合（默认空白）　**输出**：字符串　**描述**：删除字符串开头、结尾或两端的空白/指定字符。

```sql
SELECT CONCAT(TRIM('  Elasticsearch  '), '!') AS trim;
SELECT TRIM(LEADING '_' FROM '_Elasticsearch_') AS trim;
```

## `UCASE`

**语法**：`UCASE(stringExp)`　**输入**：字符串表达式　**输出**：字符串　**描述**：把字符串转换为大写，等价于 `UPPER`。

```sql
SELECT UCASE('Elasticsearch') AS ucase;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-string.html)
