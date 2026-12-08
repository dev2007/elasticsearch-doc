# 顶部指标聚合（Top metrics aggregation）

`top_metrics` 聚合会从具有最大或最小“sort”值的文档中选择指标值。例如，下面的示例获取 `s` 值最大的文档上的 `m` 字段值。

`top_metrics` 在理念上与 `top_hits` 聚合非常相似，但由于它更受限制，因此可以用更少的内存完成工作，并且通常更快。

## 参数

- `metrics`

  （必需）选择要返回的“顶部”文档的字段。

  单个指标：

  ```json
  {
    "metrics": {
      "field": "m"
    }
  }
  ```

  多个指标：

  ```json
  {
    "metrics": [
      { "field": "m" },
      { "field": "i" }
    ]
  }
  ```

  `metrics.field` 支持以下字段类型：

  - `boolean`
  - `ip`
  - `keywords`
  - `numbers`

  除 `keywords` 外，对应类型的运行时字段也受支持。`metrics.field` **不支持数组值字段**，对数组值执行 `top_metric` 聚合可能返回不一致的结果。

- `sort`

  （必需）决定选择哪个文档，功能上与搜索请求中的 `sort` 字段相同，但有以下区别：

  - 不能用于以下字段类型：`binary`、`flattened`、`ip`、`keyword`、`text`
  - 只支持单个排序值，因此并列时哪个文档胜出未指定

  聚合返回的指标来自搜索请求会首先返回的那个文档。

  获取 `s` 最大的文档：

  ```json
  { "sort": { "s": "desc" } }
  ```

  获取 `s` 最小的文档：

  ```json
  { "sort": { "s": "asc" } }
  ```

  获取距离 `35.7796, -78.6382` 最近的文档：

  ```json
  { "sort": { "_geo_distance": { "location": "POINT (-78.6382 35.7796)" } } }
  ```

  获取评分最高的文档：

  ```json
  { "sort": "_score" }
  ```

  混合数值类型场景中，可以显式指定数值类型：

  ```json
  { "sort": { "s": { "order": "asc", "numeric_type": "double" } } }
  ```

- `missing`

  （可选）定义如何处理缺失值。默认情况下，如果任何关键组件缺失，则忽略整个文档。可以使用 `missing` 将缺失组件视为具有某个值。

- `size`

  （可选，整数）返回前几个文档的指标，默认 `1`，默认最大值为 `10`。该默认值很保守，可通过 `top_metrics_max_size` 索引设置提高。较大的 `size` 会消耗较多内存，尤其在包含大量 bucket 的聚合中（如 `terms`）。如果 `size > 1`，`top_metrics` 聚合不能作为排序目标。

## 返回值

`top` 是聚合结果数组，包含被选中的顶部文档对应的排序值和指标值：

```json
{
  "aggregations": {
    "tm": {
      "top": [
        {
          "sort": [3],
          "metrics": {
            "m": 2.718280076980591
          }
        }
      ]
    }
  }
}
```

## 示例 1：基本用法

```bash
POST /test/_bulk?refresh
{"index":{}}
{"s":1,"m":3.1415}
{"index":{}}
{"s":2,"m":1.0}
{"index":{}}
{"s":3,"m":2.71828}
```

```bash
POST /test/_search?filter_path=aggregations
{"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"s":"desc"}}}}}
```

返回：

```json
{
  "aggregations": {
    "tm": {
      "top": [
        {
          "sort": [3],
          "metrics": {
            "m": 2.718280076980591
          }
        }
      ]
    }
  }
}
```

## 示例 2：多个指标

```bash
PUT /test
{"mappings":{"properties":{"d":{"type":"date"}}}}
```

```bash
POST /test/_bulk?refresh
{"index":{}}
{"s":1,"m":3.1415,"i":1,"d":"2020-01-01T00:12:12Z","t":"cat"}
{"index":{}}
{"s":2,"m":1,"i":6,"d":"2020-01-02T00:12:12Z","t":"dog"}
{"index":{}}
{"s":3,"m":2.71828,"i":-12,"d":"2019-12-31T00:12:12Z","t":"chicken"}
```

```bash
POST /test/_search?filter_path=aggregations
{"aggs":{"tm":{"top_metrics":{"metrics":[{"field":"m"},{"field":"i"},{"field":"d"},{"field":"t.keyword"}],"sort":{"s":"desc"}}}}}
```

返回：

```json
{
  "aggregations": {
    "tm": {
      "top": [
        {
          "sort": ["2020-01-01T02:01:01.000Z"],
          "metrics": {
            "m": 2.718280076980591,
            "i": -12,
            "d": "2019-12-31T00:12:12.000Z",
            "t.keyword": "chicken"
          }
        }
      ]
    }
  }
}
```

## 示例 3：missing

```bash
PUT /my-index
{"mappings":{"properties":{"nr":{"type":"integer"},"state":{"type":"keyword"}}}}
```

```bash
POST /my-index/_bulk?refresh
{"index":{}}
{"nr":1,"state":"started"}
{"index":{}}
{"nr":2,"state":"stopped"}
{"index":{}}
{"nr":3,"state":"N/A"}
{"index":{}}
{"nr":4}
```

```bash
POST /my-index/_search?filter_path=aggregations
{"aggs":{"my_top_metrics":{"top_metrics":{"metrics":{"field":"state","missing":"N/A"},"sort":{"nr":"desc"}}}}}
```

`{"nr":4}` 这个文档缺少 `state` 字段值，`missing` 参数将其视为 `"N/A"`。

返回：

```json
{
  "aggregations": {
    "my_top_metrics": {
      "top": [
        {
          "sort": [4],
          "metrics": {
            "state": "N/A"
          }
        }
      ]
    }
  }
}
```

## 示例 4：size

```bash
POST /test/_bulk?refresh
{"index":{}}
{"s":1,"m":3.1415}
{"index":{}}
{"s":2,"m":1.0}
{"index":{}}
{"s":3,"m":2.71828}
```

```bash
POST /test/_search?filter_path=aggregations
{"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"s":"desc"},"size":3}}}}
```

返回：

```json
{
  "aggregations": {
    "tm": {
      "top": [
        { "sort": [3], "metrics": { "m": 2.718280076980591 } },
        { "sort": [2], "metrics": { "m": 1.0 } },
        { "sort": [1], "metrics": { "m": 3.1414999961853027 } }
      ]
    }
  }
}
```

提高 `top_metrics_max_size`：

```bash
PUT /test/_settings
{"top_metrics_max_size":100}
```

## 示例 5：与 terms 聚合一起使用

查找每台服务器最后报告的值：

```bash
PUT /node
{"mappings":{"properties":{"ip":{"type":"ip"},"date":{"type":"date"}}}}
```

```bash
POST /node/_bulk?refresh
{"index":{}}
{"ip":"192.168.0.1","date":"2020-01-01T01:01:01","m":1}
{"index":{}}
{"ip":"192.168.0.1","date":"2020-01-01T02:01:01","m":2}
{"index":{}}
{"ip":"192.168.0.2","date":"2020-01-01T02:01:01","m":3}
```

```bash
POST /node/_search?filter_path=aggregations
{"aggs":{"ip":{"terms":{"field":"ip"},"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"date":"desc"}}}}}}}
```

返回：

```json
{
  "aggregations": {
    "ip": {
      "buckets": [
        {
          "key": "192.168.0.1",
          "doc_count": 2,
          "tm": {
            "top": [
              { "sort": ["2020-01-01T02:01:01.000Z"], "metrics": { "m": 2 } }
            ]
          }
        },
        {
          "key": "192.168.0.2",
          "doc_count": 1,
          "tm": {
            "top": [
              { "sort": ["2020-01-01T02:01:01.000Z"], "metrics": { "m": 3 } }
            ]
          }
        }
      ],
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0
    }
  }
}
```

与 `top_hits` 不同，可以按该指标的结果对 bucket 排序：

```bash
POST /node/_search?filter_path=aggregations
{"aggs":{"ip":{"terms":{"field":"ip","order":{"tm.m":"desc"}},"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"date":"desc"}}}}}}}
```

返回：

```json
{
  "aggregations": {
    "ip": {
      "buckets": [
        {
          "key": "192.168.0.2",
          "doc_count": 1,
          "tm": {
            "top": [
              { "sort": ["2020-01-01T02:01:01.000Z"], "metrics": { "m": 3 } }
            ]
          }
        },
        {
          "key": "192.168.0.1",
          "doc_count": 2,
          "tm": {
            "top": [
              { "sort": ["2020-01-01T02:01:01.000Z"], "metrics": { "m": 2 } }
            ]
          }
        }
      ],
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0
    }
  }
}
```

## 示例 6：混合排序类型

当跨多个索引对具有不同类型的字段排序时，浮点数字段总是与整数字段独立排序。

```bash
POST /test/_bulk?refresh
{"index":{"_index":"test1"}}
{"s":1,"m":3.1415}
{"index":{"_index":"test1"}}
{"s":2,"m":1}
{"index":{"_index":"test2"}}
{"s":3.1,"m":2.71828}
```

```bash
POST /test*/_search?filter_path=aggregations
{"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"s":"asc"}}}}}
```

返回：

```json
{
  "aggregations": {
    "tm": {
      "top": [
        { "sort": [3.0999999046325684], "metrics": { "m": 2.718280076980591 } }
      ]
    }
  }
}
```

可以显式将整数字段转换为浮点类型：

```bash
POST /test*/_search?filter_path=aggregations
{"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"s":{"order":"asc","numeric_type":"double"}}}}}}
```

返回更符合预期：

```json
{
  "aggregations": {
    "tm": {
      "top": [
        { "sort": [1.0], "metrics": { "m": 3.1414999961853027 } }
      ]
    }
  }
}
```

## 示例 7：在管道聚合中使用

`top_metrics` 可用于消费每个桶单个值的管道聚合，例如 `bucket_selector`。要求 `size` 为 `1`，并指定正确路径。

```bash
POST /test*/_search?filter_path=aggregations
{"aggs":{"ip":{"terms":{"field":"ip"},"aggs":{"tm":{"top_metrics":{"metrics":{"field":"m"},"sort":{"s":"desc"},"size":1}},"having_tm":{"bucket_selector":{"buckets_path":{"top_m":"tm[m]"},"script":"params.top_m < 1000"}}}}}}
```

`buckets_path` 使用 `top_metrics` 聚合名称 `tm` 和 metric 关键字 `m`。

## 限制

1. `top_metrics` 比 `top_hits` 更受限，但内存占用更少，通常更快。
2. `sort` 不能用于 `binary`、`flattened`、`ip`、`keyword`、`text` 类型字段。
3. `sort` 只支持单个排序值，并列时胜出的文档未指定。
4. `metrics.field` 支持 `boolean`、`ip`、`keywords`、`numbers`；除 `keywords` 外对应运行时字段也受支持。
5. `metrics.field` 不支持数组值字段，对数组值执行聚合可能返回不一致结果。
6. 默认情况下，如果关键组件缺失，整个文档会被忽略。
7. 文本内容聚合必须使用 `keyword` 字段，或启用 fielddata。
8. `size` 默认 `1`，默认最大 `10`，可通过 `top_metrics_max_size` 提高，但大尺寸会消耗较多内存。
9. 如果 `size > 1`，`top_metrics` 不能作为排序目标。
10. 跨索引混合数值类型排序时，浮点数字段和整数字段会独立排序，可使用 `numeric_type: "double"` 显式转换，但会损失部分精度。
11. 在管道聚合中使用时，`size` 必须为 `1`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-top-metrics.html)
