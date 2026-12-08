# 地理瓦片网格聚合（Geotile grid aggregation）

`geotile_grid` 是一种多桶聚合，用于将 `geo_point` 和 `geo_shape` 值分组到代表网格的桶中。生成的网格可以是稀疏的，只包含具有匹配数据的单元格。每个单元格对应一个地图瓦片（map tile），许多在线地图网站都使用这种瓦片。

每个单元格使用 `"{zoom}/{x}/{y}"` 格式标记，其中 `zoom` 等于用户指定的 `precision`。

- 高精度 key 的 `x` 和 `y` 范围更大，表示覆盖较小区域的瓦片。
- 低精度 key 的 `x` 和 `y` 范围更小，表示覆盖较大区域的瓦片。

有关 `precision`（zoom）如何对应地面尺寸，请参阅 OpenStreetMap 的 [zoom level 文档](https://wiki.openstreetmap.org/wiki/Zoom_levels)。

此聚合的 `precision` 范围为 `0` 到 `29`，包含边界值。

最高精度 `29` 的 geotile 生成的单元格覆盖面积小于 `10cm x 10cm` 的陆地范围，因此高精度请求在内存和结果大小方面都可能非常昂贵。建议先通过将聚合过滤到较小的地理区域，再请求较高细节级别。

只能对显式映射为 `geo_point` 或 `geo_shape` 的字段使用 `geotile_grid`。如果 `geo_point` 字段包含数组，`geotile_grid` 会聚合所有数组值。

## 简单的低精度请求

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

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "large-grid": {
      "geotile_grid": {
        "field": "location",
        "precision": 8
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
    "large-grid": {
      "buckets": [
        {
          "key": "8/131/84",
          "doc_count": 3
        },
        {
          "key": "8/129/88",
          "doc_count": 2
        },
        {
          "key": "8/131/85",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 高精度请求

当请求详细桶（通常用于显示“放大”的地图）时，应应用类似 `geo_bounding_box` 的过滤器来缩小目标区域，否则可能会创建并返回数百万个桶。

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "zoomed-in": {
      "filter": {
        "geo_bounding_box": {
          "location": {
            "top_left": "POINT (4.9 52.4)",
            "bottom_right": "POINT (5.0 52.3)"
          }
        }
      },
      "aggregations": {
        "zoom1": {
          "geotile_grid": {
            "field": "location",
            "precision": 22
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
  ...
  "aggregations": {
    "zoomed-in": {
      "doc_count": 3,
      "zoom1": {
        "buckets": [
          {
            "key": "22/2154412/1378379",
            "doc_count": 1
          },
          {
            "key": "22/2154385/1378332",
            "doc_count": 1
          },
          {
            "key": "22/2154259/1378425",
            "doc_count": 1
          }
        ]
      }
    }
  }
}
```

## 带额外边界框过滤的请求

`geotile_grid` 聚合支持可选的 `bounds` 参数，用于将考虑的单元格限制为与提供的边界相交的单元格。

`bounds` 参数接受与 `geo_bounding_box` 查询相同的边界框格式。该边界框可以单独使用，也可以与用于在聚合前过滤点的额外 `geo_bounding_box` 查询一起使用。它是一个独立的边界框，可以与聚合上下文中定义的任何其他 `geo_bounding_box` 查询相交、相等或不相交。

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "tiles-in-bounds": {
      "geotile_grid": {
        "field": "location",
        "precision": 22,
        "bounds": {
          "top_left": "POINT (4.9 52.4)",
          "bottom_right": "POINT (5.0 52.3)"
        }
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
    "tiles-in-bounds": {
      "buckets": [
        {
          "key": "22/2154412/1378379",
          "doc_count": 1
        },
        {
          "key": "22/2154385/1378332",
          "doc_count": 1
        },
        {
          "key": "22/2154259/1378425",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 聚合 geo_shape 字段

对 `geo_shape` 字段进行聚合的方式几乎与点相同，但有一个区别：单个形状可能被计入多个瓦片。如果形状的任意部分与某个瓦片相交，该形状就会对该瓦片的匹配值计数产生贡献。

## 选项

- `field`

  （必需，字符串）包含已索引 geo-point 或 geo-shape 值的字段。必须显式映射为 `geo_point` 或 `geo_shape` 字段。如果字段包含数组，`geotile_grid` 会聚合所有数组值。

- `precision`

  （可选，整数）用于定义结果中单元格 / 桶 key 的整数 zoom。默认值为 `7`。`0` 到 `29` 之外的值会被拒绝。

- `bounds`

  （可选，对象）用于过滤每个桶中 geo-point 或 geo-shape 的边界框。接受与 `geo_bounding_box` 查询相同的边界框格式。

- `size`

  （可选，整数）返回的最大桶数量。默认值为 `10000`。当结果被截断时，桶会按其包含的文档量优先排序。

- `shard_size`

  （可选，整数）从每个分片返回的桶数量。默认值为 `max(10,(size x number-of-shards))`，以便更准确地统计最终结果中的顶部单元格。由于每个分片的热门结果顺序可能不同，使用更大的值可以降低计数不准确的风险，但会增加性能成本。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-geotilegrid-aggregation.html)
