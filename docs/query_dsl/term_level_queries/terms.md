# Terms 查询（Terms query）

`terms` 查询返回在指定字段中包含一个或多个**精确 term** 的文档。

`terms` 查询与 `term` 查询相同，区别在于可以搜索多个值。只要文档包含其中至少一个 term 就会匹配。

如果要搜索包含多个匹配 term 的文档，应使用 `terms_set` 查询。

## 示例

以下搜索返回 `user.id` 字段包含 `kimchy` 或 `elkbee` 的文档：

```bash
GET /_search
{
  "query": {
    "terms": {
      "user.id": ["kimchy", "elkbee"],
      "boost": 1.0
    }
  }
}
```

## 顶层参数

- `<field>`

  （可选，对象）要搜索的字段，值为要在该字段中查找的 term 数组。文档要返回，必须有一个或多个 term 与字段值精确匹配（包括空格和大小写）。

  默认情况下，Elasticsearch 将 `terms` 查询限制为最多 **65536 个 terms**。可通过 `index.max_terms_count` 修改该限制。此限制也适用于通过 terms lookup 获取的 terms。

- `boost`

  （可选，浮点数）降低或提高查询的相关性评分，默认 `1.0`。

## 高亮 terms 查询

高亮是尽力而为（best-effort）的。Elasticsearch 可能不会为 `terms` 查询返回高亮结果，这取决于高亮器类型和查询中的 terms 数量。

## Terms lookup

Terms lookup 会获取已有文档的字段值，然后用这些值作为搜索 terms，这在搜索大量 terms 时很有帮助。要求：

- 字段的 `_source` 必须启用。
- 不能使用跨集群搜索在远程索引上运行 terms lookup。
- 默认最多 65536 个 terms（包括 lookup 获取的），可用 `index.max_terms_count` 修改。

为减少网络流量，terms lookup 会尽可能从本地数据节点的分片中获取文档值。如果 terms 数据不大，可考虑使用单个 primary shard 并完整复制到所有适用 data node 的索引。

### Terms lookup 参数

- `index`

  （必需，字符串）从中获取字段值的索引名称。

- `id`

  （必需，字符串）从中获取字段值的文档 ID。

- `path`

  （必需，字符串）从中获取字段值的字段名。Elasticsearch 使用这些字段值作为查询的搜索 terms。如果字段值包含嵌套内部对象数组，可使用点号语法访问。

- `routing`

  （可选，字符串）获取 term 值文档的自定义 routing 值。如果文档索引时提供了自定义 routing，此参数必填。

### Terms lookup 示例

```bash
PUT my-index-000001
{
  "mappings": {
    "properties": {
      "color": {
        "type": "keyword"
      }
    }
  }
}

PUT my-index-000001/_doc/1
{
  "color": ["blue", "green"]
}

PUT my-index-000001/_doc/2
{
  "color": "blue"
}

GET my-index-000001/_search?pretty
{
  "query": {
    "terms": {
      "color": {
        "index": "my-index-000001",
        "id": "2",
        "path": "color"
      }
    }
  }
}
```

文档 2 的 `color` 值为 `blue`，文档 1 的 `color` 包含 `blue`，因此返回两个文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-terms-query.html)
