# 邻接矩阵聚合（Adjacency matrix aggregation）

一种返回邻接矩阵形式的桶聚合。请求提供一组命名过滤器表达式，类似于 `filters` 聚合请求。响应中的每个桶表示相交过滤器矩阵中的一个非空单元格。

给定名为 `A`、`B` 和 `C` 的过滤器，响应会返回具有以下名称的桶：

|   | A | B | C |
|:--|:--|:--|:--|
| A | A | A&B | A&C |
| B |   | B | B&C |
| C |   |   | C |

相交桶（例如 `A&C`）使用两个过滤器名称组合标记，默认分隔符为 `&`。注意，响应中不会同时包含 `C&A` 桶，因为它与 `A&C` 表示同一组文档。该矩阵是对称的，因此只返回一半。为此，会对过滤器名称字符串排序，并始终将较小的值放在分隔符左侧。

## 示例

以下 `interactions` 聚合使用 `adjacency_matrix` 判断哪些个人群体之间交换了电子邮件。

```bash
PUT emails/_bulk?refresh
{ "index" : { "_id" : 1 } }
{ "accounts" : ["hillary", "sidney"]}
{ "index" : { "_id" : 2 } }
{ "accounts" : ["hillary", "donald"]}
{ "index" : { "_id" : 3 } }
{ "accounts" : ["vladimir", "donald"]}
```

```bash
GET emails/_search
{
  "size": 0,
  "aggs" : {
    "interactions" : {
      "adjacency_matrix" : {
        "filters" : {
          "grpA" : { "terms" : { "accounts" : ["hillary", "sidney"] }},
          "grpB" : { "terms" : { "accounts" : ["donald", "mitt"] }},
          "grpC" : { "terms" : { "accounts" : ["vladimir", "nigel"] }}
        }
      }
    }
  }
}
```

响应包含每个过滤器以及过滤器组合的文档计数的桶。没有匹配文档的桶会从响应中排除。

```json
{
  "took": 9,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "interactions": {
      "buckets": [
        {
          "key":"grpA",
          "doc_count": 2
        },
        {
          "key":"grpA&grpB",
          "doc_count": 1
        },
        {
          "key":"grpB",
          "doc_count": 2
        },
        {
          "key":"grpB&grpC",
          "doc_count": 1
        },
        {
          "key":"grpC",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 参数

- `filters`

  （必需，对象）用于创建桶的过滤器。至少需要一个过滤器。过滤器总数不能超过 `indices.query.bool.max_clause_count` 设置。请参阅[过滤器限制](#过滤器限制)。

  `filters` 的属性：

  - `<filter>`

    （必需，Query DSL 对象）用于过滤文档的查询。键名即过滤器名称。

  - `separator`

    （可选，字符串）用于连接过滤器名称的分隔符。默认值为 `&`。

## 响应体

| 字段 | 类型 | 说明 |
|:--|:--|:--|
| `key` | 字符串 | 桶的过滤器。如果桶使用多个过滤器，过滤器名称会使用分隔符连接。 |
| `doc_count` | 整数 | 匹配该桶过滤条件的文档数量。 |

## 用法

单独使用该聚合时，它可以提供创建无向加权图所需的全部数据。

当与子聚合（例如 `date_histogram`）一起使用时，结果可以提供额外层级的数据，用于执行动态网络分析；这在需要检查随时间变化的交互时很重要。

## 过滤器限制

对于 `N` 个过滤器，生成的桶矩阵规模可达到 `N²/2`，成本可能很高。

- `circuit breaker` 设置会阻止生成过多桶的结果。
- 为避免过多磁盘查找，`indices.query.bool.max_clause_count` 设置用于限制过滤器数量。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-adjacency-matrix-aggregation.html)
