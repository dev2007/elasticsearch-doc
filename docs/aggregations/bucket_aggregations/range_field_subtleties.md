# range 字段分桶的细节（Subtleties of bucketing range fields）

## 文档会在其落入的每个桶中被计数

由于 `range` 表示多个值，在 `range` 字段上运行桶聚合可能导致同一个文档落入多个桶。这可能产生令人意外的情况，例如各个桶的 `doc_count` 总和高于匹配文档数量。

示例索引：

```bash
PUT range_index
{
  "settings": {
    "number_of_shards": 2
  },
  "mappings": {
    "properties": {
      "expected_attendees": {
        "type": "integer_range"
      },
      "time_frame": {
        "type": "date_range",
        "format": "yyyy-MM-dd||epoch_millis"
      }
    }
  }
}
```

```bash
PUT range_index/_doc/1?refresh
{
  "expected_attendees" : {
    "gte" : 10,
    "lte" : 20
  },
  "time_frame" : {
    "gte" : "2019-10-28",
    "lte" : "2019-11-04"
  }
}
```

该 range 比下面聚合的 interval 更宽，因此该文档会落入多个桶：

```bash
POST /range_index/_search?size=0
{
  "aggs": {
    "range_histo": {
      "histogram": {
        "field": "expected_attendees",
        "interval": 5
      }
    }
  }
}
```

由于 `interval` 是 `5`，且 `offset` 默认为 `0`，预期会得到桶 `10`、`15` 和 `20`。该 range 文档会落入这三个桶。输出片段显示：

| bucket key | doc_count |
|---:|---:|
| 10.0 | 1 |
| 15.0 | 1 |
| 20.0 | 1 |

文档不能只部分存在于某个桶中。例如，上面的文档不能在这三个桶中各计为三分之一。由于该文档的 range 落入多个桶，完整文档值也会在这些桶各自的子聚合中被完整计入。

## 查询边界不是聚合过滤器（Query bounds are not aggregation filters）

当查询对被聚合的字段进行过滤时，也可能出现意外行为。文档可能匹配查询，但其 range 的一个或两个端点仍位于查询范围之外。

对上面文档执行如下聚合：

```bash
POST /range_index/_search?size=0
{
  "query": {
    "range": {
      "time_frame": {
        "gte": "2019-11-01",
        "format": "yyyy-MM-dd"
      }
    }
  },
  "aggs": {
    "november_data": {
      "date_histogram": {
        "field": "time_frame",
        "calendar_interval": "day",
        "format": "yyyy-MM-dd"
      }
    }
  }
}
```

尽管查询只考虑 11 月的日期，聚合仍生成 8 个桶：10 月 4 个，11 月 4 个。原因是聚合基于所有匹配文档的完整 range 计算，而不是按查询边界裁剪 range。

输出中的 8 个桶为：

| key_as_string | key |
|:--|--:|
| 2019-10-28 | 1572220800000 |
| 2019-10-29 | 1572307200000 |
| 2019-10-30 | 1572393600000 |
| 2019-10-31 | 1572480000000 |
| 2019-11-01 | 1572566400000 |
| 2019-11-02 | 1572652800000 |
| 2019-11-03 | 1572739200000 |
| 2019-11-04 | 1572825600000 |

根据具体用例，可以使用 `CONTAINS` 查询将文档限制为完全落在查询范围内的文档。在本示例中，该文档不会被包含，聚合结果将为空。

另一种选择是在聚合之后过滤桶，适用于“文档应被计数，但越界数据可以安全忽略”的场景。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-range-field-note.html)
