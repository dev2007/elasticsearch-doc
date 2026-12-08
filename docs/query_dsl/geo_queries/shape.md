# Shape 查询（Shape query）

`shape` 查询用于查询包含使用 `shape` 类型索引的字段的文档，该字段必须具有 `shape` mapping。

`shape` 查询支持两种方式定义目标形状：

1. 提供完整的形状定义；
2. 引用已经预索引在另一个索引中的形状名称或 ID。

## 内联形状定义

与 `geo_shape` 查询类似，`shape` 查询使用 GeoJSON 或 Well-Known Text（WKT）表示形状。

### 创建索引与写入文档

```bash
PUT /example
{
  "mappings": {
    "properties": {
      "geometry": {
        "type": "shape"
      }
    }
  }
}

PUT /example/_doc/1?refresh=wait_for
{
  "name": "Lucky Landing",
  "geometry": {
    "type": "point",
    "coordinates": [1355.400544, 5255.530286]
  }
}
```

### 使用内联形状查询

以下查询使用 Elasticsearch 的 `envelope` GeoJSON 扩展查找该点：

```bash
GET /example/_search
{
  "query": {
    "shape": {
      "geometry": {
        "shape": {
          "type": "envelope",
          "coordinates": [
            [1355.0, 5355.0],
            [1400.0, 5200.0]
          ]
        },
        "relation": "within"
      }
    }
  }
}
```

## 预索引形状

适用于已有一组预定义形状、希望通过逻辑名称（如 `New Zealand`）引用的场景。所需参数：

- `id`：包含预索引形状的文档 ID。
- `index`：预索引形状所在索引名，默认 `shapes`。
- `path`：包含形状的字段路径，默认 `shape`。
- `routing`：形状文档需要路由时提供。

```bash
PUT /shapes
{
  "mappings": {
    "properties": {
      "geometry": {
        "type": "shape"
      }
    }
  }
}

PUT /shapes/_doc/footprint
{
  "geometry": {
    "type": "envelope",
    "coordinates": [
      [1355.0, 5355.0],
      [1400.0, 5200.0]
    ]
  }
}

GET /example/_search
{
  "query": {
    "shape": {
      "geometry": {
        "indexed_shape": {
          "index": "shapes",
          "id": "footprint",
          "path": "geometry"
        }
      }
    }
  }
}
```

该示例未显式指定 `relation`，因此使用默认值 `INTERSECTS`。

## 空间关系

- `INTERSECTS`（默认）：返回 `shape` 字段与查询几何相交的所有文档。
- `DISJOINT`：返回 `shape` 字段与查询几何没有任何共同点的所有文档。
- `WITHIN`：返回 `shape` 字段位于查询几何内的所有文档。
- `CONTAINS`：返回 `shape` 字段包含查询几何的所有文档。

## ignore_unmapped

- 设为 `true` 时忽略未映射字段，查询不会匹配任何文档；适用于查询多个映射可能不同的索引。
- 默认 `false`：字段未映射时抛出异常。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-shape-query.html)
