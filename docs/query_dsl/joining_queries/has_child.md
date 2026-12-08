# Has child 查询（Has child query）

`has_child` 查询返回其关联子文档匹配所提供查询的父文档。可使用同一索引中的 `join` 字段映射在文档之间创建父子关系。

:::::warning 警告
`has_child` 会执行 join，因此比其他查询慢。随着指向唯一父文档的匹配子文档数量增加，性能会下降。搜索中的每个 `has_child` 查询都可能显著增加查询时间。

如果关心查询性能，请不要使用该查询；如果必须使用，请尽可能少用。
:::::

## 示例

要使用 `has_child`，索引必须包含 `join` 字段映射：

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
      }
    }
  }
}
```

查询示例：

```bash
GET /_search
{
  "query": {
    "has_child": {
      "type": "child",
      "query": {
        "match_all": {}
      },
      "max_children": 10,
      "min_children": 2,
      "score_mode": "min"
    }
  }
}
```

## 顶层参数

- `type`

  （必需，字符串）`join` 字段映射中的子关系（child relationship）名称。

- `query`

  （必需，query object）在指定类型的子文档上运行的查询。如果某个子文档匹配，则返回对应的父文档。

- `ignore_unmapped`

  （可选，布尔值，默认 `false`）是否忽略未映射的 `type` 而不返回任何文档，而不是报错。设为 `false` 时，`type` 未映射会返回错误。可用于查询多个索引，其中某些索引可能不包含该 `type`。

- `max_children`

  （可选，整数）允许返回父文档的匹配子文档最大数量。超过限制的父文档不会出现在结果中。

- `min_children`

  （可选，整数）父文档要被返回至少需要拥有的匹配子文档数量。未达到限制的父文档不会出现在结果中。

- `score_mode`

  （可选，字符串）匹配子文档的分数如何影响父文档的相关性分数。有效值：

  - `none`（默认）：不使用子文档评分，父文档得 `0` 分。
  - `avg`：所有匹配子文档评分的平均值。
  - `max`：最高评分。
  - `min`：最低评分。
  - `sum`：所有匹配子文档评分相加。

## 排序说明

不能使用标准排序选项对 `has_child` 查询的结果排序。

如果需要按子文档中的字段对返回的父文档排序，应使用 `function_score` 查询并按 `_score` 排序：

```bash
GET /_search
{
  "query": {
    "has_child": {
      "type": "child",
      "query": {
        "function_score": {
          "script_score": {
            "script": "_score * doc['click_count'].value"
          }
        }
      },
      "score_mode": "max"
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-has-child-query.html)
