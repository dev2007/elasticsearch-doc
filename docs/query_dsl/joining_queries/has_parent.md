# Has parent 查询（Has parent query）

`has_parent` 查询返回其关联父文档匹配所提供查询的子文档。

可在同一索引中使用 `join` 字段映射创建父子关系。

:::::warning 警告
`has_parent` 会执行 join，因此比其他查询慢。随着匹配父文档数量增加，性能会下降。搜索中的每个 `has_parent` 查询都可能显著增加查询时间。
:::::

## 示例

要使用 `has_parent`，索引必须包含 `join` 字段映射：

```bash
PUT /my-index-000001
{
  "mappings": {
    "properties": {
      "my-join-field": {
        "type": "join",
        "relations": {
          "parent": "child"
        }
      },
      "tag": {
        "type": "keyword"
      }
    }
  }
}
```

以下查询返回父文档 `tag` 等于 `Elasticsearch` 的子文档：

```bash
GET /my-index-000001/_search
{
  "query": {
    "has_parent": {
      "parent_type": "parent",
      "query": {
        "term": {
          "tag": {
            "value": "Elasticsearch"
          }
        }
      }
    }
  }
}
```

## 顶层参数

- `parent_type`

  （必需，字符串）`join` 字段中映射的父关系名称。

- `query`

  （必需，query object）在指定父文档上运行的查询。如果父文档匹配该查询，则返回其子文档。

- `score`

  （可选，布尔值，默认 `false`）是否将匹配父文档的相关性评分聚合到子文档中。

  当 `score` 为 `false` 时：忽略父文档评分，每个子文档的相关性评分等于 `query` 的 `boost`（默认 `1`）。

  当 `score` 为 `true` 时：匹配父文档的相关性评分会聚合到子文档评分中。

- `ignore_unmapped`

  （可选，布尔值，默认 `false`）是否忽略未映射的 `parent_type` 而不返回任何文档，而不是报错。设为 `false` 时，`parent_type` 未映射会返回错误。可用于查询多个可能不包含该 `parent_type` 的索引。

## 排序说明

不能使用标准排序选项对 `has_parent` 查询结果排序。

如果需要根据父文档中的字段对返回的子文档排序，应使用 `function_score` 查询并按 `_score` 排序：

```bash
GET /_search
{
  "query": {
    "has_parent": {
      "parent_type": "parent",
      "score": true,
      "query": {
        "function_score": {
          "script_score": {
            "script": "_score * doc['view_count'].value"
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-has-parent-query.html)
