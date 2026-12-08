# Simple query string 查询（Simple query string query）

`simple_query_string` 查询使用简化语法，将查询字符串解析为词项并执行匹配。它适合直接处理用户输入的场景，比 `query_string` 更健壮，不会因为无效语法而抛出错误。

## 示例

以下查询在 `body` 字段中搜索包含 `old`、`park` 或 `john` 的文档：

```bash
GET /_search
{
  "query": {
    "simple_query_string": {
      "query": "old park john",
      "fields": ["body"]
    }
  }
}
```

另一个示例使用 `+` 和 `-` 操作符：

```bash
GET /_search
{
  "query": {
    "simple_query_string": {
      "fields": ["body"],
      "query": "\"fried eggs\" +(eggplant | potato) -frittata"
    }
  }
}
```

## 支持的语法

`simple_query_string` 支持以下操作符：

| 操作符 | 含义 |
|---|---|
| `+` | AND 操作，所有用 `+` 连接的词项都必须匹配 |
| `\|` | OR 操作，任一被 `\|` 分隔的词项匹配即可 |
| `-` | 否定单个词项 |
| `"` | 将多个词项分组为短语 |
| `*` | 放在词项末尾表示前缀匹配（不支持前导通配符） |
| `(` `)` | 分组，控制优先级 |
| `~N` | 放在词项后表示编辑距离；放在短语后表示允许的邻近位置数 |

注意：

- 不支持字段限定语法，要搜索特定字段需使用 `fields` 参数。
- 前导通配符不受支持。
- 对用户输入而言，这种简化语法比 `query_string` 更安全、更不容易因语法错误失败。

## 顶层参数

- `query`

  （必需，字符串）要执行的查询字符串。

- `fields`

  （可选，字符串数组）要搜索的字段列表。支持通配符和 `^` boost 语法。默认使用索引的 `default_field`（通常是 `*`）。

- `default_operator`

  （可选，字符串）当查询字符串中没有显式操作符时使用的默认操作符：`or`（默认）或 `and`。

- `analyzer`

  （可选，字符串）用于将查询字符串解析为词项的分析器。默认使用字段映射中配置的搜索分析器。

- `flags`

  （可选，字符串）显式指定启用的操作符，使用 `|` 分隔。默认启用 `ALL`。可用值：`ALL`、`AND`、`OR`、`NOT`、`PHRASE`、`PRECEDENCE`、`ESCAPE`、`FUZZY`、`NEAR`、`SLOP`、`WHITESPACE`。

  例如只启用 `OR` 和 `PHRASE`：

  ```bash
  GET /_search
  {
    "query": {
      "simple_query_string": {
        "query": "foo bar",
        "fields": ["body"],
        "flags": "OR|PHRASE"
      }
    }
  }
  ```

- `lenient`

  （可选，布尔值）忽略格式错误，默认 `false`。

- `minimum_should_match`

  （可选，字符串）文档被返回前必须匹配的 term 最小数量。

- `quote_field_suffix`

  （可选，字符串）附加到引号包围文本的字段后缀，用于使用不同分析方式匹配精确短语。

- `fuzziness`

  （可选，字符串）允许的最大编辑距离。

- `fuzzy_prefix_length`

  （可选，整数）模糊匹配时保持不变的起始字符数量，默认 `0`。

- `fuzzy_max_expansions`

  （可选，整数）模糊查询扩展到的最大 term 数量，默认 `50`。

- `fuzzy_transpositions`

  （可选，布尔值）模糊匹配是否允许相邻字符交换，默认 `true`。

- `auto_generate_synonyms_phrase_query`

  （可选，布尔值）是否自动为多词同义词生成 phrase 查询，默认 `true`。

- `analyze_wildcard`

  （可选，布尔值）是否分析通配符词项，默认 `false`。

- `boost`

  （可选，浮点数）降低或提高查询的相关性分数，默认 `1.0`。

- `rewrite`

  （可选，字符串）用于重写查询的方法。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-simple-query-string-query.html)
