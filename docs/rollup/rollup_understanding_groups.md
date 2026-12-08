# 理解分组（Understanding groups）

此功能自 8.11.0 起已弃用，Rollup 将在未来版本中移除，请迁移到降采样。

为保持灵活性，Rollup 任务基于未来查询可能如何使用数据来定义。传统系统会强制管理员决定汇总哪些指标以及按什么间隔，例如按小时汇总 cpu_time 平均值。这很受限：如果以后想按小时查看 cpu_time 平均值并按 host_name 分区，就没办法了。

当然，管理员可以决定按小时汇总 `[hour, host]` 元组，但随着分组键数量增加，需要配置的元组数量也会增加；而且这些 `[hour, host]` 元组只对小时汇总有用，日、周、月汇总都需要新配置。

Elasticsearch 的 Rollup 任务不是让管理员提前决定汇总哪些具体元组，而是根据哪些分组可能对未来查询有用来配置。例如下面的配置：

```json
"groups": {
  "date_histogram": {
    "field": "timestamp",
    "fixed_interval": "1h",
    "delay": "7d"
  },
  "terms": {
    "fields": ["hostname", "datacenter"]
  },
  "histogram": {
    "fields": ["load", "net_in", "net_out"],
    "interval": 5
  }
}
```

允许在 `timestamp` 字段上使用 date_histogram，在 `hostname` 和 `datacenter` 字段上使用 terms 聚合，在 `load`、`net_in`、`net_out` 任一字段上使用 histogram。

重要的是，这些聚合和字段可以任意组合。下面的聚合：

```json
"aggs": {
  "hourly": {
    "date_histogram": {
      "field": "timestamp",
      "fixed_interval": "1h"
    },
    "aggs": {
      "host_names": {
        "terms": {
          "field": "hostname"
        }
      }
    }
  }
}
```

与下面这个一样有效：

```json
"aggs": {
  "hourly": {
    "date_histogram": {
      "field": "timestamp",
      "fixed_interval": "1h"
    },
    "aggs": {
      "data_center": {
        "terms": {
          "field": "datacenter"
        }
      },
      "aggs": {
        "host_names": {
          "terms": {
            "field": "hostname"
          }
        },
        "aggs": {
          "load_values": {
            "histogram": {
              "field": "load",
              "interval": 5
            }
          }
        }
      }
    }
  }
}
```

注意第二个聚合不仅更大，还交换了 `hostname` terms 聚合的位置，说明聚合顺序对 rollup 无关紧要。类似地，虽然汇总数据时必须有 date_histogram，但查询时并不要求使用它（尽管经常使用）。例如下面对 Rollup Search 是有效的聚合：

```json
"aggs": {
  "host_names": {
    "terms": {
      "field": "hostname"
    }
  }
}
```

因此，为任务配置分组时，应思考以后希望在查询中如何分区数据，然后把这些字段包含进配置。由于 Rollup Search 允许分组字段任意顺序和组合，只需判断某字段以后是否适合聚合，以及希望如何使用它（terms、histogram 等）。

## 日历间隔与固定间隔

每个 rollup 任务必须有一个定义了间隔的 date histogram 分组。Elasticsearch 同时理解日历间隔和固定间隔。固定间隔容易理解，例如 60s 就是 60 秒；但 1M 是什么意思？一个月的时长取决于具体是哪个月，有些月更长或更短。这就是日历间隔，其时长取决于上下文，还会受闰秒、闰年等影响。

这一点很重要，因为 rollup 生成的桶采用日历或固定间隔，限制了以后如何查询它们。建议坚持使用固定间隔，因为它们更容易理解，查询时也更灵活。它会在闰事件时引入一些漂移，并且必须把「月」按固定数量（30 天）而非实际日历长度考虑，但通常比在查询时处理日历单位更简单。

单位的倍数始终是「固定」的，例如 2h 始终是 7200 秒。单个单位可能是固定或日历，取决于单位：

| 单位 | 日历 | 固定 |
|---|---|---|
| 毫秒 | 不适用 | 1ms、10ms 等 |
| 秒 | 不适用 | 1s、10s 等 |
| 分钟 | 1m | 2m、10m 等 |
| 小时 | 1h | 2h、10h 等 |
| 天 | 1d | 2d、10d 等 |
| 周 | 1w | 不适用 |
| 月 | 1M | 不适用 |
| 季度 | 1q | 不适用 |
| 年 | 1y | 不适用 |

对于同时有固定和日历形式的单位，可能需要用下一个更小的单位表示数量。例如想要固定天（而非日历天），应指定 `24h` 而不是 `1d`；想要固定小时，指定 `60m` 而不是 `1h`。因为单数量表示日历时间，会限制以后只能按日历时间查询。

## 异构索引的分组限制

以前 Rollup 处理异构映射（多个不相关/不重叠的映射）有限制，建议为每种数据「类型」配置单独任务，例如为每个启用的 Beats 模块配置一个任务（process 一个、filesystem 一个等）。这一建议源于内部实现细节，使用单个「合并」任务可能导致文档计数不正确。

该限制已缓解。从 6.4.0 起，最佳实践是把所有 rollup 配置合并到单个任务中。

例如，如果索引有两类文档：

```json
{
  "timestamp": 1516729294000,
  "temperature": 200,
  "voltage": 5.2,
  "node": "a"
}
```

和：

```json
{
  "timestamp": 1516729294000,
  "price": 123,
  "title": "Foo"
}
```

最佳实践是把它们合并到一个覆盖两种文档类型的 rollup 任务中：

```http
PUT _rollup/job/combined
{
  "index_pattern": "data-*",
  "rollup_index": "data_rollup",
  "cron": "*/30 * * * * ?",
  "page_size": 1000,
  "groups": {
    "date_histogram": {
      "field": "timestamp",
      "fixed_interval": "1h",
      "delay": "7d"
    },
    "terms": {
      "fields": ["node", "title"]
    }
  },
  "metrics": [
    {
      "field": "temperature",
      "metrics": ["min", "max", "sum"]
    },
    {
      "field": "price",
      "metrics": ["avg"]
    }
  ]
}
```

## 文档计数与重叠任务

以前由于同样的内部实现细节，「重叠」任务配置也存在文档计数问题：如果两个 Rollup 任务保存到同一索引，且一个任务是另一个的子集，某些聚合排列下文档计数可能不正确。该问题也已在 6.4.0 中消除。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/rollup-understanding-groups.html)
