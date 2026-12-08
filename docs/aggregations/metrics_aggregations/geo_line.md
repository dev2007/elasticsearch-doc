# 地理线聚合（Geo-line aggregation）

`geo_line` 聚合将一个桶中的所有 `geo_point` 值聚合为一条 `LineString`，并按所选排序字段排序。该排序字段可以是日期字段。返回的桶是一个有效的 GeoJSON Feature，表示线几何。

## 基础示例

```bash
PUT test
{
    "mappings": {
        "properties": {
            "my_location": { "type": "geo_point" },
            "group":       { "type": "keyword" },
            "@timestamp":  { "type": "date" }
        }
    }
}
```

```bash
POST /test/_bulk?refresh
{"index":{}}
{"my_location": {"lat":52.373184, "lon":4.889187}, "@timestamp": "2023-01-02T09:00:00Z"}
{"index":{}}
{"my_location": {"lat":52.370159, "lon":4.885057}, "@timestamp": "2023-01-02T10:00:00Z"}
{"index":{}}
{"my_location": {"lat":52.369219, "lon":4.901618}, "@timestamp": "2023-01-02T13:00:00Z"}
{"index":{}}
{"my_location": {"lat":52.374081, "lon":4.912350}, "@timestamp": "2023-01-02T16:00:00Z"}
{"index":{}}
{"my_location": {"lat":52.371667, "lon":4.914722}, "@timestamp": "2023-01-03T12:00:00Z"}
```

```bash
POST /test/_search?filter_path=aggregations
{
  "aggs": {
    "line": {
      "geo_line": {
        "point": {"field": "my_location"},
        "sort":  {"field": "@timestamp"}
      }
    }
  }
}
```

返回：

```json
{
  "aggregations": {
    "line": {
      "type": "Feature",
      "geometry": {
        "type": "LineString",
        "coordinates": [
            [ 4.889187, 52.373184 ],
            [ 4.885057, 52.370159 ],
            [ 4.901618, 52.369219 ],
            [ 4.912350, 52.374081 ],
            [ 4.914722, 52.371667 ]
        ]
      },
      "properties": {
        "complete": true
      }
    }
  }
}
```

生成的 GeoJSON Feature 包含由聚合生成的路径 `LineString` geometry，以及一个 properties map。属性 `complete` 表示是否使用了所有匹配文档来生成几何。`size` 选项可用于限制聚合中包含的文档数量，这会导致结果中 `complete: false`。具体哪些文档会从结果中丢弃，取决于聚合是否基于 `time_series`。

该结果可以在地图 UI 中显示。

## 参数

- `point`

  （必需，对象）指定 `geo_point` 字段，例如 `"point": { "field": "my_location" }`。

  - `point.field`

    （必需，字符串）`geo_point` 字段名。

- `sort`

  （在 `time_series` 聚合外必需，对象）指定用作排序键的字段。当 `geo_line` 嵌套在 `time_series` 聚合内时，该字段默认为 `@timestamp`，设置为其他值会报错。

  - `sort.field`

    （在 `time_series` 聚合外必需，字符串）排序字段名，例如 `"sort": { "field": "@timestamp" }`。

- `include_sort`

  （可选，布尔值）为 `true` 时，在 Feature properties 中包含一个额外的排序值数组。默认为 `false`。

- `sort_order`

  （可选，字符串）只接受 `"ASC"` 或 `"DESC"`。设置为 `"ASC"` 时按排序键升序生成线，设置为 `"DESC"` 时降序。默认为 `"ASC"`。

- `size`

  （可选，整数）聚合中表示线的最大长度。有效范围为 1 到 10000，默认值为 `10000`。在 `time_series` 内使用线简化（line simplification）约束 size，否则使用截断（truncation）。

## 分组（Grouping）

上面的简单示例会对查询选中的所有数据生成单条轨迹。更常见的情况是需要将数据分组为多条轨迹。例如：在按时间戳排序并生成单独轨迹之前，先按航班呼号分组飞行应答机测量数据。

以下示例将阿姆斯特丹、安特卫普和巴黎的兴趣点分组。轨迹按步行游览博物馆和其他景点的计划访问顺序排序。

为了展示 time-series 分组与非 time-series 分组之间的差异，先创建一个启用 time-series 的索引，然后给出同一数据在非 time-series 与 time-series 下的分组示例。

```bash
PUT tour
{
    "mappings": {
        "properties": {
            "city": {
                "type": "keyword",
                "time_series_dimension": true
            },
            "category":   { "type": "keyword" },
            "route":      { "type": "long" },
            "name":       { "type": "keyword" },
            "location":   { "type": "geo_point" },
            "@timestamp": { "type": "date" }
        }
    },
    "settings": {
        "index": {
            "mode": "time_series",
            "routing_path": [ "city" ],
            "time_series": {
                "start_time": "2023-01-01T00:00:00Z",
                "end_time": "2024-01-01T00:00:00Z"
            }
        }
    }
}
```

```bash
POST /tour/_bulk?refresh
{"index":{}}
{"@timestamp": "2023-01-02T09:00:00Z", "route": 0, "location": "POINT(4.889187 52.373184)", "city": "Amsterdam", "category": "Attraction", "name": "Royal Palace Amsterdam"}
{"index":{}}
{"@timestamp": "2023-01-02T10:00:00Z", "route": 1, "location": "POINT(4.885057 52.370159)", "city": "Amsterdam", "category": "Attraction", "name": "The Amsterdam Dungeon"}
{"index":{}}
{"@timestamp": "2023-01-02T13:00:00Z", "route": 2, "location": "POINT(4.901618 52.369219)", "city": "Amsterdam", "category": "Museum", "name": "Museum Het Rembrandthuis"}
{"index":{}}
{"@timestamp": "2023-01-02T16:00:00Z", "route": 3, "location": "POINT(4.912350 52.374081)", "city": "Amsterdam", "category": "Museum", "name": "NEMO Science Museum"}
{"index":{}}
{"@timestamp": "2023-01-03T12:00:00Z", "route": 4, "location": "POINT(4.914722 52.371667)", "city": "Amsterdam", "category": "Museum", "name": "Nederlands Scheepvaartmuseum"}
{"index":{}}
{"@timestamp": "2023-01-04T09:00:00Z", "route": 5, "location": "POINT(4.401384 51.220292)", "city": "Antwerp", "category": "Attraction", "name": "Cathedral of Our Lady"}
{"index":{}}
{"@timestamp": "2023-01-04T12:00:00Z", "route": 6, "location": "POINT(4.405819 51.221758)", "city": "Antwerp", "category": "Museum", "name": "Snijders&Rockoxhuis"}
{"index":{}}
{"@timestamp": "2023-01-04T15:00:00Z", "route": 7, "location": "POINT(4.405200 51.222900)", "city": "Antwerp", "category": "Museum", "name": "Letterenhuis"}
{"index":{}}
{"@timestamp": "2023-01-05T10:00:00Z", "route": 8, "location": "POINT(2.336389 48.861111)", "city": "Paris", "category": "Museum", "name": "Musée du Louvre"}
{"index":{}}
{"@timestamp": "2023-01-05T14:00:00Z", "route": 9, "location": "POINT(2.327000 48.860000)", "city": "Paris", "category": "Museum", "name": "Musée dOrsay"}
```

## 用 terms 分组

对于非 time-series 用例，可以使用基于城市名称的 `terms` 聚合进行分组。无论 `tour` 索引是否定义为 time-series 索引，这种方式都有效。

```bash
POST /tour/_search?filter_path=aggregations
{
  "aggregations": {
    "path": {
      "terms": {"field": "city"},
      "aggregations": {
        "museum_tour": {
          "geo_line": {
            "point": {"field": "location"},
            "sort": {"field": "@timestamp"}
          }
        }
      }
    }
  }
}
```

返回：

```json
{
  "aggregations": {
    "path": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "Amsterdam",
          "doc_count": 5,
          "museum_tour": {
            "type": "Feature",
            "geometry": {
              "coordinates": [ [ 4.889187, 52.373184 ], [ 4.885057, 52.370159 ], [ 4.901618, 52.369219 ], [ 4.91235, 52.374081 ], [ 4.914722, 52.371667 ] ],
              "type": "LineString"
            },
            "properties": {
              "complete": true
            }
          }
        },
        {
          "key": "Antwerp",
          "doc_count": 3,
          "museum_tour": {
            "type": "Feature",
            "geometry": {
              "coordinates": [ [ 4.401384, 51.220292 ], [ 4.405819, 51.221758 ], [ 4.4052, 51.2229 ] ],
              "type": "LineString"
            },
            "properties": {
              "complete": true
            }
          }
        },
        {
          "key": "Paris",
          "doc_count": 2,
          "museum_tour": {
            "type": "Feature",
            "geometry": {
              "coordinates": [ [ 2.336389, 48.861111 ], [ 2.327, 48.86 ] ],
              "type": "LineString"
            },
            "properties": {
              "complete": true
            }
          }
        }
      ]
    }
  }
}
```

这些结果包含一个 buckets 数组，每个 bucket 是一个 JSON 对象：`key` 显示 city 字段名称，内部聚合结果 `museum_tour` 包含一个 GeoJSON Feature，描述该城市中各个景点之间的实际路线。每个结果还包含 properties 对象，其中 `complete` 如果几何被截断到 `size` 参数指定的限制，将为 `false`。

## 用 time-series 分组

:::warning 警告
此功能处于 **technical preview**（技术预览），未来可能更改或移除。Elastic 会努力修复问题，但 technical preview 功能不受官方 GA 功能的支持 SLA 约束。
:::

使用相同数据，也可以通过 `time_series` 聚合分组。这将按 TSID 分组，TSID 定义为所有带有 `time_series_dimension: true` 的字段组合；本例中就是与前面 `terms` 聚合相同的 `city` 字段。该示例只有在 `tour` 索引通过 `index.mode="time_series"` 定义为 time-series 索引时才有效。

```bash
POST /tour/_search?filter_path=aggregations
{
  "aggregations": {
    "path": {
      "time_series": {},
      "aggregations": {
        "museum_tour": {
          "geo_line": {
            "point": {"field": "location"}
          }
        }
      }
    }
  }
}
```

当 `geo_line` 嵌套在 `time_series` 聚合内时，不再需要 sort 字段。这是因为 sort 字段被设置为 `@timestamp`，所有 time-series 索引都按该字段预排序。如果设置该参数并将其设置为除 `@timestamp` 之外的值，会出现错误。

结果：

```json
{
  "aggregations": {
    "path": {
      "buckets": {
        "{city=Paris}": {
          "key": {
            "city": "Paris"
          },
          "doc_count": 2,
          "museum_tour": {
            "type": "Feature",
            "geometry": {
              "coordinates": [ [ 2.336389, 48.861111 ], [ 2.327, 48.86 ] ],
              "type": "LineString"
            },
            "properties": {
              "complete": true
            }
          }
        },
        "{city=Antwerp}": {
          "key": {
            "city": "Antwerp"
          },
          "doc_count": 3,
          "museum_tour": {
            "type": "Feature",
            "geometry": {
              "coordinates": [ [ 4.401384, 51.220292 ], [ 4.405819, 51.221758 ], [ 4.4052, 51.2229 ] ],
              "type": "LineString"
            },
            "properties": {
              "complete": true
            }
          }
        },
        "{city=Amsterdam}": {
          "key": {
            "city": "Amsterdam"
          },
          "doc_count": 5,
          "museum_tour": {
            "type": "Feature",
            "geometry": {
              "coordinates": [ [ 4.889187, 52.373184 ], [ 4.885057, 52.370159 ], [ 4.901618, 52.369219 ], [ 4.91235, 52.374081 ], [ 4.914722, 52.371667 ] ],
              "type": "LineString"
            },
            "properties": {
              "complete": true
            }
          }
        }
      }
    }
  }
}
```

这些结果本质上与前面的 `terms` 聚合示例相同，但结构略有不同。这里的 buckets 以 map 形式返回，key 是 TSID 的内部描述。每个 TSID 对所有带有 `time_series_dimension: true` 的字段组合都是唯一的。每个 bucket 包含一个 `key` 字段，它也是一个 map，列出该 TSID 的所有维度值；本例中只有城市名用于分组。

内部的 `museum_tour` 聚合结果包含一个 GeoJSON Feature，描述该城市中景点之间的实际路线。每个结果还包含 properties 对象；如果几何被简化到 `size` 参数指定的限制，`complete` 将为 `false`。

## 为什么要用 time-series 分组？

乍看之下，使用 `terms` 或 `time_series` 对 geo-line 分组差异不大，但两者行为上有重要区别。

time-series 索引在磁盘上以非常特定的顺序存储：它们按 time-series 维度字段预分组，并按 `@timestamp` 字段预排序。这使 `geo_line` 聚合可以得到显著优化：

- 第一个 bucket 分配的内存可以反复用于后续所有 bucket。相比非 time-series 场景中所有 bucket 并发收集所需的内存，这大幅减少内存使用。
- 不需要排序，因为数据已按 `@timestamp` 预排序。time-series 数据会自然以 `DESC` 顺序到达聚合收集器。这意味着即使指定 `sort_order: ASC`（默认值），仍然按 `DESC` 收集，然后在生成最终 `LineString` geometry 前执行高效的内存在序反转。
- `size` 参数可用于流式线简化算法。没有 time-series 时，只能截断数据，默认每个 bucket 在 10000 个文档后截断，以防止内存无界增长。这可能导致 geo-line 被截断，从而丢失重要数据。使用 time-series 时，可以运行流式线简化算法，在保持内存可控的同时维持整体几何形状。事实上，多数用例中可以将 `size` 设置得更低以节省更多内存。例如，如果 geo-line 只是绘制在具有特定分辨率的显示地图上，简化到 100 或 200 个点看起来可能一样好。这可以节省服务端内存、网络传输和客户端开销。

## 流式线简化（Streaming line simplification）

线简化（Line simplification）是减少发送到客户端并在地图 UI 中显示的最终结果大小的好方法。然而，通常这些算法会占用大量内存，需要将整个 geometry 连同简化所需的支持数据一起保存在内存中。流式线简化算法通过将内存约束在简化几何的边界内，可以在简化过程中最小化内存使用。

只有在不需要排序时才可能做到这一点：也就是通过 `time_series` 聚合、并且在 `time_series` index mode 的索引上运行时。

在这些条件下，`geo_line` 聚合会按 `size` 分配内存，并用传入文档填满该内存。一旦内存完全填满，随着新文档加入，会从线中移除文档。选择移除哪个文档时，会以对几何视觉影响最小为原则。该过程使用 Visvalingam–Whyatt 算法：基本上，具有最小三角形面积的点会被移除，该三角形由目标点及其在线中的前后两个点定义。此外，面积使用球坐标计算，以避免平面失真影响选择。

文档用 Kodiak Island 北岸示例说明线简化比线截断更好。该数据只有 209 个点，但如果将 `size` 设置为 100，截断效果非常明显：灰色线是完整的 209 点 geometry，蓝色线是前 100 个点，与原始几何非常不同。而同一 geometry 简化到 100 个点的结果中，新简化线与原始线存在偏差，但整体几何几乎相同，并且仍然清晰可辨认为 Kodiak Island 北岸。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-geo-line.html)
