# Nested 查询（Nested query）

`nested` 查询用于包装另一个查询，以搜索 `nested` 字段。

`nested` 查询会像搜索被索引为独立文档一样搜索 nested 字段对象。如果某个对象匹配搜索，`nested` 查询会返回其根父文档。

## 示例

要使用 `nested` 查询，索引必须包含 `nested` 字段映射：

```bash
PUT /my-index-000001
{
  "mappings": {
    "properties": {
      "obj1": {
        "type": "nested"
      }
    }
  }
}
```

以下查询在 `obj1` 上搜索 `blue` 且 `count > 5` 的嵌套对象：

```bash
GET /my-index-000001/_search
{
  "query": {
    "nested": {
      "path": "obj1",
      "query": {
        "bool": {
          "must": [
            { "match": { "obj1.name": "blue" } },
            { "range": { "obj1.count": { "gt": 5 } } }
          ]
        }
      },
      "score_mode": "avg"
    }
  }
}
```

## 顶层参数

- `path`

  （必需，字符串）要搜索的 nested 对象路径。

- `query`

  （必需，query object）在 `path` 中的 nested 对象上运行的查询。如果某个对象匹配搜索，`nested` 查询会返回根父文档。

  可以使用完整路径的点号表示法搜索 nested 字段，例如 `obj1.name`。多层 nested 会自动支持并检测：如果内层 nested 查询位于另一个 nested 查询中，它会自动匹配相关的嵌套层级，而不是根层级。

- `score_mode`

  （可选，字符串）指示匹配子对象的评分如何影响根父文档的相关性分数。有效值：

  - `avg`（默认）：所有匹配子对象评分的平均值。
  - `max`：最高评分。
  - `min`：最低评分。
  - `none`：不使用子对象评分，父文档得 `0` 分。
  - `sum`：所有匹配子对象评分相加。

- `ignore_unmapped`

  （可选，布尔值，默认 `false`）是否忽略未映射的路径而不返回任何文档，而不是报错。设为 `false` 时，如果 `path` 是未映射字段，Elasticsearch 会返回错误。可用于查询多个索引，其中某些索引可能不包含相应字段路径。

- `inner_hits`

  可以使用 `inner_hits` 查看哪些 nested 对象匹配了 nested 查询，详见[检索内部命中](/search_your_data/retrieve_inner_hits)。

## 注意事项

如果在 `nested` 查询中运行 script query，只能访问 nested 文档的 doc values，不能访问父文档或根文档的 doc values。

## 多层 nested 查询示例

定义 `drivers` 索引，包含 nested 的 `driver` 字段，其中又有 nested 的 `vehicle` 字段：

```bash
PUT /drivers
{
  "mappings": {
    "properties": {
      "driver": {
        "type": "nested",
        "properties": {
          "last_name": { "type": "text" },
          "vehicle": {
            "type": "nested",
            "properties": {
              "make": { "type": "text" },
              "model": { "type": "text" }
            }
          }
        }
      }
    }
  }
}

PUT /drivers/_doc/1
{
  "driver" : {
        "last_name" : "McQueen",
        "vehicle" : [
            { "make" : "Powell Motors", "model" : "Canyonero" },
            { "make" : "Miller-Meteor", "model" : "Ecto-1" }
        ]
    }
}

PUT /drivers/_doc/2?refresh
{
  "driver" : {
        "last_name" : "Hudson",
        "vehicle" : [
            { "make" : "Mifune", "model" : "Mach Five" },
            { "make" : "Miller-Meteor", "model" : "Ecto-1" }
        ]
    }
}
```

使用多层 nested 查询，基于 `make` 和 `model` 字段匹配文档：

```bash
GET /drivers/_search
{
  "query": {
    "nested": {
      "path": "driver",
      "query": {
        "nested": {
          "path": "driver.vehicle",
          "query": {
            "bool": {
              "must": [
                { "match": { "driver.vehicle.make": "Powell Motors" } },
                { "match": { "driver.vehicle.model": "Canyonero" } }
              ]
            }
          }
        }
      }
    }
  }
}
```

只返回文档 `1`，其 `_score` 为 `3.7349272`。

## `must_not` 子句与 nested 查询

如果一个文档中的某个 nested 对象匹配 `nested` 查询，该文档就会作为命中返回，即使同一文档中的其他 nested 对象不匹配。

示例文档：

```bash
PUT my-index
{
  "mappings": {
    "properties": {
      "comments": {
        "type": "nested"
      }
    }
  }
}

PUT my-index/_doc/1?refresh
{ "comments": [ { "author": "kimchy" } ] }

PUT my-index/_doc/2?refresh
{ "comments": [ { "author": "kimchy" }, { "author": "nik9000" } ] }

PUT my-index/_doc/3?refresh
{ "comments": [ { "author": "nik9000" } ] }
```

以下查询把 `must_not` 放在内层 nested 查询中：

```bash
POST my-index/_search
{
  "query": {
    "nested": {
      "path": "comments",
      "query": {
        "bool": {
          "must_not": [
            { "term": { "comments.author": "nik9000" } }
          ]
        }
      }
    }
  }
}
```

响应会返回文档 `1` 和 `2`：

- 文档 `1` 的 nested 对象匹配查询，返回父文档。
- 文档 `2` 中有一个 nested 对象不匹配，但另一个匹配，因此仍返回父文档。
- 文档 `3` 没有匹配的 nested 对象，不返回。

如果要**排除包含任意匹配 nested 对象的文档**，应使用外层 `must_not`：

```bash
POST my-index/_search
{
  "query": {
    "bool": {
      "must_not": [
        {
          "nested": {
            "path": "comments",
            "query": {
              "term": { "comments.author": "nik9000" }
            }
          }
        }
      ]
    }
  }
}
```

此时只返回文档 `1`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-nested-query.html)
