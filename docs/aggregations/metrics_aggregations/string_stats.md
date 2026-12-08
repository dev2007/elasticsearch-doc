# 字符串统计聚合（String stats aggregation）

`string_stats` 是一种多值指标聚合，用于计算从被聚合文档中提取的字符串值的统计信息。这些值可以来自特定的 `keyword` 字段。

`string_stats` 聚合返回以下结果：

- `count`：被计数的非空字段数量。
- `min_length`：最短 term 的长度。
- `max_length`：最长 term 的长度。
- `avg_length`：所有 term 的平均长度。
- `entropy`：基于聚合收集到的所有 term 计算得到的 Shannon Entropy 值。Shannon Entropy 用于量化字段中包含的信息量，可用于衡量数据集的多样性、相似性、随机性等属性。

聚合名称（例如 `message_stats`）也会作为从返回结果中检索该聚合结果的 key。

## 基础用法

```bash
POST /my-index-000001/_search?size=0
{
  "aggs": {
    "message_stats": {
      "string_stats": {
        "field": "message.keyword"
      }
    }
  }
}
```

上述聚合会计算所有文档中 `message.keyword` 字段的字符串统计信息。

响应：

```json
{
  ...
  "aggregations": {
    "message_stats": {
      "count": 5,
      "min_length": 24,
      "max_length": 30,
      "avg_length": 28.8,
      "entropy": 3.94617750050791
    }
  }
}
```

## 字符分布（Character distribution）

Shannon Entropy 的计算基于所有被聚合收集的 term 中每个字符出现的概率。

如需查看所有字符的概率分布，可以添加 `show_distribution` 参数，默认值为 `false`。

```bash
POST /my-index-000001/_search?size=0
{
  "aggs": {
    "message_stats": {
      "string_stats": {
        "field": "message.keyword",
        "show_distribution": true
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "message_stats": {
      "count": 5,
      "min_length": 24,
      "max_length": 30,
      "avg_length": 28.8,
      "entropy": 3.94617750050791,
      "distribution": {
        " ": 0.1527777777777778,
        "e": 0.14583333333333334,
        "s": 0.09722222222222222,
        "m": 0.08333333333333333,
        "t": 0.0763888888888889,
        "h": 0.0625,
        "a": 0.041666666666666664,
        "i": 0.041666666666666664,
        "r": 0.041666666666666664,
        "g": 0.034722222222222224,
        "n": 0.034722222222222224,
        "o": 0.034722222222222224,
        "u": 0.034722222222222224,
        "b": 0.027777777777777776,
        "w": 0.027777777777777776,
        "c": 0.013888888888888888,
        "E": 0.006944444444444444,
        "l": 0.006944444444444444,
        "1": 0.006944444444444444,
        "2": 0.006944444444444444,
        "3": 0.006944444444444444,
        "4": 0.006944444444444444,
        "y": 0.006944444444444444
      }
    }
  }
}
```

`distribution` 对象显示每个字符在所有 term 中出现的概率，字符按概率降序排列。

## 脚本 / 运行时字段

如果需要对比单个字段更复杂的内容计算 `string_stats`，可以在运行时字段上运行聚合。

```bash
POST /my-index-000001/_search
{
  "size": 0,
  "runtime_mappings": {
    "message_and_context": {
      "type": "keyword",
      "script": """
        emit(doc['message.keyword'].value + ' ' + doc['context.keyword'].value)
      """
    }
  },
  "aggs": {
    "message_stats": {
      "string_stats": {
        "field": "message_and_context"
      }
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下，缺少值的文档会被忽略；也可以将其视为具有某个指定值。

```bash
POST /my-index-000001/_search?size=0
{
  "aggs": {
    "message_stats": {
      "string_stats": {
        "field": "message.keyword",
        "missing": "[empty message]"
      }
    }
  }
}
```

上述示例中，`message` 字段没有值的文档会被视为具有值 `[empty message]`。

## 返回值

| 返回值 | 说明 |
|:--|:--|
| `count` | 被计数的非空字段数量 |
| `min_length` | 最短 term 的长度 |
| `max_length` | 最长 term 的长度 |
| `avg_length` | 所有 term 的平均长度 |
| `entropy` | 基于所有收集的 term 计算出的 Shannon Entropy 值，用于衡量字段中的信息量、多样性、相似性或随机性等 |
| `distribution` | 仅在 `show_distribution` 为 `true` 时返回，表示每个字符在所有 term 中出现的概率，字符按概率降序排列 |

## 参数

- `field`

  （必需，字符串）指定用于计算字符串统计信息的字段，例如 `message.keyword`。如果需要基于更复杂的内容计算，可使用运行时字段。

- `show_distribution`

  （可选，布尔值）是否返回字符概率分布，默认 `false`。设置为 `true` 时，返回结果中包含 `distribution` 对象。

- `missing`

  （可选）定义缺少字段值的文档如何处理。默认忽略缺值文档；也可指定一个值，使缺值文档按该值参与聚合。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-string-stats-aggregation.html)
