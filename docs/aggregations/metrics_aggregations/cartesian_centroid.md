# 笛卡尔质心聚合（Cartesian-centroid aggregation）

`cartesian_centroid` 指标聚合从 point 和 shape 字段的所有坐标值计算加权[质心](https://en.wikipedia.org/wiki/Centroid)。

## 示例

```http
PUT /museums
{
  "mappings": {
    "properties": {
      "location": {
        "type": "point"
      }
    }
  }
}
```

```http
POST /museums/_search?size=0
{
  "aggs": {
    "centroid": {
      "cartesian_centroid": {
        "field": "location"
      }
    }
  }
}
```

`cartesian_centroid` 聚合指定用于计算质心的字段，字段必须为 Point 或 Shape 类型。上述聚合计算所有博物馆文档 `location` 字段的质心。响应：

```json
"aggregations": {
  "centroid": {
    "location": {
      "x": 396.6213124593099,
      "y": 5100.982991536458
    },
    "count": 6
  }
}
```

## 作为子聚合组合使用

`cartesian_centroid` 聚合作为其他桶聚合的子聚合使用时更有价值。下例把 `cartesian_centroid` 作为 terms 桶聚合的子聚合，查找每个城市博物馆的中心位置：

```http
POST /museums/_search?size=0
{
  "aggs": {
    "cities": {
      "terms": {"field": "city.keyword"},
      "aggs": {
        "centroid": {
          "cartesian_centroid": {"field": "location"}
        }
      }
    }
  }
}
```

响应：

```json
"aggregations": {
  "cities": {
    "sum_other_doc_count": 0,
    "doc_count_error_upper_bound": 0,
    "buckets": [
      {
        "key": "Amsterdam",
        "doc_count": 3,
        "centroid": {
          "location": {
            "x": 490.9563293457031,
            "y": 5237.16552734375
          },
          "count": 3
        }
      },
      {
        "key": "Paris",
        "doc_count": 2,
        "centroid": {
          "location": {
            "x": 233.16944885253906,
            "y": 4886.0556640625
          },
          "count": 2
        }
      },
      {
        "key": "Antwerp",
        "doc_count": 1,
        "centroid": {
          "location": {
            "x": 440.5199890136719,
            "y": 5122.2900390625
          },
          "count": 1
        }
      }
    ]
  }
}
```

## 对 shape 字段的笛卡尔质心聚合

在 Elastic Stack 中，聚合 `shape` 字段需要 Gold、Platinum 或 Enterprise 许可。

shape 的质心计算比 point 更复杂。包含多个 shape 的聚合桶的质心，是该桶中最高维度 shape 类型的质心。例如桶中包含多边形和线时，线不参与质心计算。每种 shape 类型的质心计算方式不同。通过 circle processor 摄取的 envelope 和 circle 被视为多边形。

| 几何类型 | 质心计算方式 |
|---|---|
| \[Multi\]Point | 所有坐标的等权平均值 |
| \[Multi\]LineString | 各线段质心的加权平均值，权重为线段长度（与坐标同单位） |
| \[Multi\]Polygon | 多边形各三角形质心的加权平均值，三角形由每两个连续顶点与起点构成；洞具有负权重；权重表示三角形面积，以坐标单位的平方计 |
| GeometryCollection | 所有最高维度底层几何的质心；同时含多边形和线/点时忽略线和点；同时含线和点时忽略点 |

### 示例

```http
PUT /places
{
  "mappings": {
    "properties": {
      "geometry": {
        "type": "shape"
      }
    }
  }
}
```

```http
POST /places/_search?size=0
{
  "aggs": {
    "centroid": {
      "cartesian_centroid": {
        "field": "geometry"
      }
    }
  }
}
```

响应：

```json
"aggregations": {
  "centroid": {
    "location": {
      "x": 496.74041748046875,
      "y": 5239.29638671875
    },
    "count": 2
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-cartesian-centroid-aggregation.html)
