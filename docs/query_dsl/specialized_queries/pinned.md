# Pinned 查询（Pinned query）

Pinned 查询把选定文档提升到高于给定查询匹配文档的位置。该功能通常用于引导搜索者查看经过人工挑选、优先于任何“自然”匹配结果的文档。被提升（即“置顶”）的文档通过存储在 `_id` 字段中的文档 ID 来标识。

## 示例

### 通过 `ids` 置顶文档

```bash
GET /_search
{
  "query": {
    "pinned": {
      "ids": [ "1", "4", "100" ],
      "organic": {
        "match": {
          "description": "iphone"
        }
      }
    }
  }
}
```

## `pinned` 的顶层参数

### `ids`

（可选，数组）按结果中期望出现顺序排列的文档 ID 列表。如果未指定 `docs`，则此参数必需。

### `docs`

（可选，数组）按结果中期望出现顺序排列的文档列表。如果未指定 `ids`，则此参数必需。每个文档可以指定以下属性：

#### `_id`

（必需，字符串）唯一的文档 ID。

#### `_index`

（可选，字符串）包含该文档的索引。

### `organic`

用于给文档排序的任意查询，这些文档的排名位于“置顶”文档之下。

## 置顶特定索引中的文档

如果跨多个索引搜索，可以用 `docs` 在某个特定索引内置顶文档：

```bash
GET /_search
{
  "query": {
    "pinned": {
      "docs": [
        { "_index": "my-index-000001", "_id": "1" },
        { "_id": "4" }
      ],
      "organic": {
        "match": {
          "description": "iphone"
        }
      }
    }
  }
}
```

- 来自 `my-index-000001` 且 id 为 `1` 的文档将是第一条结果。
- 如果缺少 `_index`，则被查询索引中所有 id 为 `4` 的文档都会以相同评分被置顶。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-pinned-query.html)
