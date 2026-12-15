# 字段使用统计 API（Field usage stats API）

> **技术预览**：此功能处于技术预览阶段，未来版本可能会更改或移除。Elastic 会尽力修复问题，但技术预览中的功能不受官方 GA 功能的支持 SLA 约束。

返回索引的每个分片和每个字段的使用信息。集群上运行查询时自动捕获字段使用统计。访问给定字段的分片级搜索请求，即使在该请求中多次访问，也计为一次使用。

## 示例请求

```http
GET /my-index-000001/_field_usage_stats
```

## 请求

```text
GET /<index>/_field_usage_stats
```

## 前提条件

- 如果启用了 Elasticsearch 安全功能，你必须拥有目标索引或索引别名的 `manage` 索引权限。

## 路径参数

| 参数 | 类型 | 描述 |
|---|---|---|
| `<index>` | （可选，字符串） | 用于限制请求的索引名称的逗号分隔列表或通配符表达式。 |

## 查询参数

| 参数 | 类型 | 描述 |
|---|---|---|
| `allow_no_indices` | （可选，布尔值） | 如果为 `false`，当任何通配符表达式、索引别名或 `_all` 值仅指向缺失或关闭的索引时，请求返回错误。即使请求还指向其他打开的索引也如此。 |
| `expand_wildcards` | （可选，字符串） | 通配符模式可匹配的索引类型。有效值：`all`（匹配任何数据流或索引，包括隐藏的）、`open`（匹配打开的非隐藏索引及非隐藏数据流）、`closed`（匹配关闭的非隐藏索引及非隐藏数据流；数据流不能关闭）、`hidden`（匹配隐藏数据流和隐藏索引，必须与 `open`、`closed` 或两者组合）、`none`（不接受通配符模式）。支持逗号分隔值，如 `open,hidden`。 |
| `ignore_unavailable` | （可选，布尔值） | 如果为 `false`，请求指向缺失或关闭的索引时返回错误。默认 `false`。 |
| `wait_for_active_shards` | （可选，字符串） | 继续操作前必须处于活动状态的每个分片的副本数。设为 `all` 或不超过索引中每个分片副本总数（`number_of_replicas+1`）的非负整数。默认 `1`，即只等待每个主分片活动。 |
| `fields` | （可选，字符串） | 要包含在统计中的字段的逗号分隔列表或通配符表达式。 |

## 响应体

响应体报告索引中字段所依据的数据结构在每分片上的使用计数。给定请求对每个计数的递增最大值为 `1`，即使请求多次访问同一字段。

| 字段 | 类型 | 描述 |
|---|---|---|
| `any` | （整数） | 表示字段的任何类型的用途（例如通过倒排索引、存储字段、doc values 等），给定搜索请求中任何用途只计一次。 |
| `inverted_index` | （对象） | 倒排索引由索引映射参数启用，并通过设置字段的 `index_options` 配置。 |
| `stored_fields` | （整数） | 表示存储字段的用途。通过 `store` 映射选项启用，通过 `stored_fields` 查询选项访问。注意 `_source` 和 `_id` 字段默认存储，其用途计在此处。 |
| `doc_values` | （整数） | 表示 doc values 的用途，主要用于排序和聚合。通过 `doc_values` 映射参数启用。 |
| `points` | （整数） | 表示 Lucene PointValues 的用途，它是大多数数值字段数据类型的基础，包括空间类型、数字、日期等。供范围、计数、分桶、最小/最大、直方图、空间等查询/聚合使用。 |
| `norms` | （整数） | 表示 norms 的用途，norms 包含用于评分的索引时加权值。 |
| `term_vectors` | （整数） | 表示词向量的用途，允许在搜索时检索文档的词条。用途包括高亮和 More Like This 查询。 |
| `knn_vectors` | （整数） | 表示 `knn_vectors` 字段类型的用途，主要用于 k 近邻（kNN）搜索。 |

**`inverted_index` 的属性：**

| 字段 | 类型 | 描述 |
|---|---|---|
| `terms` | （整数） | 表示倒排索引中词条的用途，回答「该字段的倒排索引是否被使用？」。 |
| `postings` | （整数） | 表示倒排列表的用途，倒排列表包含给定词条的文档 id。 |
| `proximity` | （整数） | 表示倒排索引中位置、偏移量或 payload 的任何用途，给定搜索请求中任何用途只计一次。 |
| `positions` | （整数） | 表示倒排索引中位置数据（词条顺序）的用途。 |
| `term_frequencies` | （整数） | 表示倒排索引中词频的用途，词频用于计算评分。 |
| `offsets` | （整数） | 表示倒排索引中偏移量的用途，偏移量存储词条的起止字符偏移。 |
| `payloads` | （整数） | 表示倒排索引中 payload 的用途，例如通过 delimited payload 词元过滤器或用户自定义的分析组件与插件。 |

## 示例

以下请求获取索引 `my-index-000001` 在当前可用分片上的字段使用信息：

```http
GET /my-index-000001/_field_usage_stats
```

API 返回如下响应（节选）：

```json
{
    "_shards": {
        "total": 1,
        "successful": 1,
        "failed": 0
    },
    "my-index-000001": {
        "shards": [
            {
                "tracking_id": "MpOl0QlTQ4SYYhEe6KgJoQ",
                "tracking_started_at_millis": 1625558985010,
                "routing": {
                    "state": "STARTED",
                    "primary": true,
                    "node": "gA6KeeVzQkGURFCUyV-e8Q",
                    "relocating_node": null
                },
                "stats": {
                    "all_fields": {
                        "any": "6",
                        "inverted_index": {
                            "terms": 1,
                            "postings": 1,
                            "proximity": 1,
                            "positions": 0,
                            "term_frequencies": 1,
                            "offsets": 0,
                            "payloads": 0
                        },
                        "stored_fields": 2,
                        "doc_values": 1,
                        "points": 0,
                        "norms": 1,
                        "term_vectors": 0,
                        "knn_vectors": 0
                    },
                    "fields": {
                        "_id": {
                            "any": 1,
                            "inverted_index": {
                                "terms": 1,
                                "postings": 1,
                                "proximity": 1,
                                "positions": 0,
                                "term_frequencies": 1,
                                "offsets": 0,
                                "payloads": 0
                            },
                            "stored_fields": 1,
                            "doc_values": 0,
                            "points": 0,
                            "norms": 0,
                            "term_vectors": 0,
                            "knn_vectors": 0
                        },
                        "_source": { ... },
                        "context": { ... },
                        "message.keyword": { ... }
                    }
                }
            }
        ]
    }
}
```

- `all_fields` 部分报告（所列分片上）索引中所有字段的使用计数总和。
- `fields` 中的每个条目（例如 `_id`）— 报告使用计数的字段名（在所列分片上）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/field-usage-stats.html)
