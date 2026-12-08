# Term 查询（Term query）

`term` 查询返回在指定字段中包含**精确 term** 的文档。

可以使用 `term` 查询基于精确值查找文档，例如价格、产品 ID 或用户名。

:::::warning 警告
避免将 `term` 查询用于 `text` 字段。

默认情况下，Elasticsearch 会在索引构建过程中修改 `text` 字段的值，使精确匹配变得困难。要搜索 `text` 字段值，请使用 [match 查询](/query_dsl/full_text_queries/match)。
:::::

## 示例

```bash
GET /_search
{
  "query": {
    "term": {
      "user.id": {
        "value": "kimchy",
        "boost": 1.0
      }
    }
  }
}
```

## 顶层参数

- `<field>`

  （必需，对象）要搜索的字段。

`<field>` 的参数：

- `value`

  （必需，字符串）要在指定字段中查找的 term。文档要被返回，该 term 必须与字段值**完全匹配**，包括空格和大小写。

- `boost`

  （可选，浮点数）降低或提高查询的相关性评分，默认 `1.0`。`0` 到 `1.0` 降低评分，大于 `1.0` 提高评分。

- `case_insensitive`

  （可选，布尔值，自 7.10.0 起引入）设为 `true` 时，允许该值与索引字段值进行 ASCII 大小写不敏感匹配。默认 `false`，此时是否区分大小写取决于底层字段映射。

## term 查询与 match 查询的区别

创建包含 `text` 字段 `full_text` 的索引并写入 `Quick Brown Foxes!`：

```bash
PUT my-index-000001
{
  "mappings": {
    "properties": {
      "full_text": { "type": "text" }
    }
  }
}

PUT my-index-000001/_doc/1
{
  "full_text":   "Quick Brown Foxes!"
}
```

由于 `full_text` 是 text 字段，Elasticsearch 在分析期间将 `Quick Brown Foxes!` 转为 `[quick, brown, fox]`。

用 term 查询搜索 `Quick Brown Foxes!`：

```bash
GET my-index-000001/_search?pretty
{
  "query": {
    "term": {
      "full_text": "Quick Brown Foxes!"
    }
  }
}
```

由于字段中不再包含该精确 term，此查询不返回结果。

用 match 查询搜索同样的文本：

```bash
GET my-index-000001/_search?pretty
{
  "query": {
    "match": {
      "full_text": "Quick Brown Foxes!"
    }
  }
}
```

match 查询会在搜索前分析查询词，返回包含 `quick`、`brown` 或 `fox` token 的文档，响应 `_score` 为 `0.8630463`。

## 词条级查询与全文查询对比

| 对比项 | 词条级查询（如 `term`） | 全文查询（如 `match`） |
|---|---|---|
| 分析 | 不分析查询词 | 分析查询词 |
| 匹配方式 | 与索引中的 term 精确匹配 | 查找字段中分析后的 token |
| 适用场景 | ID、用户名、价格等精确值 | `text` 字段的自然语言文本 |
| 对 text 字段 | 可能无结果或结果很差 | 适合 |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-term-query.html)
