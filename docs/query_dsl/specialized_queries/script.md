# Script 查询（Script query）

运行时字段（runtime fields）提供了非常相似但更灵活的特性：你编写脚本生成字段值，这些值在任何地方都可用，例如字段、所有查询和聚合。

`script` 查询根据提供的脚本过滤文档，通常用于过滤器上下文。

使用脚本可能导致搜索速度变慢，参见“脚本、缓存和搜索速度”。

## 示例

### 示例请求

```bash
GET /_search
{
  "query": {
    "bool": {
      "filter": {
        "script": """
          double amount = doc['amount'].value;
          if (doc['type'].value == 'expense') {
            amount *= -1;
          }
          return amount < 10;
        """
      }
    }
  }
}
```

### 用运行时字段实现同等效果

在搜索查询中使用运行时字段也能得到相同结果。使用 `_search` API 的 `fields` 参数，可以在同一次查询中一并获取这些值：

```bash
GET /_search
{
  "runtime_mappings": {
    "amount.signed": {
      "type": "double",
      "script": """
        double amount = doc['amount'].value;
        if (doc['type'].value == 'expense') {
          amount *= -1;
        }
        emit(amount);
      """
    }
  },
  "query": {
    "bool": {
      "filter": {
        "range": {
          "amount.signed": { "lt": 10 }
        }
      }
    }
  },
  "fields": [{"field": "amount.signed"}]
}
```

### 自定义参数示例

与过滤器一样，脚本会被缓存以加快执行速度。如果经常改动脚本的参数，建议把参数存放在脚本的 `params` 参数中。例如：

```bash
GET /_search
{
  "query": {
    "bool": {
      "filter": {
        "script": {
          "script": {
            "source": "doc['num1'].value > params.param1",
            "lang": "painless",
            "params": {
              "param1": 5
            }
          }
        }
      }
    }
  }
}
```

## `script` 的顶层参数

- `script`

  （必需，脚本对象）包含作为查询运行的脚本。该脚本必须返回布尔值 `true` 或 `false`。

## 脚本参数

内嵌脚本对象支持以下参数（本页示例展示了 `source`、`lang`、`params`，`id` 用于引用已存储的脚本）：

- `source`

  （可选，字符串）脚本源码，例如 `"doc['num1'].value > params.param1"`。

- `id`

  （可选，字符串）已存储脚本的 id。

- `lang`

  （可选，字符串）脚本语言，例如 `painless`。

- `params`

  （可选，对象）脚本参数。经常变化的参数应放在这里，以便脚本本身保持可被缓存。

## 注意事项

- 使用脚本可能导致搜索速度变慢。
- 如果 `search.allow_expensive_queries` 设为 `false`，script 查询将不会执行。
- 运行时字段是与之非常相似但更灵活的特性，可以创建在任何地方都可用的字段值。
- 通过运行时字段加 `_search` API 的 `fields` 参数，可以获得与 script 查询相同的结果。
- 脚本与过滤器一样会被缓存以加快执行速度。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-script-query.html)
