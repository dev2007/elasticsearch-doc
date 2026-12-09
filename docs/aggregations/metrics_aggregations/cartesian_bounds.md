# 笛卡尔边界聚合（Cartesian-bounds aggregation）

`cartesian_bounds` 指标聚合计算包含 [Point](/mapping/field_data_types/point) 或 [Shape](/mapping/field_data_types/shape) 字段所有值的空间包围盒。

## 示例

创建包含 `point` 字段的索引：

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

写入示例数据：

```http
POST /museums/_bulk?refresh
{"index":{"_id":1}}
{"location": "POINT (491.2350 5237.4081)", "city": "Amsterdam", "name": "NEMO Science Museum"}
{"index":{"_id":2}}
{"location": "POINT (490.1618 5236.9219)", "city": "Amsterdam", "name": "Museum Het Rembrandthuis"}
{"index":{"_id":3}}
{"location": "POINT (491.4722 5237.1667)", "city": "Amsterdam", "name": "Nederlands Scheepvaartmuseum"}
{"index":{"_id":4}}
{"location": "POINT (440.5200 5122.2900)", "city": "Antwerp", "name": "Letterenhuis"}
{"index":{"_id":5}}
{"location": "POINT (233.6389 4886.1111)", "city": "Paris", "name": "Musée du Louvre"}
{"index":{"_id":6}}
{"location": "POINT (232.7000 4886.0000)", "city": "Paris", "name": "Musée d'Orsay"}
```

执行聚合：

```http
POST /museums/_search?size=0
{
  "query": {
    "match": {"name": "musée"}
  },
  "aggs": {
    "viewport": {
      "cartesian_bounds": {
        "field": "location"
      }
    }
  }
}
```

`cartesian_bounds` 聚合指定用于获取边界的字段，字段必须为 Point 或 Shape 类型。

> **注意**：与 geo_bounds 聚合不同，这里没有 `wrap_longitude` 选项。因为笛卡尔空间是欧氏空间，不会环绕自身，所以边界的最小 x 值始终小于等于最大 x 值。

上述聚合计算 `name` 匹配 `"musée"` 的所有文档的 `location` 字段包围盒。响应：

```json
"aggregations": {
  "viewport": {
    "bounds": {
      "top_left": {
        "x": 232.6999969482422,
        "y": 4886.111328125
      },
      "bottom_right": {
        "x": 233.63890075683594,
        "y": 4886.0
      }
    }
  }
}
```

## 对 shape 字段的笛卡尔边界聚合

笛卡尔边界聚合同样支持 `shape` 字段：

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
    "viewport": {
      "cartesian_bounds": {
        "field": "geometry"
      }
    }
  }
}
```

响应：

```json
"aggregations": {
  "viewport": {
    "bounds": {
      "top_left": {
        "x": 491.2349853515625,
        "y": 5239.4208984375
      },
      "bottom_right": {
        "x": 496.9425048828125,
        "y": 5237.408203125
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-cartesian-bounds-aggregation.html)
