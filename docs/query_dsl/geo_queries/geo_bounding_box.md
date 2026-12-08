# Geo-bounding box 查询（Geo-bounding box query）

`geo_bounding_box` 查询用于匹配与边界框（bounding box）相交的 `geo_point` 和 `geo_shape` 值。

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

要定义边界框，需要提供两个对角角的地理点值：

```bash
GET my_locations/_search
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top_left": {
              "lat": 40.73,
              "lon": -74.1
            },
            "bottom_right": {
              "lat": 40.01,
              "lon": -71.12
            }
          }
        }
      }
    }
  }
}
```

### 用同一个过滤器匹配 geo_shape

```bash
GET my_geoshapes/_search
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top_left": { "lat": 40.73, "lon": -74.1 },
            "bottom_right": { "lat": 40.01, "lon": -71.12 }
          }
        }
      }
    }
  }
}
```

### 同时匹配 geo_point 和 geo_shape

可同时搜索两个索引：

```bash
GET my_locations,my_geoshapes/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top_left": { "lat": 40.73, "lon": -74.1 },
            "bottom_right": { "lat": 40.01, "lon": -71.12 }
          }
        }
      }
    }
  }
}
```

## 查询选项

| 参数 | 说明 |
|---|---|
| `_name` | 可选名称字段，用于标识该过滤器。 |
| `validation_method` | 设为 `IGNORE_MALFORMED` 可接受纬度或经度无效的地理点；设为 `COERCE` 还会尝试推断正确的纬度或经度；默认 `STRICT`。 |
| `ignore_unmapped` | 设为 `true` 时忽略未映射字段，该查询不会匹配任何文档；适用于查询可能具有不同映射的多个索引。默认 `false`，字段未映射时抛出异常。 |

## 可接受的格式

与 `geo_point` 类型一样，`geo_bounding_box` 过滤器接受多种地理点表示方式。

### lat/lon 属性

```bash
GET my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top_left": { "lat": 40.73, "lon": -74.1 },
            "bottom_right": { "lat": 40.01, "lon": -71.12 }
          }
        }
      }
    }
  }
}
```

### lat/lon 数组

格式为 `[lon, lat]`，顺序符合 GeoJSON：

```bash
GET my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top_left": [ -74.1, 40.73 ],
            "bottom_right": [ -71.12, 40.01 ]
          }
        }
      }
    }
  }
}
```

### WKT 字符串

```bash
GET my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top_left": "POINT (-74.1 40.73)",
            "bottom_right": "POINT (-71.12 40.01)"
          }
        }
      }
    }
  }
}
```

### WKT 边界框

```bash
GET my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "wkt": "BBOX (-74.1, -71.12, 40.73, 40.01)"
          }
        }
      }
    }
  }
}
```

### Geohash

```bash
GET my_locations/_search
{
  "query": {
    "geo_bounding_box": {
      "pin.location": {
        "top_left": "dr5r9ydj2y73",
        "bottom_right": "drj7teegpus6"
      }
    }
  }
}
```

使用 geohash 指定边界框边缘时，geohash 被视为矩形：`top_left` 对应其左上角，`bottom_right` 对应右下角。要在两个角使用同一个 geohash 以匹配整个 geohash 区域：

```bash
GET my_locations/_search
{
  "query": {
    "geo_bounding_box": {
      "pin.location": {
        "top_left": "dr",
        "bottom_right": "dr"
      }
    }
  }
}
```

geohash `dr` 会生成左上角 `45.0,-78.75`、右下角 `39.375,-67.5` 的边界框。

## 顶点设置

边界框顶点可通过以下方式设置：

- `top_left` 和 `bottom_right`
- `top_right` 和 `bottom_left`
- 或分别使用 `top`、`left`、`bottom`、`right`

```bash
GET my_locations/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_bounding_box": {
          "pin.location": {
            "top": 40.73,
            "left": -74.1,
            "bottom": 40.01,
            "right": -71.12
          }
        }
      }
    }
  }
}
```

## 单文档多个位置

该过滤器可以处理每个文档中的多个位置/点，只要其中一个位置匹配，文档就会包含在结果中。

## 精度说明

Geopoint 精度有限，索引时总是向下取整。查询时：

- 边界框的上边界会向下取整；
- 下边界会向上取整。

因此：

- 靠近下边界（`bottom`、`left`）的点可能因舍入误差不被纳入；
- 靠近上边界（`top`、`right`）的点即使略微在边界外也可能被选中。

舍入误差：纬度小于 `4.20e-8` 度，经度小于 `8.39e-8` 度，即使在赤道换算误差也小于 1 厘米。

Geoshape 同样精度有限：位于 `bottom`、`left` 边缘的几何边可能不匹配，略超出 `top`、`right` 边缘的几何边仍可能匹配。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-geo-bounding-box-query.html)
