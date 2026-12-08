# Geo-distance 查询（Geo-distance query）

`geo_distance` 查询用于匹配位于指定地理点给定距离范围内的 `geo_point` 和 `geo_shape` 值。

## 示例

假设已索引以下文档。

### geo_point 映射与文档

```bash
PUT /my_locations
{
  "mappings": {
    "properties": {
      "pin": {
        "properties": {
          "location": {
            "type": "geo_point"
          }
        }
      }
    }
  }
}

PUT /my_locations/_doc/1
{
  "pin": {
    "location": {
      "lat": 40.12,
      "lon": -71.34
    }
  }
}
```

### geo_shape 映射与文档

```bash
PUT /my_geoshapes
{
  "mappings": {
    "properties": {
      "pin": {
        "properties": {
          "location": {
            "type": "geo_shape"
          }
        }
      }
    }
  }
}

PUT /my_geoshapes/_doc/1
{
  "pin": {
    "location": {
      "type" : "polygon",
      "coordinates" : [[[13.0 ,51.5], [15.0, 51.5], [15.0, 54.0], [13.0, 54.0], [13.0 ,51.5]]]
    }
  }
}
```

### 匹配 geo_point

```bash
GET /my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "200km",
          "pin.location": {
            "lat": 40,
            "lon": -70
          }
        }
      }
    }
  }
}
```

### 匹配 geo_shape

```bash
GET my_geoshapes/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "200km",
          "pin.location": { "lat": 40, "lon": -70 }
        }
      }
    }
  }
}
```

### 同时匹配两类字段

```bash
GET my_locations,my_geoshapes/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "200km",
          "pin.location": { "lat": 40, "lon": -70 }
        }
      }
    }
  }
}
```

## 可接受格式

### lat/lon 属性

```bash
GET /my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "12km",
          "pin.location": { "lat": 40, "lon": -70 }
        }
      }
    }
  }
}
```

### lat/lon 数组

格式为 `[lon, lat]`，符合 GeoJSON：

```bash
GET /my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "12km",
          "pin.location": [ -70, 40 ]
        }
      }
    }
  }
}
```

### WKT 字符串

```bash
GET /my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "12km",
          "pin.location": "POINT (-70 40)"
        }
      }
    }
  }
}
```

### Geohash

```bash
GET /my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_distance": {
          "distance": "12km",
          "pin.location": "drm3btev3e86"
        }
      }
    }
  }
}
```

## 选项

| 选项 | 说明 |
|---|---|
| `distance` | 以指定位置为圆心的半径，落入圆内的点视为匹配。可使用多种距离单位。 |
| `distance_type` | 距离计算方式：`arc`（默认）或 `plane`。`plane` 更快，但长距离或接近极点时不准确。 |
| `_name` | 可选名称字段，用于标识查询。 |
| `validation_method` | 设为 `IGNORE_MALFORMED` 接受无效经纬度；`COERCE` 尝试推断正确坐标；默认 `STRICT`。 |
| `ignore_unmapped` | 设为 `true` 时忽略未映射字段且不匹配任何文档；默认 `false`，未映射时抛出异常。 |

## 单文档多个位置

`geo_distance` 过滤器可处理每个文档中的多个位置/点，只要其中一个匹配，文档就会包含在结果中。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-geo-distance-query.html)
