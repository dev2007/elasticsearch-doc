# Terms set 查询（Terms set query）

`terms_set` 查询返回在指定字段中包含**最低数量的精确匹配词项**的文档。

`terms_set` 查询与 `terms` 查询相同，区别在于你可以定义返回文档所需匹配的词项数量。

例如：

- 字段 `programming_languages` 包含候选人掌握的编程语言（如 `c++`、`java`、`php`），可用 `terms_set` 返回至少匹配其中两种语言的文档。
- 字段 `permissions` 包含应用允许的用户权限列表，可用 `terms_set` 返回匹配这些权限子集的文档。

## 示例

创建索引 `job-candidates`：

```bash
PUT /job-candidates
{
  "mappings": {
    "properties": {
      "name": { "type": "keyword" },
      "programming_languages": { "type": "keyword" },
      "required_matches": { "type": "long" }
    }
  }
}

PUT /job-candidates/_doc/1?refresh
{
  "name": "Jane Smith",
  "programming_languages": [ "c++", "java" ],
  "required_matches": 2
}

PUT /job-candidates/_doc/2?refresh
{
  "name": "Jason Response",
  "programming_languages": [ "java", "php" ],
  "required_matches": 2
}
```

使用 `minimum_should_match_field` 查询至少匹配两个词项的文档：

```bash
GET /job-candidates/_search
{
  "query": {
    "terms_set": {
      "programming_languages": {
        "terms": [ "c++", "java", "php" ],
        "minimum_should_match_field": "required_matches"
      }
    }
  }
}
```

## 顶层参数

- `<field>`

  （必需，对象）要搜索的字段。

`<field>` 的参数：

- `terms`

  （必需，数组）要在指定字段中查找的词项数组。文档要返回，必须有指定数量的词项与字段值精确匹配（包括空格和大小写）。

  所需匹配词项数量由以下三个参数之一定义，且必须且只能提供其中一个：

  - `minimum_should_match`
  - `minimum_should_match_field`
  - `minimum_should_match_script`

- `minimum_should_match`

  （可选）指定返回文档所需的匹配词项数量。有效值参见 `minimum_should_match` 参数文档。

- `minimum_should_match_field`

  （可选，字符串）指定一个数值字段，该字段包含返回文档所需的匹配词项数量。

- `minimum_should_match_script`

  （可选，字符串）自定义脚本，返回所需匹配词项数量。适用于需要动态设置该数量的场景。

## 使用 minimum_should_match_script 的示例

以下查询中，`source` 参数表示：所需匹配词项数量不能超过 `params.num_terms`（`terms` 数组中的词项数量），同时取 `required_matches` 字段的值：

```bash
GET /job-candidates/_search
{
  "query": {
    "terms_set": {
      "programming_languages": {
        "terms": [ "c++", "java", "php" ],
        "minimum_should_match_script": {
          "source": "Math.min(params.num_terms, doc['required_matches'].value)"
        },
        "boost": 1.0
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-terms-set-query.html)
