# 地理六边形网格聚合（Geohex grid aggregation）

`geohex_grid` 是一种多桶聚合，用于将 `geo_point` 和 `geo_shape` 值分组到代表网格的桶中。生成的网格可以是稀疏的，仅包含具有匹配数据的单元格。

每个单元格对应一个 **H3 cell index**，并使用 **H3Index representation** 进行标记。精度与地面尺寸的关系请参考 H3 resolutions 的 cell areas 表。该聚合的 `precision` 可介于 `0` 到 `15`（含）之间。

高精度请求在 RAM 和结果大小方面可能非常昂贵。例如，`precision` 为 `15` 的最高精度 geohex 生成的单元格覆盖面积小于一平方米。建议对高精度请求使用过滤器，限制到较小的地理区域。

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
{"location": "POINT (4.912350 52.374081)", "name": "NEMO Science Museum"}
{"index":{"_id":2}}
{"location": "POINT (4.901618 52.369219)", "name": "Museum Het Rembrandthuis"}
{"index":{"_id":3}}
{"location": "POINT (4.914722 52.371667)", "name": "Nederlands Scheepvaartmuseum"}
{"index":{"_id":4}}
{"location": "POINT (4.405200 51.222900)", "name": "Letterenhuis"}
{"index":{"_id":5}}
{"location": "POINT (2.336389 48.861111)", "name": "Musée du Louvre"}
{"index":{"_id":6}}
{"location": "POINT (2.327000 48.860000)", "name": "Musée d'Orsay"}
```

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "large-grid": {
      "geohex_grid": {
        "field": "location",
        "precision": 4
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
          "key": "841969dffffffff",
          "doc_count": 3
        },
        {
          "key": "841fb47ffffffff",
          "doc_count": 2
        },
        {
          "key": "841fa4dffffffff",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 高精度请求

请求详细桶时，通常用于显示“放大”的地图，应应用类似 `geo_bounding_box` 的过滤器来缩小目标区域，否则可能会创建并返回数百万个桶。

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
          "geohex_grid": {
            "field": "location",
            "precision": 12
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
            "key": "8c1969c9b2617ff",
            "doc_count": 1
          },
          {
            "key": "8c1969526d753ff",
            "doc_count": 1
          },
          {
            "key": "8c1969526d26dff",
            "doc_count": 1
          }
        ]
      }
    }
  }
}
```

## 带有额外边界框过滤的请求

`geohex_grid` 聚合支持可选的 `bounds` 参数，用于将考虑的单元格限制为与提供的边界相交的单元格。`bounds` 参数接受与 `geo_bounding_box` 查询相同的边界框格式。

该边界框可以单独使用，也可以与额外的 `geo_bounding_box` 查询配合使用，用于在聚合前过滤点。它是独立的边界框，可以与聚合上下文中定义的任何其他 `geo_bounding_box` 查询相交、相等或不相交。

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "tiles-in-bounds": {
      "geohex_grid": {
        "field": "location",
        "precision": 12,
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
          "key": "8c1969c9b2617ff",
          "doc_count": 1
        },
        {
          "key": "8c1969526d753ff",
          "doc_count": 1
        },
        {
          "key": "8c1969526d26dff",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 聚合 geo_shape 字段

对 `geo_shape` 字段进行聚合的方式几乎与点相同，但有两个关键区别：

1. 对 `geo_point` 数据聚合时，如果点位于由大圆定义的边内，则认为该点位于六边形单元格内，即计算使用球面坐标。
   对 `geo_shape` 数据聚合时，如果形状位于由等距圆柱投影上的直线定义的边内，则认为该形状位于六边形内。原因是 Elasticsearch 和 Lucene 在索引和搜索时都使用等距圆柱投影处理边。为了确保搜索结果与聚合结果一致，聚合也使用等距圆柱投影。
   对大多数数据而言差异很小或不会被注意到；但在低缩放级别（低精度），尤其是远离赤道的位置，差异可能比较明显。例如，相同的点数据分别索引为 `geo_point` 和 `geo_shape`，在较低分辨率下聚合可能得到不同结果。
2. 与 `geotile_grid` 一样，单个形状可以被计入多个单元格。如果形状的任意部分与该单元格相交，该形状就会贡献到匹配值的计数中。

## 参数

- `field`

  （必需，字符串）包含已索引 geo-point 或 geo-shape 值的字段。必须显式映射为 `geo_point` 或 `geo_shape`。如果字段包含数组，`geohex_grid` 会聚合所有数组值。

- `precision`

  （可选，整数，默认 `6`）用于定义结果中单元格 / 桶 key 的整数 zoom。必须在 `[0, 15]` 范围内，超出范围会被拒绝。

- `bounds`

  （可选，对象）用于过滤每个桶中 geo-point 或 geo-shape 的边界框。接受与 `geo_bounding_box` 查询相同的边界框格式。

- `size`

  （可选，整数，默认 `10000`）返回的最大桶数。结果被裁剪时，桶会按包含文档量优先返回。

- `shard_size`

  （可选，整数，默认 `max(10, (size x number-of-shards))`）每个分片返回的桶数。默认值可更准确地计算最终结果中的顶部单元格。由于每个分片的热门结果顺序可能不同，增大该值可降低计数不准确风险，但会带来性能成本。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-geohexgrid-aggregation.html)
