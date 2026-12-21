# ES|QL 元数据字段（ES|QL metadata fields）

ES|QL 可以访问元数据字段。

要访问这些字段，对 `FROM` 源命令使用 `METADATA` 指令。例如：

```esql
FROM index METADATA _index, _id
```

## 可用的元数据字段

ES|QL 中可以使用以下元数据字段：

| 元数据字段 | 类型 | 描述 |
|---|---|---|
| `_id` | keyword | 唯一文档 ID。 |
| `_ignored` | keyword | 列出文档索引时被忽略的每个字段的名称。 |
| `_index` | keyword | 索引名称。 |
| `_index_mode` | keyword | 索引模式。例如 `standard`、`lookup` 或 `logsdb`。 |
| `_score` | float | 查询相关性评分（启用时）。使用全文搜索函数时会更新评分。 |
| `_source` | 特殊 `_source` 类型 | 索引时传入的原始 JSON 文档正文（启用 synthetic `_source` 时为重建版本）。 |
| `_version` | long | 文档版本号。 |

## 使用与限制

- 元数据字段仅在数据源为索引时可用
- 函数不支持 `_source` 类型
- 只有 `FROM` 命令支持 `METADATA` 指令
- 启用后，元数据字段像普通索引字段一样工作

## 示例

### 基本元数据用法

启用后，元数据字段对后续处理命令可用，就像其他索引字段一样：

```esql
FROM ul_logs, apps METADATA _index, _version
| WHERE id IN (13, 14) AND _version == 1
| EVAL key = CONCAT(_index, "_", TO_STR(id))
| SORT id, _index
| KEEP id, _index, _version, key
```

### 元数据字段与聚合

与索引字段类似，执行聚合后元数据字段不再对后续命令可用，除非用作分组字段：

```esql
FROM employees METADATA _index, _id
| STATS max = MAX(emp_no) BY _index
```

### 按搜索评分排序结果

```esql
FROM products METADATA _score
| WHERE MATCH(description, "wireless headphones")
| SORT _score DESC
| KEEP name, description, _score
```

关于相关性评分及如何在查询中使用 `_score` 的更多信息，参见「使用 ES|QL 进行搜索」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-metadata-fields.html)
