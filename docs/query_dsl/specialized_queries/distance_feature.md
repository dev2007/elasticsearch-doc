# Distance feature 查询（Distance feature query）

`distance_feature` 查询提升更接近给定原点日期或位置的文档的相关性评分。例如，可以用该查询为更接近某个日期或地点的文档赋予更高权重。

可以用 `distance_feature` 查询查找距离某个位置最近的邻居，也可以把它放在 `bool` 搜索的 `should` 子句中，为 `bool` 查询的评分追加提升后的相关性分数。

## 示例

### 索引设置

要使用 `distance_feature` 查询，索引中必须包含 `date`、`date_nanos` 或 `geo_point` 类型的字段。

下面的示例演示如何为该查询设置索引。

1. 创建 `items` 索引，字段映射如下：

   - `name`，keyword 字段
   - `production_date`，date 字段
   - `location`，geo_point 字段

```bash
PUT /items
{
  "mappings": {
    "properties": {
      "name": {
        "type": "keyword"
      },
      "production_date": {
        "type": "date"
      },
      "location": {
        "type": "geo_point"
      }
    }
  }
}
```

2. 向该索引写入若干文档。

```bash
PUT /items/_doc/1?refresh
{
  "name" : "chocolate",
  "production_date": "2018-02-01",
  "location": [-71.34, 41.12]
}

PUT /items/_doc/2?refresh
{
  "name" : "chocolate",
  "production_date": "2018-01-01",
  "location": [-71.3, 41.15]
}

PUT /items/_doc/3?refresh
{
  "name" : "chocolate",
  "production_date": "2017-12-01",
  "location": [-71.3, 41.12]
}
```

### 基于日期提升文档评分

下面的 bool 搜索返回 `name` 值为 `chocolate` 的文档，同时使用 `distance_feature` 查询提升 `production_date` 更接近 `now` 的文档的相关性评分。

```bash
GET /items/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "name": "chocolate"
        }
      },
      "should": {
        "distance_feature": {
          "field": "production_date",
          "pivot": "7d",
          "origin": "now"
        }
      }
    }
  }
}
```

### 基于位置提升文档评分

下面的 bool 搜索返回 `name` 值为 `chocolate` 的文档，同时使用 `distance_feature` 查询提升 `location` 更接近 `[-71.3, 41.15]` 的文档的相关性评分。

```bash
GET /items/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "name": "chocolate"
        }
      },
      "should": {
        "distance_feature": {
          "field": "location",
          "pivot": "1000m",
          "origin": [
            -71.3,
            41.15
          ]
        }
      }
    }
  }
}
```

## `distance_feature` 的顶层参数

- `field`

  （必需，字符串）用于计算距离的字段名。该字段必须满足以下条件：是 `date`、`date_nanos` 或 `geo_point` 字段；映射参数 `index` 的值为 `true`（默认）；映射参数 `doc_values` 的值为 `true`（默认）。

- `origin`

  （必需，字符串）用于计算距离的原点日期或点。如果 `field` 是 `date` 或 `date_nanos` 字段，则 `origin` 必须是日期，支持日期数学表达式（如 `now-1h`）。如果 `field` 是 `geo_point` 字段，则 `origin` 必须是地理点。

- `pivot`

  （必需，时间单位或距离单位）距离原点多远时相关性评分获得提升值的一半。如果 `field` 是 `date` 或 `date_nanos` 字段，则 `pivot` 必须是时间单位（如 `1h` 或 `10d`）；如果 `field` 是 `geo_point` 字段，则 `pivot` 必须是距离单位（如 `1km` 或 `12m`）。

- `boost`

  （可选，浮点数）用于乘以匹配文档相关性评分的浮点数。该值不能为负数，默认为 `1.0`。

## `distance_feature` 查询如何计算相关性评分

`distance_feature` 查询动态计算原点值与文档字段值之间的距离，并把该距离作为提升更近文档相关性评分的一个特征。

`distance_feature` 查询按如下公式计算文档的相关性评分：

```text
relevance score = boost * pivot / (pivot + distance)
```

其中 distance 是原点值与文档字段值之间的绝对差值。

## 跳过不具备竞争力的命中

与 `function_score` 查询或其他改变相关性评分的方式不同，当 `track_total_hits` 参数不为 `true` 时，`distance_feature` 查询可以高效地跳过不具备竞争力的命中。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-distance-feature-query.html)
