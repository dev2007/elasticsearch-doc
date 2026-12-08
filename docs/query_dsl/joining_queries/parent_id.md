# Parent ID 查询（Parent ID query）

`parent_id` 查询返回通过 `join` 字段映射到指定父文档的子文档。

可使用 `join` 字段映射在同一索引中的文档之间创建父子关系。

## 示例

创建带 `join` 字段映射的索引：

```bash
PUT /my-index-000001
{
  "mappings": {
    "properties": {
      "my-join-field": {
        "type": "join",
        "relations": {
          "my-parent": "my-child"
        }
      }
    }
  }
}
```

写入父文档和子文档（子文档使用父文档 id `1` 作为 routing）：

```bash
PUT /my-index-000001/_doc/1?refresh
{
  "text": "This is a parent document.",
  "my-join-field": "my-parent"
}

PUT /my-index-000001/_doc/2?routing=1&refresh
{
  "text": "This is a child document.",
  "my-join-field": {
    "name": "my-child",
    "parent": "1"
  }
}
```

查询父文档 ID 为 `1` 的子文档：

```bash
GET /my-index-000001/_search
{
  "query": {
    "parent_id": {
      "type": "my-child",
      "id": "1"
    }
  }
}
```

## 顶层参数

- `id`

  （必需，字符串）父文档的 ID。`parent_id` 查询返回该父文档的子文档。

- `type`

  （必需，字符串）`join` 字段中映射的子关系名称，上例中为 `my-child`。

- `ignore_unmapped`

  （可选，布尔值，默认 `false`）是否忽略未映射的 `type` 而不返回任何文档，而不是报错。设为 `false` 时，`type` 未映射会返回错误。可用于查询多个可能不包含该 `type` 的索引。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-parent-id-query.html)
