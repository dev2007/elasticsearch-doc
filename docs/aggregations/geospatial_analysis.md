# 地理空间分析（Geospatial analysis）

你知道吗？Elasticsearch 具有地理空间能力。Elasticsearch 与地理数据的渊源可以追溯到 2010 年。从那时起发生了许多变化，如今 Elasticsearch 以速度提供强大的地理空间能力，而且整个技术栈可以自动扩展。

不确定从哪里开始使用 Elasticsearch 和地理数据？那么你来对地方了。

## 地理空间映射

Elasticsearch 支持两种类型的地理数据：支持经纬度对的 [geo_point 字段](/mapping/field_data_types/geo_point)，以及支持点、线、圆、多边形、多多边形等的 [geo_shape 字段](/mapping/field_data_types/geo_shape)。使用显式映射来索引地理数据字段。

已有包含经纬度对的索引但没有 `geo_point` 映射？可以使用[运行时字段](/mapping/runtime)创建 `geo_point` 字段，无需重建索引。

## 摄取

数据通常是杂乱且不完整的。[Ingest pipeline](/ingest_pipelines/ingest_pipelines) 让你在索引前清理、转换和增强数据。

- 使用 [CSV processor](/ingest_pipelines/processors/csv) 配合显式映射索引包含地理数据的 CSV 文件。Kibana 的导入 CSV 功能可以提供帮助。
- 使用 [GeoIP processor](/ingest_pipelines/processors/geoip) 添加 IPv4 或 IPv6 地址的地理位置。
- 使用 geo-grid processor 把网格瓦片或六边形单元格 id 转换为描述其形状的边界框或多边形。
- 使用 [geo_match enrich policy](/ingest_pipelines/enrich_your_data) 进行逆地理编码。例如用逆地理编码按 Web 流量可视化都市区。

## 查询

地理查询回答由位置驱动的问题。查找与查询几何相交、位于其中、被其包含或不相交的文档。把地理空间查询与全文搜索查询结合，可获得无与伦比的搜索体验。例如：「显示住在新健身房 5 英里范围内、最近一年加入且个人资料中提到跑步的所有订阅者」。

参见[地理查询](/query_dsl/geo_queries/geo_bounding_box)。

## ES|QL

ES|QL 支持地理空间搜索函数，可以高效索引搜索与查询几何相交、位于其中、被其包含或不相交的文档。此外 `ST_DISTANCE` 函数计算两点之间的距离。

- `ST_INTERSECTS`
- `ST_DISJOINT`
- `ST_CONTAINS`
- `ST_WITHIN`
- `ST_DISTANCE`

## 聚合

聚合把数据汇总为指标、统计或其他分析。使用[桶聚合](/aggregations/aggregations)根据字段值、范围或其他标准把文档分组到桶中。然后使用指标聚合从每个桶的字段值计算指标，例如总和或平均值。跨桶比较指标以从数据中获得洞察。

### 地理空间桶聚合

- **[地理距离聚合](/aggregations/bucket_aggregations/geo_distance)**：计算每个 `geo_point` 位置到原点的距离，并根据范围确定文档所属的桶（文档与原点的距离落在桶的距离范围内即属于该桶）。
- **[地理哈希网格聚合](/aggregations/bucket_aggregations/geohash_grid)**：把 `geo_point` 和 `geo_shape` 值分组到表示网格的桶中。
- **[地理六边形网格聚合](/aggregations/bucket_aggregations/geohex_grid)**：把 `geo_point` 和 `geo_shape` 值分组到表示 H3 六边形单元格的桶中。
- **[地理瓦片网格聚合](/aggregations/bucket_aggregations/geotile_grid)**：把 `geo_point` 和 `geo_shape` 值分组到表示网格的桶中。每个单元格对应许多在线地图网站使用的地图瓦片。

### 地理空间指标聚合

- **[地理边界聚合](/aggregations/metrics_aggregations/geo_bounds)**：计算包含 Geopoint 或 Geoshape 字段所有值的地理包围盒。
- **[地理质心聚合](/aggregations/metrics_aggregations/geo_centroid)**：从地理字段的所有坐标值计算加权质心。
- **[地理线聚合](/aggregations/metrics_aggregations/geo_line)**：把桶内的所有 `geo_point` 值聚合为按所选排序字段排序的 LineString。使用地理线聚合可以创建车辆轨迹。

组合聚合可以执行复杂的地理空间分析。例如要计算每架航班最近的 GPS 轨迹，先用词条聚合把文档按飞机分组到桶中，再用地理线聚合为每架飞机计算轨迹。另一个例子：先用地理瓦片网格聚合把文档分组到网格，再用地理质心聚合找到每个网格单元格的加权质心。

## 集成

使用 [vector tile search API](/rest_apis/search_apis/vector_tile_search) 在现有 GIS 基础设施中消费 Elasticsearch 地理数据。

## 可视化

使用 Kibana 可视化地理数据。把地图添加到仪表板，从各个角度查看数据。

## 机器学习

让机器学习为你所用，通过异常检测找出应该引人注意的数据。查找发生在异常地点的信用卡交易，或来源位置异常的 Web 请求。基于位置的异常检测让查找、探索异常并与典型位置比较变得容易。

## 告警

让位置数据驱动洞察与行动，使用地理告警。通常称为地理围栏（geo-fencing），跟踪移动对象进入或离开边界，通过常见业务系统（邮件、Slack、Teams、PagerDuty 等）接收通知。

想了解更多？按照分步说明设置跟踪包含告警以监控移动车辆。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/geospatial-analysis.html)
