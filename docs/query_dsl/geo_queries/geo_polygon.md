# Geo-polygon 查询（Geo-polygon query）

:::::warning 警告
`geo_polygon` 查询自 **7.12** 起已弃用。

对于使用 GeoJSON 或 Well-Known Text（WKT）定义的多边形，请改用 [Geoshape 查询](./geo_shape)。
:::::

`geo_polygon` 查询返回只落在由点组成的多边形内的命中结果。

## 示例

以下请求使用 `bool` 查询，`must.match_all` 匹配所有文档，`filter.geo_polygon` 按多边形过滤：

```bash
GET /_search
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_polygon": {
          "person.location": {
            "points": [
              { "lat": 40, "lon": -70 },
              { "lat": 30, "lon": -80 },
              { "lat": 20, "lon": -90 }
            ]
          }
        }
      }
    }
  }
}
```

## 查询选项

| 选项 | 说明 |
|---|---|
| `_name` | 可选名称字段，用于标识该过滤器。 |
| `validation_method` | 设为 `IGNORE_MALFORMED` 接受经纬度无效的地理点；设为 `COERCE` 尝试推断正确的经纬度；默认 `STRICT`。 |

## 可接受格式

### lat/lon 数组

格式为 `[lon, lat]`，顺序符合 GeoJSON（先经度、后纬度）：

```bash
GET /_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_polygon": {
          "person.location": {
            "points": [
              [-70, 40],
              [-80, 30],
              [-90, 20]
            ]
          }
        }
      }
    }
  }
}
```

### lat/lon 字符串

格式为 `lat,lon`：

```bash
GET /_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_polygon": {
          "person.location": {
            "points": [
              "40, -70",
              "30, -80",
              "20, -90"
            ]
          }
        }
      }
    }
  }
}
```

### Geohash

```bash
GET /_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_polygon": {
          "person.location": {
            "points": [
              "drn5x1g8cu2y",
              "30, -80",
              "20, -90"
            ]
          }
        }
      }
    }
  }
}
```

## 关于 points 与多个多边形

`points` 是用于定义多边形顶点的数组，示例均为单个 `points` 数组。此查询要求相关字段必须设置为 `geo_point` 类型。

如果需要 GeoJSON 或 WKT 定义的 polygon / multi-polygon，官方建议使用 Geoshape 查询。

## ignore_unmapped

- `true`：字段未映射时忽略该字段，查询不匹配任何文档；适用于多个索引映射不同的场景。
- `false`（默认）：字段未映射时查询抛出异常。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-geo-polygon-query.html)
