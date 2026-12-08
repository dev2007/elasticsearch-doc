# LIKE 与 RLIKE 操作符（LIKE and RLIKE Operators）

`LIKE` 和 `RLIKE` 操作符常用于基于字符串模式过滤数据。它们通常作用于操作符左侧的字段，但也可以作用于常量（字面量）表达式，右侧代表模式。两者都可用于 `SELECT` 语句的 `WHERE` 子句，但 `LIKE` 也可用于其他位置，例如定义索引模式或各种 `SHOW` 命令。本节只介绍 `SELECT ... WHERE ...` 的用法。

`LIKE`/`RLIKE` 与全文搜索谓词的一个显著区别是：前者作用于精确字段，而后者也可作用于 analyzed 字段。如果 `LIKE`/`RLIKE` 使用的字段没有精确的、未规范化的子字段（`keyword` 类型），Elasticsearch SQL 将无法运行该查询。如果字段本身是精确的或有精确子字段，则会直接使用，或自动使用精确子字段，即使语句中没有显式指定。

## LIKE

**语法：**

```text
expression        LIKE constant_exp
```

左侧通常是字段或常量表达式，右侧是模式。

**描述**：SQL `LIKE` 操作符用通配符把值与相似值比较。与 `LIKE` 配合使用的通配符有两个：

- 百分号（`%`）
- 下划线（`_`）

百分号代表零个、一个或多个字符，下划线代表单个数字或字符。这些符号可以组合使用。

没有其他字符具有特殊含义或充当通配符。在其他语言中常用作通配符的 `*` 或 `?` 会被当作普通字符。

```sql
SELECT author, name FROM library WHERE name LIKE 'Dune%';
```

| author | name |
|---|---|
| Frank Herbert | Dune |
| Frank Herbert | Dune Messiah |

如果需要匹配通配符字符本身，可以在 `LIKE ...` 操作符后使用 `ESCAPE [escape_character]` 语句：

```sql
SELECT name, author FROM library WHERE name LIKE 'Dune/%' ESCAPE '/';
```

上例中 `/` 被定义为转义字符，需要放在 `%` 或 `_` 前才能按字面匹配这些字符。默认情况下没有定义转义字符。

尽管 `LIKE` 是 Elasticsearch SQL 中有效的搜索或过滤选项，但全文搜索谓词 `MATCH` 和 `QUERY` 更快、功能更强大，是首选方案。

## RLIKE

**语法：**

```text
expression        RLIKE constant_exp
```

**描述**：与 `LIKE` 类似，但模式不限于 `%` 和 `_`，而是正则表达式，可构造更灵活的模式。支持的语法参见正则表达式语法。

```sql
SELECT author, name FROM library WHERE name RLIKE 'Child.* Dune';
```

| author | name |
|---|---|
| Frank Herbert | Children of Dune |

尽管 `RLIKE` 也是有效的搜索或过滤选项，但全文搜索谓词 `MATCH` 和 `QUERY` 更快、更强大，是首选方案。

## 优先使用全文搜索谓词

使用 `LIKE`/`RLIKE` 时，请考虑使用全文搜索谓词，它们更快、功能更强大，并提供按相关性排序的选项（结果可根据匹配程度返回）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-like-rlike-operators.html)
