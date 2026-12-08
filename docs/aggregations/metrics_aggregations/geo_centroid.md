# 地理质心聚合（Geo-centroid aggregation）

`geo_centroid` 是一种指标聚合，用于根据 `geo` 字段中的所有坐标值计算加权质心。

基础用法中，`geo_centroid` 聚合指定用于计算质心的字段。注意：该字段必须是 **Geopoint** 类型，即 `geo_point`。

该聚合更常见的用法是作为其他桶聚合的子聚合，例如配合 `terms` 聚合计算每个城市博物馆的中心位置。

## 示例：计算所有博物馆位置的质心

创建索引：

```bash
PUT /museums
{
  "mappings": {
    "properties": {
      "location": {
        "type": "geo_point"
      }
    }
  }
}
```

写入数据：

```bash
POST /museums/_bulk?refresh
{"index":{"_id":1}}
{"location":"POINT (4.912350 52.374081)","city":"Amsterdam","name":"NEMO Science Museum"}
{"index":{"_id":2}}
{"location":"POINT (4.901618 52.369219)","city":"Amsterdam","name":"Museum Het Rembrandthuis"}
{"index":{"_id":3}}
{"location":"POINT (4.914722 52.371667)","city":"Amsterdam","name":"Nederlands Scheepvaartmuseum"}
{"index":{"_id":4}}
{"location":"POINT (4.405200 51.222900)","city":"Antwerp","name":"Letterenhuis"}
{"index":{"_id":5}}
{"location":"POINT (2.336389 48.861111)","city":"Paris","name":"Musée du Louvre"}
{"index":{"_id":6}}
{"location":"POINT (2.327000 48.860000)","city":"Paris","name":"Musée d'Orsay"}
```

聚合查询：

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "centroid": {
      "geo_centroid": {
        "field": "location"
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "centroid": {
      "location": {
        "lat": 51.00982965203002,
        "lon": 3.9662131341174245
      },
      "count": 6
    }
  }
}
```

## 示例：作为 terms 桶聚合的子聚合

查找每个城市中博物馆的中心位置：

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "cities": {
      "terms": {
        "field": "city.keyword"
      },
      "aggs": {
        "centroid": {
          "geo_centroid": {
            "field": "location"
          }
        }
      }
    }
  }
}
```

响应：

```json
{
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
              "lat": 52.371655656024814,
              "lon": 4.909563297405839
            },
            "count": 3
          }
        },
        {
          "key": "Paris",
          "doc_count": 2,
          "centroid": {
            "location": {
              "lat": 48.86055548675358,
              "lon": 2.3316944623366
            },
            "count": 2
          }
        },
        {
          "key": "Antwerp",
          "doc_count": 1,
          "centroid": {
            "location": {
              "lat": 51.22289997059852,
              "lon": 4.40519998781383
            },
            "count": 1
          }
        }
      ]
    }
  }
}
```

## geo_shape 字段上的质心聚合

对 `geo_shape` 字段而言，质心计算比对点更复杂。

一个聚合桶中包含形状时，该桶的质心是桶中**最高维度形状类型**的质心。例如，如果一个桶中同时包含 polygon 和 line，则 line 不参与质心计算。通过 Circle ingest processor 摄入的 envelopes 和 circles 会被视为 polygon。

加权质心计算方式：

| 几何类型 | 质心计算方式 |
|:--|:--|
| `[Multi]Point` | 所有坐标的等权平均。 |
| `[Multi]LineString` | 每个线段质心的加权平均，权重为线段长度（单位为度）。 |
| `[Multi]Polygon` | 多边形中所有三角形质心的加权平均；三角形由每两个连续顶点与起始点构成。洞的权重为负。权重为三角形面积（单位为 `deg^2`）。 |
| `GeometryCollection` | 取所有底层几何中最高维度几何的质心。如果同时有 Polygon、Line 和 / 或 Point，则忽略 Line 和 / 或 Point；如果同时有 Line 和 Point，则忽略 Point。 |

创建索引：

```bash
PUT /places
{
  "mappings": {
    "properties": {
      "geometry": {
        "type": "geo_shape"
      }
    }
  }
}
```

写入数据：

```bash
POST /places/_bulk?refresh
{"index":{"_id":1}}
{"name":"NEMO Science Museum","geometry":"POINT(4.912350 52.374081)"}
{"index":{"_id":2}}
{"name":"Sportpark De Weeren","geometry":{"type":"Polygon","coordinates":[[[4.965305328369141,52.39347642069457],[4.966979026794433,52.391721758934835],[4.969425201416015,52.39238958618537],[4.967944622039794,52.39420969150824],[4.965305328369141,52.39347642069457]]]}}
```

聚合查询：

```bash
POST /places/_search?size=0
{
  "aggs": {
    "centroid": {
      "geo_centroid": {
        "field": "geometry"
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "centroid": {
      "location": {
        "lat": 52.39296147599816,
        "lon": 4.967404240742326
      },
      "count": 2
    }
  }
}
```

## 使用 geo_centroid 作为 geohash_grid 的子聚合

`geohash_grid` 聚合把**文档**放入桶中，而不是把单个地理点放入桶中。

如果一个文档的 `geo_point` 字段包含多个值，该文档可能被分配到多个桶中，即使其中某些地理点位于桶边界之外。

如果同时使用 `geo_centroid` 子聚合，则每个质心会使用该桶中的所有地理点计算，包括桶边界之外的点。因此，计算出的质心可能落在桶边界之外。

## 参数

- `field`

  （必需，字符串）用于计算质心的字段，必须是 `geo_point` 或 `geo_shape` 类型，例如 `location`、`geometry`。

## 返回值

| 返回字段 | 说明 |
|:--|:--|
| `location.lat` | 质心纬度 |
| `location.lon` | 质心经度 |
| `count` | 参与质心计算的数量 |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-geocentroid-aggregation.html)
