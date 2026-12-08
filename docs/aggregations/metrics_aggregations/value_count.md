# 值计数聚合（Value count aggregation）

`value_count` 是一个单值指标聚合，用于统计从聚合文档中提取出的值的数量。

这些值可以：

- 从文档中的指定字段提取；
- 或由提供的脚本生成。

该聚合器通常会与其他单值聚合一起使用。例如，在计算 `avg` 时，你可能还想知道平均值是基于多少个值计算出来的。

`value_count` **不会去重**。即使某个字段中存在重复值，每个值也会被单独计数。

## 基本用法

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "types_count": {
      "value_count": {
        "field": "type"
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
    "types_count": {
      "value": 7
    }
  }
}
```

聚合名称（上例中的 `types_count`）也是从返回结果中检索该聚合结果的 key。

## 脚本 / 运行时字段

如果需要统计比单个字段中的值更复杂的内容，可以在运行时字段上执行聚合。

```bash
POST /sales/_search
{
  "size": 0,
  "runtime_mappings": {
    "tags": {
      "type": "keyword",
      "script": """
        emit(doc['type'].value);
        if (doc['promoted'].value) {
          emit('hot');
        }
      """
    }
  },
  "aggs": {
    "tags_count": {
      "value_count": {
        "field": "tags"
      }
    }
  }
}
```

该示例在 `runtime_mappings` 中定义了一个名为 `tags` 的运行时字段，并在脚本中：

1. `emit(doc['type'].value)`：输出 `type` 字段的值；
2. 如果 `promoted` 为 true，则额外输出 `hot`；
3. `value_count` 再对运行时字段 `tags` 中的值进行计数。

## 直方图字段（Histogram fields）

当 `value_count` 聚合用于直方图字段时，聚合结果是该直方图 `counts` 数组中所有数字的总和。

正文示例使用如下索引存储预聚合的 latency histogram 数据：

```bash
PUT /metrics_index/_doc/1
{
  "network.name": "net-1",
  "latency_histo": {
    "values": [0.1, 0.2, 0.3, 0.4, 0.5],
    "counts": [3, 7, 23, 12, 6]
  }
}
```

```bash
PUT /metrics_index/_doc/2
{
  "network.name": "net-2",
  "latency_histo": {
    "values": [0.1, 0.2, 0.3, 0.4, 0.5],
    "counts": [8, 17, 8, 7, 6]
  }
}
```

查询示例：

```bash
POST /metrics_index/_search?size=0
{
  "aggs": {
    "total_requests": {
      "value_count": {
        "field": "latency_histo"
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
    "total_requests": {
      "value": 97
    }
  }
}
```

计算过程：

- `net-1`：`3 + 7 + 23 + 12 + 6 = 51`
- `net-2`：`8 + 17 + 8 + 7 + 6 = 46`
- 总计：`51 + 46 = 97`

## 参数

- `field`

  （必需，字符串）指定要进行计数的字段，例如 `type`、`tags`、`latency_histo`。当字段是直方图字段时，`value_count` 会对 `counts` 数组中的所有数字求和。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-valuecount-aggregation.html)
