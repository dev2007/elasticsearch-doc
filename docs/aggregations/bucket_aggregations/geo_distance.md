# 地理距离聚合（Geo-distance aggregation）

地理距离聚合是一种作用于 `geo_point` 字段的多桶聚合，概念上类似范围聚合。用户定义一个原点以及一组距离范围桶。聚合会计算每个文档值到原点的距离，并根据范围判断文档属于哪个桶；如果文档到原点的距离落在某个桶的范围内，则该文档属于该桶。

指定字段必须是 `geo_point` 类型，并且该类型只能在映射中显式设置。该字段也可以是 `geo_point` 数组，此时所有值都会参与聚合计算。

`origin` 支持 `geo_point` 类型支持的所有格式：

- Object 格式：`{ "lat": 52.3760, "lon": 4.894 }`，这是最安全、最明确的格式。
- String 格式：`"52.3760, 4.894"`，第一个数是 `lat`，第二个数是 `lon`。
- Array 格式：`[4.894, 52.3760]`，基于 GeoJSON 标准，第一个数是 `lon`，第二个数是 `lat`。

默认情况下，距离单位是 `m`（米），也支持：

- `mi`：英里（miles）
- `in`：英寸（inches）
- `yd`：码（yards）
- `km`：千米（kilometers）
- `cm`：厘米（centimeters）
- `mm`：毫米（millimeters）

距离计算模式有两种：

- `arc`：默认模式，最准确。
- `plane`：最快但准确性较低。适合搜索范围较窄、覆盖较小地理区域（约 5km）的场景。用于非常大的区域（例如跨洲搜索）时误差会更高。

可通过 `distance_type` 参数设置距离计算类型。

## 示例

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

执行聚合：

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "rings_around_amsterdam": {
      "geo_distance": {
        "field": "location",
        "origin": "POINT (4.894 52.3760)",
        "ranges": [
          {
            "to": 100000
          },
          {
            "from": 100000,
            "to": 300000
          },
          {
            "from": 300000
          }
        ]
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
    "rings_around_amsterdam": {
      "buckets": [
        {
          "key": "*-100000.0",
          "from": 0.0,
          "to": 100000.0,
          "doc_count": 3
        },
        {
          "key": "100000.0-300000.0",
          "from": 100000.0,
          "to": 300000.0,
          "doc_count": 1
        },
        {
          "key": "300000.0-*",
          "from": 300000.0,
          "doc_count": 2
        }
      ]
    }
  }
}
```

## 使用千米单位（unit: km）

设置 `"unit": "km"` 后，距离会以千米计算。

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "rings": {
      "geo_distance": {
        "field": "location",
        "origin": "POINT (4.894 52.3760)",
        "unit": "km",
        "ranges": [
          {
            "to": 100
          },
          {
            "from": 100,
            "to": 300
          },
          {
            "from": 300
          }
        ]
      }
    }
  }
}
```

## 使用 plane 距离类型

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "rings": {
      "geo_distance": {
        "field": "location",
        "origin": "POINT (4.894 52.3760)",
        "unit": "km",
        "distance_type": "plane",
        "ranges": [
          {
            "to": 100
          },
          {
            "from": 100,
            "to": 300
          },
          {
            "from": 300
          }
        ]
      }
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）必须是 `geo_point` 类型字段，且只能在映射中显式设置。字段值可以是单个 `geo_point`，也可以是 `geo_point` 数组；数组中的所有值都会参与聚合。

- `origin`

  （必需）原点，支持 `geo_point` 类型支持的所有格式，包括 object、string、array；也支持 WKT 格式 `"POINT (4.894 52.3760)"`。

- `ranges`

  （必需，数组）距离范围桶。每个范围可使用 `from`、`to` 定义，例如 `{"to": 100000}`、`{"from": 100000, "to": 300000}`、`{"from": 300000}`。文档距离落入某范围时进入对应桶。

- `unit`

  （可选，字符串）距离单位，默认 `m`。支持 `mi`、`in`、`yd`、`km`、`cm`、`mm`。

- `distance_type`

  （可选，字符串）距离计算类型。`arc` 为默认且最准确；`plane` 最快但精度较低，适合约 5km 的小范围搜索。

- `keyed`

  （可选，布尔值）设为 `true` 时，为每个桶关联唯一字符串 key，并将范围作为哈希而非数组返回。

- `key`

  （可选，字符串）可在每个范围中自定义桶 key，例如 `first_ring`、`second_ring`、`third_ring`。

## 键控响应（Keyed response）

将 `keyed` 标志设为 `true` 时，会为每个桶关联一个唯一字符串 key，并将范围作为哈希而非数组返回。

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "rings_around_amsterdam": {
      "geo_distance": {
        "field": "location",
        "origin": "POINT (4.894 52.3760)",
        "ranges": [
          {
            "to": 100000
          },
          {
            "from": 100000,
            "to": 300000
          },
          {
            "from": 300000
          }
        ],
        "keyed": true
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
    "rings_around_amsterdam": {
      "buckets": {
        "*-100000.0": {
          "from": 0.0,
          "to": 100000.0,
          "doc_count": 3
        },
        "100000.0-300000.0": {
          "from": 100000.0,
          "to": 300000.0,
          "doc_count": 1
        },
        "300000.0-*": {
          "from": 300000.0,
          "doc_count": 2
        }
      }
    }
  }
}
```

也可以为每个范围自定义 key。

```bash
POST /museums/_search?size=0
{
  "aggs": {
    "rings_around_amsterdam": {
      "geo_distance": {
        "field": "location",
        "origin": "POINT (4.894 52.3760)",
        "ranges": [
          {
            "to": 100000,
            "key": "first_ring"
          },
          {
            "from": 100000,
            "to": 300000,
            "key": "second_ring"
          },
          {
            "from": 300000,
            "key": "third_ring"
          }
        ],
        "keyed": true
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
    "rings_around_amsterdam": {
      "buckets": {
        "first_ring": {
          "from": 0.0,
          "to": 100000.0,
          "doc_count": 3
        },
        "second_ring": {
          "from": 100000.0,
          "to": 300000.0,
          "doc_count": 1
        },
        "third_ring": {
          "from": 300000.0,
          "doc_count": 2
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-geodistance-aggregation.html)
