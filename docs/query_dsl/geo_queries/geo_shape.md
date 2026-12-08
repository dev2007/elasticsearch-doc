# Geoshape 查询（Geoshape query）

`geo_shape` 查询用于过滤使用 `geo_shape` 或 `geo_point` 类型索引的文档，查找其形状与查询形状存在指定空间关系的文档。

支持的空间关系：intersects、contained/contains、within、disjoint。

查询支持两种定义查询形状的方式：

1. **内联形状定义（Inline shape definition）**：直接提供完整形状定义。
2. **预索引形状（Pre-indexed shape）**：引用另一个索引中已经预索引的形状名称或 ID。

## 内联形状定义

与 `geo_point` 类型类似，`geo_shape` 查询使用 GeoJSON 表示形状，示例使用了 Elasticsearch 的 `envelope` GeoJSON 扩展。

### 创建索引与写入文档

```bash
PUT /example
{
  "mappings": {
    "properties": {
      "location": {
        "type": "geo_shape"
      }
    }
  }
}

POST /example/_doc?refresh
{
  "name": "Wind & Wetter, Berlin, Germany",
  "location": {
    "type": "point",
    "coordinates": [13.400544, 52.530286]
  }
}
```

### 使用 envelope 查询 geo_shape 字段

```bash
GET /example/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_shape": {
          "location": {
            "shape": {
              "type": "envelope",
              "coordinates": [
                [13.0, 53.0],
                [14.0, 52.0]
              ]
            },
            "relation": "within"
          }
        }
      }
    }
  }
}
```

### 在 geo_point 字段上使用同样的查询

```bash
PUT /example_points
{
  "mappings": {
    "properties": {
      "location": {
        "type": "geo_point"
      }
    }
  }
}

PUT /example_points/_doc/1?refresh
{
  "name": "Wind & Wetter, Berlin, Germany",
  "location": [13.400544, 52.530286]
}

GET /example_points/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "geo_shape": {
          "location": {
            "shape": {
              "type": "envelope",
              "coordinates": [
                [13.0, 53.0],
                [14.0, 52.0]
              ]
            },
            "relation": "intersects"
          }
        }
      }
    }
  }
}
```

响应示例：

```json
{
  "took": 17,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "example_points",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "name": "Wind & Wetter, Berlin, Germany",
          "location": [
            13.400544,
            52.530286
          ]
        }
      }
    ]
  }
}
```

## 预索引形状

典型用途：已有一组预定义形状，希望通过逻辑名称（如 `New Zealand`）引用，而不是每次提供坐标。所需参数：

- `id`：包含预索引形状的文档 ID。
- `index`：预索引形状所在索引名，默认 `shapes`。
- `path`：包含形状的字段路径，默认 `shape`。
- `routing`：形状文档需要路由时提供。

示例：

```bash
PUT /shapes
{
  "mappings": {
    "properties": {
      "location": {
        "type": "geo_shape"
      }
    }
  }
}

PUT /shapes/_doc/deu
{
  "location": {
    "type": "envelope",
    "coordinates": [
      [13.0, 53.0],
      [14.0, 52.0]
    ]
  }
}

GET /example/_search
{
  "query": {
    "bool": {
      "filter": {
        "geo_shape": {
          "location": {
            "indexed_shape": {
              "index": "shapes",
              "id": "deu",
              "path": "location"
            }
          }
        }
      }
    }
  }
}
```

该示例未显式指定 `relation`，因此使用默认的 `INTERSECTS`。

## 空间关系

- `INTERSECTS`（默认）：返回字段形状与查询几何相交的文档。
- `DISJOINT`：返回字段形状与查询几何没有任何交集的文档。
- `WITHIN`：返回字段形状位于查询几何内的文档。**不支持 Line 几何。**
- `CONTAINS`：返回字段形状包含查询几何的文档。

## ignore_unmapped

- `true`：忽略未映射字段，查询不会匹配任何文档；适用于多个索引映射不同的场景。
- `false`（默认）：字段未映射时抛出异常。

## 注意事项与限制

- 索引到 `geo_shape` 字段的形状数组会被视为**一个形状**。以下两个请求等价：

  ```bash
  PUT /test/_doc/1
  {
    "location": [
      {
        "coordinates": [46.25, 20.14],
        "type": "point"
      },
      {
        "coordinates": [47.49, 19.04],
        "type": "point"
      }
    ]
  }

  PUT /test/_doc/1
  {
    "location": {
      "coordinates": [
        [46.25, 20.14],
        [47.49, 19.04]
      ],
      "type": "multipoint"
    }
  }
  ```

- 查询假定 `geo_shape` 字段使用默认 `orientation`（`RIGHT`，即逆时针）。
- 该页面仅说明 GeoJSON 表示方式并给出 `envelope` 扩展示例，未提及 WKT。
- `WITHIN` 关系不支持 Line 几何。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-geo-shape-query.html)
