# 地理函数（Geo Functions）

> 此功能处于 beta 阶段，可能会更改，设计和实现不如正式 GA 功能成熟，按现状提供且不提供任何保证。beta 功能不受正式 GA 功能的支持 SLA 约束。

地理函数用于处理存储在 `geo_point`、`geo_shape` 和 `shape` 字段中的几何对象，或其他地理函数返回的几何对象。

## 限制

`geo_point`、`geo_shape` 和 `shape` 类型在 SQL 中表示为 geometry，可以互换使用，但有以下例外：

- `geo_shape` 和 `shape` 字段没有 doc values，因此不能用于过滤、分组或排序。
- `geo_point` 字段默认被索引且具有 doc values，但只存储和索引纬度与经度，与原值相比会损失一定精度（纬度 4.190951585769653E-8，经度 8.381903171539307E-8）。海拔分量会被接受但不存储在 doc values 中也不被索引，因此在过滤、分组或排序中调用 `ST_Z` 会返回 `null`。

## 几何转换

### `ST_AsWKT`

**语法**：`ST_AsWKT(geometry)`

**输入**：几何对象；为 `null` 时返回 `null`。

**输出**：字符串

**描述**：返回 `geometry` 的 WKT（Well-Known Text）表示。

```sql
SELECT city, ST_AsWKT(location) location FROM "geo" WHERE city = 'Amsterdam';
```

| city:s | location:s |
|---|---|
| Amsterdam | POINT (4.8503125 2.347557) |

### `ST_WKTToSQL`

**语法**：`ST_WKTToSQL(string)`

**输入**：几何对象的 WKT 表示字符串；为 `null` 时返回 `null`。

**输出**：几何对象

**描述**：从 WKT 表示返回几何对象。

```sql
SELECT CAST(ST_WKTToSQL('POINT (10 20)') AS STRING) location;
```

## 几何属性

### `ST_GeometryType`

**语法**：`ST_GeometryType(geometry)`

**输入**：几何对象；为 `null` 时返回 `null`。

**输出**：字符串

**描述**：返回 `geometry` 的类型，如 POINT、MULTIPOINT、LINESTRING、MULTILINESTRING、POLYGON、MULTIPOLYGON、GEOMETRYCOLLECTION、ENVELOPE 或 CIRCLE。

### `ST_X`

**语法**：`ST_X(geometry)`

**输入**：几何对象；为 `null` 时返回 `null`。

**输出**：double

**描述**：返回几何对象中第一个点的经度。

### `ST_Y`

**语法**：`ST_Y(geometry)`

**输入**：几何对象；为 `null` 时返回 `null`。

**输出**：double

**描述**：返回几何对象中第一个点的纬度。

### `ST_Z`

**语法**：`ST_Z(geometry)`

**输入**：几何对象；为 `null` 时返回 `null`。

**输出**：double

**描述**：返回几何对象中第一个点的海拔。

```sql
SELECT ST_Z(ST_WKTToSQL('POINT (10 20 30)')) z;
```

### `ST_Distance`

**语法**：`ST_Distance(geometry, geometry)`

**输入**：源几何对象和目标几何对象；任一为 `null` 时返回 `null`。

**输出**：double

**描述**：返回两个几何对象之间的距离，单位为米。两个几何对象都必须是点。

```sql
SELECT ST_Distance(ST_WKTToSQL('POINT (10 20)'), ST_WKTToSQL('POINT (20 30)')) distance;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-geo.html)
