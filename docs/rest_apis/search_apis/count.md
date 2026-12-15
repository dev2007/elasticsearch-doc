# Count API

## 请求

```text
GET /<target>/_count
```

## 前提条件

- 如果启用了 Elasticsearch 安全功能，你必须拥有目标数据流、索引或别名的 `read` 索引权限。

## 描述

count API 允许执行查询并获取该查询的匹配数量。可以通过以下两种方式之一提供查询：

- 包含 `q` 查询字符串参数
- 在请求体中定义 Query DSL

两者同时使用会返回错误。

count API 支持多目标语法。可以对多个数据流和索引运行单个 count API 搜索。

该操作广播到所有分片。对每个分片 id 组，会选出一个副本并在其上执行。这意味着副本可以提升 count 的可扩展性。

## 路径参数

| 参数 | 描述 |
|---|---|
| `<target>`（可选，字符串） | 要搜索的数据流、索引和别名的逗号分隔列表。支持通配符（`*`）。要搜索所有数据流和索引，省略此参数或使用 `*` 或 `_all`。 |

## 查询参数

| 参数 | 描述 |
|---|---|
| `allow_no_indices`（可选，布尔值） | 如果为 `false`，当任何通配符表达式、索引别名或 `_all` 值仅指向缺失或关闭的索引时，请求返回错误。即使请求还指向其他打开的索引也如此。默认 `true`。 |
| `analyzer`（可选，字符串） | 查询字符串使用的分析器。仅在指定 `q` 查询字符串参数时可用。 |
| `analyze_wildcard`（可选，布尔值） | 如果为 `true`，分析通配符和前缀查询。默认 `false`。仅在指定 `q` 参数时可用。 |
| `default_operator`（可选，字符串） | 查询字符串查询的默认操作符：`AND` 或 `OR`。默认 `OR`。仅在指定 `q` 参数时可用。 |
| `df`（可选，字符串） | 查询字符串中未给出字段前缀时用作默认值的字段。仅在指定 `q` 参数时可用。 |
| `expand_wildcards`（可选，字符串） | 通配符模式可匹配的索引类型。有效值：`all`、`open`、`closed`、`hidden`（必须与 `open`、`closed` 或两者组合）、`none`。默认 `open`。 |
| `ignore_throttled`（可选，布尔值） | 如果为 `true`，冻结时忽略具体、展开或别名的索引。默认 `true`。**7.16.0 起弃用。** |
| `ignore_unavailable`（可选，布尔值） | 如果为 `false`，请求指向缺失或关闭的索引时返回错误。默认 `false`。 |
| `lenient`（可选，布尔值） | 如果为 `true`，忽略查询字符串中基于格式的查询失败（例如向数值字段提供文本）。默认 `false`。仅在指定 `q` 参数时可用。 |
| `min_score`（可选，浮点数） | 设置文档纳入结果所需的最低 `_score` 值。 |
| `preference`（可选，字符串） | 指定执行操作的节点或分片。默认随机。 |
| `q`（可选，字符串） | Lucene 查询字符串语法的查询。指定 `q` 参数时，count API 不接受请求体。 |
| `routing`（可选，字符串） | 用于把操作路由到特定分片的自定义值。 |
| `terminate_after`（可选，整数） | 每个分片收集的最大文档数。查询达到此限制时，Elasticsearch 提前终止查询。谨慎使用。避免对后备索引跨多个数据层的数据流指定此参数。 |

## 请求体

| 字段 | 描述 |
|---|---|
| `query`（可选，query 对象） | 使用 Query DSL 定义搜索查询。 |

## 示例

获取搜索查询的匹配数量：

```http
GET /my-index-000001/_count?q=user:kimchy
```

完整示例：

```http
PUT /my-index-000001/_doc/1?refresh
{
  "user.id": "kimchy"
}

GET /my-index-000001/_count?q=user:kimchy

GET /my-index-000001/_count
{
  "query" : {
    "term" : { "user.id" : "kimchy" }
  }
}
```

以上两个示例效果相同：统计 `my-index-000001` 中 `user.id` 为 `kimchy` 的文档数量。API 返回如下响应：

```json
{
  "count": 1,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  }
}
```

查询是可选的。未提供查询时，API 使用 `match_all` 统计所有文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-count.html)
