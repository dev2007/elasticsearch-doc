# Rank feature 查询（Rank feature query）

`rank_feature` 查询根据 `rank_feature` 或 `rank_features` 字段的数值提升文档的相关性评分。

它通常用在 `bool` 查询的 `should` 子句中，使其相关性评分与 `bool` 查询中的其他评分相加。

对于 `positive_score_impact` 设为 `false` 的字段，官方文档建议参与查询的每个文档都拥有该字段的值。否则，`should` 子句中的 `rank_feature` 查询不会为缺少该值的文档增加任何分数，却会为含有该特征的文档增加提升，这与负向特征期望的行为恰好相反。

与 `function_score` 及其他改变相关性评分的方式不同，当 `track_total_hits` **不为** `true` 时，`rank_feature` 查询可以高效地跳过不具备竞争力的命中，从而显著提升查询速度。

## 示例

### 索引设置

要使用 `rank_feature` 查询，索引中必须包含 `rank_feature` 或 `rank_features` 字段映射：

- `pagerank`：`rank_feature` 字段，衡量网站的重要性。
- `url_length`：`rank_feature` 字段，包含网站 URL 的长度。示例中通过 `"positive_score_impact": false` 表明长 URL 与相关性负相关。
- `topics`：`rank_features` 字段，包含一个主题列表以及每个文档与各主题关联程度的度量。

```bash
PUT /test
{
  "mappings": {
    "properties": {
      "pagerank": {
        "type": "rank_feature"
      },
      "url_length": {
        "type": "rank_feature",
        "positive_score_impact": false
      },
      "topics": {
        "type": "rank_features"
      }
    }
  }
}
```

### 索引若干文档

```bash
PUT /test/_doc/1?refresh
{
  "url": "https://en.wikipedia.org/wiki/2016_Summer_Olympics",
  "content": "Rio 2016",
  "pagerank": 50.3,
  "url_length": 42,
  "topics": {
    "sports": 50,
    "brazil": 30
  }
}
```

```bash
PUT /test/_doc/2?refresh
{
  "url": "https://en.wikipedia.org/wiki/2016_Brazilian_Grand_Prix",
  "content": "Formula One motor race held on 13 November 2016",
  "pagerank": 50.3,
  "url_length": 47,
  "topics": {
    "sports": 35,
    "formula one": 65,
    "brazil": 20
  }
}
```

```bash
PUT /test/_doc/3?refresh
{
  "url": "https://en.wikipedia.org/wiki/Deadpool_(film)",
  "content": "Deadpool is a 2016 American superhero film",
  "pagerank": 50.3,
  "url_length": 37,
  "topics": {
    "movies": 60,
    "super hero": 65
  }
}
```

### 查询示例

下面的查询搜索 `2016`，并根据 `pagerank`、`url_length` 和 `sports` 主题提升相关性评分。

```bash
GET /test/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "content": "2016"
          }
        }
      ],
      "should": [
        {
          "rank_feature": {
            "field": "pagerank"
          }
        },
        {
          "rank_feature": {
            "field": "url_length",
            "boost": 0.1
          }
        },
        {
          "rank_feature": {
            "field": "topics.sports",
            "boost": 0.4
          }
        }
      ]
    }
  }
}
```

### 显式指定 pivot 的饱和函数示例

```bash
GET /test/_search
{
  "query": {
    "rank_feature": {
      "field": "pagerank",
      "saturation": {
        "pivot": 8
      }
    }
  }
}
```

### 使用默认 pivot 的饱和函数示例

```bash
GET /test/_search
{
  "query": {
    "rank_feature": {
      "field": "pagerank",
      "saturation": {}
    }
  }
}
```

### 对数函数示例

```bash
GET /test/_search
{
  "query": {
    "rank_feature": {
      "field": "pagerank",
      "log": {
        "scaling_factor": 4
      }
    }
  }
}
```

### Sigmoid 函数示例

```bash
GET /test/_search
{
  "query": {
    "rank_feature": {
      "field": "pagerank",
      "sigmoid": {
        "pivot": 7,
        "exponent": 0.6
      }
    }
  }
}
```

### 线性函数示例

```bash
GET /test/_search
{
  "query": {
    "rank_feature": {
      "field": "pagerank",
      "linear": {}
    }
  }
}
```

## `rank_feature` 的顶层参数

- `field`

  （必需，字符串）用于提升相关性评分的 `rank_feature` 或 `rank_features` 字段。

- `boost`

  （可选，浮点数）用于降低或提高相关性评分的浮点数，默认为 `1.0`。提升值以 `1.0` 为基准：`0` 到 `1.0` 之间会降低相关性评分，大于 `1.0` 会提高评分。

- `saturation`

  （可选，函数对象）饱和函数，根据 rank feature `field` 的值提升相关性评分。如果未提供任何函数，则这是默认函数。`saturation`、`log`、`sigmoid` 和 `linear` 只能提供其中一个。

- `log`

  （可选，函数对象）对数函数，根据 rank feature `field` 的值提升相关性评分。`saturation`、`log`、`sigmoid` 和 `linear` 只能提供其中一个。

- `sigmoid`

  （可选，函数对象）Sigmoid 函数，根据 rank feature `field` 的值提升相关性评分。`saturation`、`log`、`sigmoid` 和 `linear` 只能提供其中一个。

- `linear`

  （可选，函数对象）线性函数，根据 rank feature `field` 的值提升相关性评分。`saturation`、`log`、`sigmoid` 和 `linear` 只能提供其中一个。

## 函数及其公式

如果未提供任何函数，`rank_feature` 默认使用 `saturation`。如果不知道从哪个函数开始，官方文档建议使用 `saturation`。

### `saturation`

- 参数：`pivot`
- 正向影响公式：`S / (S + pivot)`
- 负向影响公式：`pivot / (S + pivot)`
- 评分范围始终为 `(0,1)`。

`pivot` 是可配置的，当 `S` 小于 pivot 时结果小于 `0.5`，否则大于 `0.5`。如果未提供 `pivot`，Elasticsearch 会计算一个默认值，约等于索引中所有 rank feature 值的几何平均数。如果还没有训练出一个合适的 pivot 值，官方文档建议使用这个默认值。

### `log`

- 参数：`scaling_factor`
- 公式：`log(scaling_factor + S)`
- 评分无上界。

该函数只支持正向影响评分的 rank feature。

### `sigmoid`

- 参数：`pivot`、`exponent`（必须为正数）
- 公式：`S^exp / (S^exp + pivot^exp)`
- 评分范围为 `(0,1)`。

`pivot` 是使评分为 `0.5` 的 `S` 值。`exponent` 必须为正数，通常在 `[0.5, 1]` 之间。理想值应通过训练得到；如果没有训练，官方文档建议使用 `saturation`。

### `linear`

- 无参数。
- 评分等于 `S` 的索引值。

如果 `positive_score_impact` 为 `true`，索引值等于 `S`，经过舍入只保留 9 个有效位；如果为 `false`，索引值等于 `1/S`，同样舍入只保留 9 个有效位。

## 注意事项

- `rank_feature` 需与映射为 `rank_feature` 或 `rank_features` 的字段一起使用。
- 通常在 `bool` 查询的 `should` 子句中使用 `rank_feature`。
- 当 `positive_score_impact` 为 `false` 时，建议参与查询的每个文档都拥有该字段的值。
- 在 `should` 子句中，缺少字段值的文档不会获得预期的负向特征提升行为。
- 当 `track_total_hits` 不为 `true` 时，`rank_feature` 可以跳过不具备竞争力的命中。
- `saturation`、`log`、`sigmoid` 和 `linear` 只能提供其中一个。
- 默认函数为 `saturation`。
- 如果未提供 `saturation.pivot`，Elasticsearch 使用索引中所有 rank feature 值的近似几何平均数。
- `log` 只支持正向影响评分。
- `sigmoid.exponent` 必须为正数，通常在 `[0.5, 1]` 之间，建议通过训练得到。
- `linear` 的值经过舍入只保留 9 个有效位。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-rank-feature-query.html)
