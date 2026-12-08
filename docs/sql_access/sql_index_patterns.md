# 索引模式（Index Patterns）

Elasticsearch SQL 支持两种模式来匹配多个索引或表。

## Elasticsearch 多目标语法

只要把 Elasticsearch 用于枚举、包含或排除多目标的语法作为表标识符加引号或转义，就支持该语法。

例如：

```sql
SHOW TABLES "*,-l*";
```

```text
 catalog       |     name      | type     |     kind
---------------+---------------+----------+---------------
javaRestTest      |emp            |TABLE     |INDEX
javaRestTest      |employees      |VIEW      |ALIAS
```

注意模式被双引号 `"` 包围。它枚举 `*` 表示所有索引，但通过 `-` 排除所有以 `l` 开头的索引。这种表示法非常方便且强大，因为它允许包含和排除，具体取决于目标命名约定。

同类模式也可用于查询多个索引或表：

```sql
SELECT emp_no FROM "e*p" LIMIT 1;
```

```text
    emp_no
---------------
10001
```

限制是所有解析出的具体表必须具有**完全相同的映射**。

> [preview] 此功能处于技术预览阶段，可能在未来版本中更改或移除。Elastic 会尽力修复问题，但技术预览功能不受正式 GA 功能的支持 SLA 约束。要运行跨集群搜索，请使用 `<remote_cluster>:<target>` 语法指定集群名，其中 `<remote_cluster>` 映射为 SQL catalog（集群），`<target>` 映射为表（索引或数据流）。`<remote_cluster>` 支持通配符（`*`），`<target>` 可以是索引模式。

例如：

```sql
SELECT emp_no FROM "my*cluster:*emp" LIMIT 1;
```

```text
    emp_no
---------------
10001
```

## SQL LIKE 表示法

常见的 `LIKE` 语句（必要时可转义）使用单个 `_` 或多个 `%` 字符来匹配通配符模式。

仍以 `SHOW TABLES` 命令为例：

```sql
SHOW TABLES LIKE 'emp%';
```

```text
 catalog       |     name      | type     |     kind
---------------+---------------+----------+---------------
javaRestTest      |emp            |TABLE     |INDEX
javaRestTest      |employees      |VIEW      |ALIAS
```

该模式匹配所有以 `emp` 开头的表。

此命令也支持转义，例如：

```sql
SHOW TABLES LIKE 'emp!%' ESCAPE '!';
```

```text
 catalog       |     name      |     type      |     kind
---------------+---------------+---------------+---------------
```

注意现在 `emp%` 不匹配任何表，因为 `%`（匹配零个或多个字符）被 `!` 转义，变成了普通字符。由于不存在名为 `emp%` 的表，返回的是空表。

简而言之，两种模式的区别如下：

| 特性 | 多索引 | SQL LIKE |
|---|---:|---:|
| 引号类型 | `"` | `'` |
| 包含 | 是 | 是 |
| 排除 | 是 | 否 |
| 枚举 | 是 | 否 |
| 单字符模式 | 否 | `_` |
| 多字符模式 | `*` | `%` |
| 转义 | 否 | `ESCAPE` |

使用哪一种取决于你，但为了保持一致性，建议在查询中始终使用同一种。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-index-patterns.html)
