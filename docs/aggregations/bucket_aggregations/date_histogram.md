# 日期直方图聚合（Date histogram aggregation）

这种多桶聚合类似于普通的[直方图聚合](/aggregations/bucket_aggregations/histogram)，但只能用于日期或日期范围值。由于日期在 Elasticsearch 内部以 long 值表示，因此也可以对日期使用普通的 `histogram`，但精度较低。两个 API 的主要区别在于，此处可以使用日期 / 时间表达式指定间隔。基于时间的数据需要特殊支持，因为基于时间的间隔并不总是固定长度。

与直方图一样，值会**向下取整**到最接近的桶。例如，如果间隔是日历日，`2020-01-03T07:00:01Z` 会被取整为 `2020-01-03T00:00:00Z`。值的取整方式如下：

```text
bucket_key = Math.floor(value / interval) * interval
```

## 日历间隔与固定间隔（Calendar and fixed intervals）

配置日期直方图聚合时，间隔可以用两种方式指定：日历感知时间间隔（calendar-aware time intervals）和固定时间间隔（fixed time intervals）。

日历感知间隔能够理解夏令时会改变特定日期的长度、月份有不同的天数，以及闰秒可能被加到某一年。

相比之下，固定间隔始终是 SI 单位的倍数，不会因日历上下文而变化。

### 日历间隔（Calendar intervals）

日历感知间隔通过 `calendar_interval` 参数配置。可以用单位名称（如 `month`）或单个单位数量（如 `1M`）指定日历间隔。例如，`day` 和 `1d` 是等价的。不支持多个数量，例如 `2d`。

可接受的日历间隔有：

- `minute`、`1m`

  所有分钟都从 00 秒开始。一分钟是指指定时区中第一分钟的 00 秒到下一分钟的 00 秒之间的间隔，会补偿中间出现的任何闰秒，使该小时经过的分钟数和秒数在开始和结束时相同。

- `hour`、`1h`

  所有小时都从 00 分 00 秒开始。一小时（1h）是指指定时区中第一个小时的 00:00 到下一个小时的 00:00 之间的间隔，会补偿中间出现的任何闰秒。

- `day`、`1d`

  所有天都从尽可能早的时间开始，通常是 00:00:00（午夜）。一天（1d）是指指定时区中某一天的开始到下一天的开始之间的间隔，会补偿中间的任何时间变化。

- `week`、`1w`

  一周是指指定时区中从星期的开始 `day_of_week:hour:minute:second` 到下一周同一星期和同一时间之间的间隔。

- `month`、`1M`

  一个月是指指定时区中某月的开始日和当天时间到次月同一日和当天时间之间的间隔，使月初的日期和当天时间在开始和结束时相同。注意，如果使用[长于一个月的 `offset`](#日历间隔上的长偏移)，日期可能不同。

- `quarter`、`1q`

  一个季度是指某月的开始日和当天时间到三个月后同一日和当天时间之间的间隔，使月初的日期和当天时间在开始和结束时相同。

- `year`、`1y`

  一年是指指定时区中某月的开始日和当天时间到次年同一日和当天时间之间的间隔，使日期和时间在开始和结束时相同。

#### 日历间隔示例

以下示例请求以日历时间为单位的月度桶间隔：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      }
    }
  }
}
```

如果尝试使用日历单位的倍数，聚合会失败，因为只支持单个日历单位：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "2d"
      }
    }
  }
}
```

返回错误：

```json
{"error":{"root_cause":[...],"type":"x_content_parse_exception","reason":"[1:82] [date_histogram] failed to parse field [calendar_interval]","caused_by":{"type":"illegal_argument_exception","reason":"The supplied interval [2d] could not be parsed as a calendar interval."}}}
```

### 固定间隔（Fixed intervals）

固定间隔通过 `fixed_interval` 参数配置。

与日历感知间隔不同，固定间隔是固定数量的 SI 单位，无论落在日历的哪个位置都不会偏离。一秒始终由 `1000ms` 组成。这使得固定间隔可以用受支持单位的任意倍数指定。

但这也意味着固定间隔无法表达月份等其他单位，因为一个月的时长不是固定量。尝试指定月份或季度等日历间隔会抛出异常。

固定间隔可接受的单位有：

- 毫秒（`ms`）

  一毫秒。这是一个非常非常小的间隔。

- 秒（`s`）

  定义为 1000 毫秒。

- 分钟（`m`）

  定义为 60 秒（60000 毫秒）。所有分钟都从 00 秒开始。

- 小时（`h`）

  定义为 60 分钟（3600000 毫秒）。所有小时都从 00 分 00 秒开始。

- 天（`d`）

  定义为 24 小时（86400000 毫秒）。所有天都从尽可能早的时间开始，通常是 00:00:00（午夜）。

#### 固定间隔示例

如果尝试重现前面的“月” `calendar_interval`，可以用 30 个固定天来近似：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "fixed_interval": "30d"
      }
    }
  }
}
```

但如果使用不受支持的日历单位（如周），则会抛出异常：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "fixed_interval": "2w"
      }
    }
  }
}
```

返回错误：

```json
{"error":{"root_cause":[...],"type":"x_content_parse_exception","reason":"[1:82] [date_histogram] failed to parse field [fixed_interval]","caused_by":{"type":"illegal_argument_exception","reason":"failed to parse setting [date_histogram.fixedInterval] with value [2w] as a time value: unit is missing or unrecognized"}}}
```

## 日期直方图使用说明

在所有情况下，当指定的结束时间不存在时，实际结束时间是该指定结束时间之后最近可用的时间。

广泛分布的应用还必须考虑一些特殊情况，例如某些国家在凌晨 12:01 开始和结束夏令时，导致每年有一次星期日只有一分钟，随后又多出星期六的 59 分钟；还有些国家决定跨越国际日期变更线。遇到这种情况时，不规则时区偏移反而显得简单了。

一如既往，严格的测试（尤其是围绕时间变更事件的测试）将确保你指定的时间间隔符合预期。

为避免意外结果，所有相连的服务器和客户端都必须与可靠的网络时间服务同步。

不支持小数时间值，但可以通过切换到另一个时间单位来解决（例如 `1.5h` 可以改为 `90m`）。

也可以使用[时间单位](/rest_apis/api_convention/common_options#时间单位)解析所支持的缩写来指定时间值。

## 键（Keys）

在内部，日期表示为 64 位数字，表示自 epoch（1970 年 1 月 1 日 UTC 午夜）以来的毫秒时间戳。这些时间戳作为桶的 `key` 返回。`key_as_string` 是使用 `format` 参数规范将同一时间戳转换为格式化日期字符串的结果。

如果没有指定 `format`，则使用字段映射中指定的第一个[日期格式](/mapping/field_data_types/date)。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M",
        "format": "yyyy-MM-dd"
      }
    }
  }
}
```

支持表达性日期[格式模式](/aggregations/bucket_aggregations/date_range)。

响应：

```json
{
  ...
  "aggregations": {
    "sales_over_time": {
      "buckets": [
        {
          "key_as_string": "2015-01-01",
          "key": 1420070400000,
          "doc_count": 3
        },
        {
          "key_as_string": "2015-02-01",
          "key": 1422748800000,
          "doc_count": 2
        },
        {
          "key_as_string": "2015-03-01",
          "key": 1425168000000,
          "doc_count": 2
        }
      ]
    }
  }
}
```

## 时区（Time zone）

Elasticsearch 以协调世界时（UTC）存储日期时间。默认情况下，所有分桶和取整也在 UTC 下完成。可以使用 `time_zone` 参数指定分桶使用不同的时区。

指定时区时，使用以下逻辑确定文档所属的桶：

```text
bucket_key = localToUtc(Math.floor(utcToLocal(value) / interval) * interval)
```

例如，如果间隔是日历日且时区为 `America/New_York`，则日期值 `2020-01-03T01:00:01Z` 的处理过程如下：

1. 转换为 EST：`2020-01-02T20:00:01`
2. 向下取整到最近的间隔：`2020-01-02T00:00:00`
3. 转换回 UTC：`2020-01-02T05:00:00Z`

为该桶生成 `key_as_string` 时，key 值以 `America/New_York` 时间存储，因此显示为 `"2020-01-02T00:00:00"`。

时区可以指定为 ISO 8601 UTC 偏移（如 `+01:00` 或 `-08:00`），也可以指定为 IANA 时区 ID（如 `America/Los_Angeles`）。

请看以下示例：

```bash
PUT my-index-000001/_doc/1?refresh
{
  "date": "2015-10-01T00:30:00Z"
}
```

```bash
PUT my-index-000001/_doc/2?refresh
{
  "date": "2015-10-01T01:30:00Z"
}
```

```bash
GET my-index-000001/_search?size=0
{
  "aggs": {
    "by_day": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "day"
      }
    }
  }
}
```

如果不指定时区，则使用 UTC。这会使两个文档都落入同一个从 2015 年 10 月 1 日 UTC 午夜开始的日桶：

```json
{
  ...
  "aggregations": {
    "by_day": {
      "buckets": [
        {
          "key_as_string": "2015-10-01T00:00:00.000Z",
          "key": 1443657600000,
          "doc_count": 2
        }
      ]
    }
  }
}
```

如果指定 `time_zone` 为 `-01:00`，该时区的午夜比 UTC 午夜早一小时：

```bash
GET my-index-000001/_search?size=0
{
  "aggs": {
    "by_day": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "day",
        "time_zone": "-01:00"
      }
    }
  }
}
```

此时第一个文档落入 2015 年 9 月 30 日的桶，第二个文档落入 2015 年 10 月 1 日的桶：

```json
{
  ...
  "aggregations": {
    "by_day": {
      "buckets": [
        {
          "key_as_string": "2015-09-30T00:00:00.000-01:00",
          "key": 1443574800000,
          "doc_count": 1
        },
        {
          "key_as_string": "2015-10-01T00:00:00.000-01:00",
          "key": 1443661200000,
          "doc_count": 1
        }
      ]
    }
  }
}
```

`key_as_string` 值表示指定时区中每一天的午夜。

:::warning 警告
许多时区会因夏令时调整时钟。靠近这些变化时刻的桶，其大小可能与 `calendar_interval` 或 `fixed_interval` 所期望的略有不同。例如，考虑 CET 时区的夏令时开始：2016 年 3 月 27 日凌晨 2 点，时钟向前拨快 1 小时到本地时间凌晨 3 点。如果使用 `day` 作为 `calendar_interval`，覆盖当天的桶将只包含 23 小时的数据，而其他桶通常是 24 小时。对于更短的间隔也是如此，例如 `fixed_interval` 为 `12h` 时，在 3 月 27 日上午夏令时切换发生时，只会产生一个 11 小时的桶。
:::

## 偏移量（Offset）

使用 `offset` 参数可按指定的正值 `+` 或负值 `-` 时长修改每个桶的起始值，例如 `1h` 表示一小时，`1d` 表示一天。更多可能的时长选项请参阅[时间单位](/rest_apis/api_convention/common_options#时间单位)。

例如，使用 `day` 间隔时，每个桶从午夜到午夜。将 `offset` 参数设为 `+6h` 后，每个桶改为从早上 6 点到次日早上 6 点。

```bash
PUT my-index-000001/_doc/1?refresh
{
  "date": "2015-10-01T05:30:00Z"
}
```

```bash
PUT my-index-000001/_doc/2?refresh
{
  "date": "2015-10-01T06:30:00Z"
}
```

```bash
GET my-index-000001/_search?size=0
{
  "aggs": {
    "by_day": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "day",
        "offset": "+6h"
      }
    }
  }
}
```

上述请求不会创建从午夜开始的单个桶，而是将文档分组到从早上 6 点开始的桶中：

```json
{
  ...
  "aggregations": {
    "by_day": {
      "buckets": [
        {
          "key_as_string": "2015-09-30T06:00:00.000Z",
          "key": 1443592800000,
          "doc_count": 1
        },
        {
          "key_as_string": "2015-10-01T06:00:00.000Z",
          "key": 1443679200000,
          "doc_count": 1
        }
      ]
    }
  }
}
```

每个桶的起始 `offset` 在计算完 `time_zone` 调整后计算。

### 日历间隔上的长偏移（Long offsets over calendar intervals）

通常会使用小于 `calendar_interval` 的单位作为偏移量。例如，间隔为天时使用小时作为偏移，或间隔为月时使用天作为偏移。如果日历间隔始终是标准长度，或者偏移小于日历间隔的一个单位（例如 `days` 小于 `+24h`，月份小于 `+28d`），那么每个桶都会有一个重复的起始时间。例如 `days` 使用 `+6h` 会导致所有桶都在每天早上 6 点开始。但 `+30h` 也会使桶从早上 6 点开始，只是在跨越从标准时间切换到夏令时（或相反）的那天除外。

这种情况在月份上更为明显，因为每个月至少与相邻某个月的长度不同。为了说明这一点，假设有 8 个文档，每个文档的日期字段都是 2022 年 1 月至 8 月这八个月中每月的第 20 天。

当按日历间隔为月查询日期直方图时，响应每月返回一个桶，每个桶包含一个文档。每个桶的 key 以该月第一天命名，再加上任意偏移。例如，`+19d` 的偏移会产生类似 `2022-01-20` 的桶名：

```json
"buckets":[
  {"key_as_string":"2022-01-20","key":1642636800000,"doc_count":1},
  {"key_as_string":"2022-02-20","key":1645315200000,"doc_count":1},
  {"key_as_string":"2022-03-20","key":1647734400000,"doc_count":1},
  {"key_as_string":"2022-04-20","key":1650412800000,"doc_count":1},
  {"key_as_string":"2022-05-20","key":1653004800000,"doc_count":1},
  {"key_as_string":"2022-06-20","key":1655683200000,"doc_count":1},
  {"key_as_string":"2022-07-20","key":1658275200000,"doc_count":1},
  {"key_as_string":"2022-08-20","key":1660953600000,"doc_count":1}
]
```

将偏移增加到 `+20d`，每个文档会出现在上个月的桶中，所有桶的 key 照常以月中同一天结尾。但进一步增加到 `+28d`，原本是 2 月的桶变成了 `"2022-03-01"`：

```json
"buckets":[
  {"key_as_string":"2021-12-29","key":1640736000000,"doc_count":1},
  {"key_as_string":"2022-01-29","key":1643414400000,"doc_count":1},
  {"key_as_string":"2022-03-01","key":1646092800000,"doc_count":1},
  {"key_as_string":"2022-03-29","key":1648512000000,"doc_count":1},
  {"key_as_string":"2022-04-29","key":1651190400000,"doc_count":1},
  {"key_as_string":"2022-05-29","key":1653782400000,"doc_count":1},
  {"key_as_string":"2022-06-29","key":1656460800000,"doc_count":1},
  {"key_as_string":"2022-07-29","key":1659052800000,"doc_count":1}
]
```

如果继续增大偏移，30 天的月份也会转移到下个月，这样 8 个桶中就有 3 个的日期与其他 5 个不同。事实上，如果继续下去，会出现两个文档落入同一个月的情况。原本相隔 30 天的文档可能被移入同一个 31 天的月桶中。

例如，`+50d` 时：

```json
"buckets":[
  {"key_as_string":"2022-01-20","key":1642636800000,"doc_count":1},
  {"key_as_string":"2022-02-20","key":1645315200000,"doc_count":2},
  {"key_as_string":"2022-04-20","key":1650412800000,"doc_count":2},
  {"key_as_string":"2022-06-20","key":1655683200000,"doc_count":2},
  {"key_as_string":"2022-08-20","key":1660953600000,"doc_count":1}
]
```

因此，在将 `offset` 与 `calendar_interval` 桶大小一起使用时，理解使用大于间隔大小的偏移所带来的后果始终很重要。

更多示例：

- 例如，如果希望得到一个每年从 2 月 5 日开始的年度直方图，可以使用 `year` 的 `calendar_interval` 和 `+33d` 的 `offset`，每年都会以相同方式偏移，因为该偏移只包含 1 月，而 1 月每年的长度都相同。但如果希望年份从 3 月 5 日开始，这种技术就不起作用了，因为偏移包含了每四年长度都会变化的 2 月。
- 如果你想要一个从一年中第一个月内某个日期开始的季度直方图，这是可行的；但一旦通过超过一个月的偏移把起始日期推入第二个月，所有季度就会从不同的日期开始。

## 键控响应（Keyed response）

将 `keyed` 标志设为 `true` 会将唯一的字符串 key 与每个桶关联，并以哈希而非数组的形式返回区间：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M",
        "format": "yyyy-MM-dd",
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
    "sales_over_time": {
      "buckets": {
        "2015-01-01": {
          "key_as_string": "2015-01-01",
          "key": 1420070400000,
          "doc_count": 3
        },
        "2015-02-01": {
          "key_as_string": "2015-02-01",
          "key": 1422748800000,
          "doc_count": 2
        },
        "2015-03-01": {
          "key_as_string": "2015-03-01",
          "key": 1425168000000,
          "doc_count": 2
        }
      }
    }
  }
}
```

## 脚本（Scripts）

如果文档中的数据与想要聚合的内容不完全匹配，可使用[运行时字段](/mapping/runtime)。例如，如果促销销售的收入应在销售日期的次日确认：

```bash
POST /sales/_search?size=0
{
  "runtime_mappings": {
    "date.promoted_is_tomorrow": {
      "type": "date",
      "script": """
        long date = doc['date'].value.toInstant().toEpochMilli();
        if (doc['promoted'].value) {
          date += 86400;
        }
        emit(date);
      """
    }
  },
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date.promoted_is_tomorrow",
        "calendar_interval": "1M"
      }
    }
  }
}
```

## 参数（Parameters）

可以使用 `order` 设置控制返回桶的顺序，并根据 `min_doc_count` 设置过滤返回的桶（默认情况下，返回从第一个匹配文档的桶到最后一个桶之间的所有桶）。此直方图还支持 `extended_bounds` 设置，可将直方图的边界扩展到数据本身之外，以及 `hard_bounds`，将直方图限制在指定边界内。更多信息请参阅[扩展边界](/aggregations/bucket_aggregations/histogram)和[硬边界](/aggregations/bucket_aggregations/histogram)。

### 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下会忽略它们，但也可以将它们视为具有某个值。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sale_date": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "year",
        "missing": "2000/01/01"
      }
    }
  }
}
```

`date` 字段中没有值的文档，会与值为 `2000-01-01` 的文档落入同一个桶。

### 排序（Order）

默认情况下，返回的桶按其 `key` 升序排序，但可以使用 `order` 设置控制顺序。此设置支持与[词条聚合](/aggregations/bucket_aggregations/terms)相同的 `order` 功能。

### 使用脚本按星期几聚合

当需要按星期几聚合结果时，可在一个返回星期几的[运行时字段](/mapping/runtime)上运行 `terms` 聚合：

```bash
POST /sales/_search?size=0
{
  "runtime_mappings": {
    "date.day_of_week": {
      "type": "keyword",
      "script": "emit(doc['date'].value.dayOfWeekEnum.getDisplayName(TextStyle.FULL, Locale.ENGLISH))"
    }
  },
  "aggs": {
    "day_of_week": {
      "terms": {
        "field": "date.day_of_week"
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
    "day_of_week": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "Sunday",
          "doc_count": 4
        },
        {
          "key": "Thursday",
          "doc_count": 3
        }
      ]
    }
  }
}
```

响应将包含所有以相对星期几为 key 的桶：1 表示星期一，2 表示星期二……7 表示星期日。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-datehistogram-aggregation.html)
