# 地理哈希网格聚合（Geohash grid aggregation）

一种多桶聚合，将 [`geo_point`](/mapping/field_data_types/geo_point) 和 [`geo_shape`](/mapping/field_data_types/geo_shape) 值分组到表示网格的桶中。结果网格可以是稀疏的，只包含有匹配数据的单元。每个单元使用一个用户可定义精度的 [geohash](https://en.wikipedia.org/wiki/Geohash) 标记。

- 高精度 geohash 的字符串长度较长，表示的单元覆盖面积较小。
- 低精度 geohash 的字符串长度较短，表示的单元覆盖面积较大。

此聚合中使用的 geohash 精度可在 1 到 12 之间选择。

长度为 12 的最高精度 geohash 产生的单元覆盖面积小于一平方米，因此高精度请求在内存和结果大小方面成本非常高。请参阅下面的示例，了解如何在请求高级别细节之前先将聚合过滤到较小的地理区域。

只能对显式映射的 `geo_point` 或 `geo_shape` 字段使用 `geohash_grid`。如果 `geo_point` 字段包含数组，`geohash_grid` 会聚合所有数组值。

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
      "geohash_grid": {
        "field": "location",
        "precision": 3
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
          "key": "u17",
          "doc_count": 3
        },
        {
          "key": "u09",
          "doc_count": 2
        },
        {
          "key": "u15",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 高精度请求

请求详细桶（通常用于显示“放大”的地图）时，应应用类似 [`geo_bounding_box`](/query_dsl/geo_queries/geo_bounding_box) 的过滤器来缩小目标区域，否则可能会创建并返回数百万个桶。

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
          "geohash_grid": {
            "field": "location",
            "precision": 8
          }
        }
      }
    }
  }
}
```

`geohash_grid` 聚合返回的 geohash 也可用于放大。要放大上例中返回的第一个 geohash `u17`，应将它同时指定为 `top_left` 和 `bottom_right` 角：

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "zoomed-in": {
      "filter": {
        "geo_bounding_box": {
          "location": {
            "top_left": "u17",
            "bottom_right": "u17"
          }
        }
      },
      "aggregations": {
        "zoom1": {
          "geohash_grid": {
            "field": "location",
            "precision": 8
          }
        }
      }
    }
  }
}
```

```json
{
  ...
  "aggregations": {
    "zoomed-in": {
      "doc_count": 3,
      "zoom1": {
        "buckets": [
          {
            "key": "u173zy3j",
            "doc_count": 1
          },
          {
            "key": "u173zvfz",
            "doc_count": 1
          },
          {
            "key": "u173zt90",
            "doc_count": 1
          }
        ]
      }
    }
  }
}
```

对于不支持 geohash 的系统，若想实现“放大”，应使用某种可用的 geohash 库将桶 key 转换为边界框。

## 带额外边界框过滤的请求

`geohash_grid` 聚合支持可选的 `bounds` 参数，将考虑的单元限制为与所提供边界相交的单元。`bounds` 参数接受边界框的所有[可接受格式](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-geo-bounding-box-query.html#query-dsl-geo-bounding-box-query-accepted-formats)，与 Geo Bounding Box 查询中指定的边界相同。该边界框可以配合或不配合额外的 `geo_bounding_box` 查询（在聚合前过滤点）使用。它是一个独立的边界框，可以与聚合上下文中定义的任何 `geo_bounding_box` 查询相交、相等或不相交。

```bash
POST /museums/_search?size=0
{
  "aggregations": {
    "tiles-in-bounds": {
      "geohash_grid": {
        "field": "location",
        "precision": 8,
        "bounds": {
          "top_left": "POINT (4.21875 53.4375)",
          "bottom_right": "POINT (5.625 52.03125)"
        }
      }
    }
  }
}
```

```json
{
  ...
  "aggregations": {
    "tiles-in-bounds": {
      "buckets": [
        {
          "key": "u173zy3j",
          "doc_count": 1
        },
        {
          "key": "u173zvfz",
          "doc_count": 1
        },
        {
          "key": "u173zt90",
          "doc_count": 1
        }
      ]
    }
  }
}
```

## 赤道处的单元尺寸

下表显示不同字符串长度的 geohash 所覆盖单元的尺寸。单元尺寸随纬度变化，因此该表给出的是赤道处的最坏情况。

| Geohash 长度 | 区域宽 x 高 |
|--:|:--|
| 1 | 5009.4km x 4992.6km |
| 2 | 1252.3km x 624.1km |
| 3 | 156.5km x 156km |
| 4 | 39.1km x 19.5km |
| 5 | 4.9km x 4.9km |
| 6 | 1.2km x 609.4m |
| 7 | 152.9m x 152.4m |
| 8 | 38.2m x 19m |
| 9 | 4.8m x 4.8m |
| 10 | 1.2m x 59.5cm |
| 11 | 14.9cm x 14.9cm |
| 12 | 3.7cm x 1.9cm |

## 聚合 geo_shape 字段

对 [`geo_shape`](/mapping/field_data_types/geo_shape) 字段的聚合与对点的聚合工作方式相同，只是单个形状可能被计入多个瓦片。如果形状的任意部分与某瓦片相交，该形状就会对该瓦片的匹配值计数作出贡献。

## 选项

### field

（必需）包含已索引 geo-point 或 geo-shape 值的字段。必须显式映射为 [`geo_point`](/mapping/field_data_types/geo_point) 或 [`geo_shape`](/mapping/field_data_types/geo_shape) 字段。如果字段包含数组，`geohash_grid` 会聚合所有数组值。

### precision

（可选）用于定义结果中单元 / 桶的 geohash 字符串长度。默认为 5。精度可以用上面提到的整数精度级别定义。`[1,12]` 之外的值会被拒绝。此外，精度级别也可以从距离度量（如 `"1km"`、`"10m"`）近似得出。精度级别的计算方式是：使单元不超过所需精度的指定尺寸（对角线）。当这会导致精度级别高于受支持的 12 级时（例如距离小于 5.6cm），该值会被拒绝。

### bounds

（可选）用于过滤桶中点的边界框。

### size

（可选）返回的最大 geohash 桶数量（默认为 10000）。结果被裁剪时，桶按其包含的文档量优先排序。

### shard_size

（可选）为使最终结果中返回的热门单元计数更准确，聚合默认从每个分片返回 `max(10,(size x number-of-shards))` 个桶。如果不需要这种启发式行为，可以使用此参数覆盖从每个分片考虑的数量。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-geohashgrid-aggregation.html)
