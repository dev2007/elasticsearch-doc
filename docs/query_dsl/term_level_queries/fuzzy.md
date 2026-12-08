# Fuzzy 查询（Fuzzy query）

`fuzzy` 查询返回包含与搜索词相似的词的文档，相似度通过 **Levenshtein 编辑距离**衡量。

编辑距离是指将一个词转换成另一个词所需的单字符更改次数。这些更改包括：

- 修改一个字符：`box → fox`
- 删除一个字符：`black → lack`
- 插入一个字符：`sic → sick`
- 调换两个相邻字符：`act → cat`

为了查找相似词，`fuzzy` 查询会在指定的编辑距离内创建搜索词的所有可能变体（扩展），然后返回与每个扩展项精确匹配的文档。

## 示例

简单示例：

```bash
GET /_search
{
  "query": {
    "fuzzy": {
      "user.id": {
        "value": "ki"
      }
    }
  }
}
```

使用高级参数：

```bash
GET /_search
{
  "query": {
    "fuzzy": {
      "user.id": {
        "value": "ki",
        "fuzziness": "AUTO",
        "max_expansions": 50,
        "prefix_length": 0,
        "transpositions": true,
        "rewrite": "constant_score_blended"
      }
    }
  }
}
```

## 顶层参数

- `<field>`

  （必需，对象）要搜索的字段。

`<field>` 的参数：

| 参数 | 必需 | 类型 | 默认值 | 说明 |
|---|---|---|---|---|
| `value` | 是 | 字符串 | — | 要在指定字段中查找的词项 |
| `fuzziness` | 否 | 字符串 | — | 允许的最大编辑距离 |
| `max_expansions` | 否 | 整数 | `50` | 创建的最大变体数量 |
| `prefix_length` | 否 | 整数 | `0` | 创建扩展时保持不变的开头字符数量 |
| `transpositions` | 否 | 布尔值 | `true` | 编辑操作是否包括相邻字符调换（如 `ab → ba`） |
| `rewrite` | 否 | 字符串 | — | 用于重写查询的方法 |

性能提示：应避免使用过高的 `max_expansions`，尤其是 `prefix_length` 为 `0` 时。检查大量变体会导致性能下降。

## 注意事项

如果 `search.allow_expensive_queries` 设置为 `false`，则不会执行 fuzzy 查询。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-fuzzy-query.html)
