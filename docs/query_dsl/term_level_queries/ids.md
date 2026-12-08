# IDs 查询（IDs query）

`ids` 查询根据文档 ID 返回文档，使用存储在 `_id` 字段中的文档 ID 进行匹配。

## 示例

```bash
GET /_search
{
  "query": {
    "ids" : {
      "values" : ["1", "4", "100"]
    }
  }
}
```

## 顶层参数

- `values`

  （必需，字符串数组）文档 ID 数组。

## 与 terms 查询对比

`terms` 查询也能查询 `_id` 字段，二者语义接近：

```bash
GET /_search
{
  "query": {
    "terms": {
      "_id": ["1", "4", "100"]
    }
  }
}
```

区别：

| 对比项 | `ids` 查询 | `terms` 查询 |
|---|---|---|
| 查询目标 | 固定查询文档 `_id` | 可查询任意字段，也可查询 `_id` |
| 匹配方式 | 按文档 ID 精确匹配 | 按指定字段中的精确 term 匹配 |
| 参数 | `values` | 字段名 + 值数组 |
| 值类型 | 字符串数组 | 精确值数组，类型取决于字段映射 |
| 适用场景 | 已知一组文档 ID，直接取回这些文档 | 根据某字段的多个精确值筛选文档 |

如果目标就是按文档 ID 查询，通常 `ids` 查询更直接、更符合语义。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-ids-query.html)
