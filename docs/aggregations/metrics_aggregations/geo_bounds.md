# 地理边界聚合（Geo-bounds aggregation）

`geo_bounds` 是一种指标聚合，用于计算包含某个 `geo_point` 或 `geo_shape` 字段所有值的**地理边界框**。

该示例演示如何计算 `name` 匹配 `musée` 的所有文档中 `location` 字段的边界框。Geo Bounds 聚合也支持 `geo_shape` 字段。

## 参数

- `field`

  （必需，字符串）用于获取边界的字段，必须是 `geo_point` 或 `geo_shape` 类型。

- `wrap_longitude`

  （可选，布尔值）指定边界框是否允许跨越国际日期变更线，默认值为 `true`。如果设置为 `true`，边界框可以跨越国际日期变更线，并可能返回 `top_left` 经度大于右上经度的边界。

通常，地理边界框的右上角经度会大于左下角经度。但是，当区域跨越 180° 经线时，左下角经度可能大于右上角经度。参阅 Open Geospatial Consortium 的 [Geographic bounding box](http://docs.opengeospatial.org/is/12-063r5/12-063r5.html#30)。

## 示例：geo_point 字段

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
{"location":"POINT (4.912350 52.374081)","name":"NEMO Science Museum"}
{"index":{"_id":2}}
{"location":"POINT (4.901618 52.369219)","name":"Museum Het Rembrandthuis"}
{"index":{"_id":3}}
{"location":"POINT (4.914722 52.371667)","name":"Nederlands Scheepvaartmuseum"}
{"index":{"_id":4}}
{"location":"POINT (4.405200 51.222900)","name":"Letterenhuis"}
{"index":{"_id":5}}
{"location":"POINT (2.336389 48.861111)","name":"Musée du Louvre"}
{"index":{"_id":6}}
{"location":"POINT (2.327000 48.860000)","name":"Musée d'Orsay"}
```

聚合查询：

```bash
POST /museums/_search?size=0
{
  "query": {
    "match": {
      "name": "musée"
    }
  },
  "aggs": {
    "viewport": {
      "geo_bounds": {
        "field": "location",
        "wrap_longitude": true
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
    "viewport": {
      "bounds": {
        "top_left": {
          "lat": 48.86111099738628,
          "lon": 2.3269999679178
        },
        "bottom_right": {
          "lat": 48.85999997612089,
          "lon": 2.3363889567553997
        }
      }
    }
  }
}
```

## 示例：geo_shape 字段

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
    "viewport": {
      "geo_bounds": {
        "field": "geometry"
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
    "viewport": {
      "bounds": {
        "top_left": {
          "lat": 52.39420966710895,
          "lon": 4.912349972873926
        },
        "bottom_right": {
          "lat": 52.374080987647176,
          "lon": 4.969425117596984
        }
      }
    }
  }
}
```

如果 `wrap_longitude` 设置为 `true`，边界框可以跨越国际日期变更线，并返回 `top_left` 经度大于右上经度的边界。

## 返回值

`geo_bounds` 聚合返回结构如下：

```text
aggregations.<聚合名称>.bounds.top_left.lat
aggregations.<聚合名称>.bounds.top_left.lon
aggregations.<聚合名称>.bounds.bottom_right.lat
aggregations.<聚合名称>.bounds.bottom_right.lon
```

- `bounds`：包含所有匹配文档地理值的边界框。
- `top_left`：边界框左上角坐标。
- `bottom_right`：边界框右下角坐标。
- `lat`：纬度。
- `lon`：经度。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-geobounds-aggregation.html)
