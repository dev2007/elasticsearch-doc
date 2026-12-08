# Exists 查询（Exists query）

`exists` 查询返回那些包含某个字段**已索引值**的文档。

一个文档字段可能没有已索引值，原因包括：

- 源 JSON 中该字段是 `null` 或 `[]`
- 该字段在映射中设置了 `"index": false` 和 `"doc_values": false`
- 字段值长度超过了映射中的 `ignore_above` 设置
- 字段值格式错误，且映射中定义了 `ignore_malformed`

## 示例

```bash
GET /_search
{
  "query": {
    "exists": {
      "field": "user"
    }
  }
}
```

## 顶层参数

- `field`

  （必需，字符串）要搜索的字段名。

虽然 JSON 值为 `null` 或 `[]` 时字段被视为不存在，但以下值表示该字段**确实存在**：

- 空字符串，例如 `""` 或 `"-"`
- 包含 `null` 和其他值的数组，例如 `[null, "foo"]`
- 字段映射中定义的自定义 null value

## 查找缺少已索引值的文档

可以使用 `bool` 查询中的 `must_not` 搭配 `exists` 查询：

```bash
GET /_search
{
  "query": {
    "bool": {
      "must_not": {
        "exists": {
          "field": "user.id"
        }
      }
    }
  }
}
```

该查询返回缺少 `user.id` 字段已索引值的文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-exists-query.html)
