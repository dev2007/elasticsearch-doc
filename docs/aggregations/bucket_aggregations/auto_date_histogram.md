# 自动间隔日期直方图聚合（Auto-interval date histogram aggregation）

一种多桶聚合，类似于 `date_histogram` 聚合。不同之处在于：它不提供固定的 `interval` 作为每个桶的宽度，而是提供一个**目标桶数量**，由 Elasticsearch 自动选择最合适的桶间隔，以尽量达到该目标。

- 返回的桶数量总是**小于或等于**请求的目标桶数量。
- `buckets` 字段是可选的，如果不指定，默认返回 **10 个桶**。

## 请求 10 个桶的目标

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "auto_date_histogram": {
        "field": "date",
        "buckets": 10
      }
    }
  }
}
```

## 键（Keys）

在 Elasticsearch 内部，日期以 64 位数字表示，即从 epoch 起算的毫秒时间戳。这些时间戳会作为桶的 `key` 返回。`key_as_string` 是同一个时间戳按照 `format` 参数格式化后的日期字符串。

如果没有指定 `format`，则使用字段映射中指定的第一个日期格式。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sales_over_time": {
      "auto_date_histogram": {
        "field": "date",
        "buckets": 5,
        "format": "yyyy-MM-dd"
      }
    }
  }
}
```

响应如下：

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
      ],
      "interval": "1M"
    }
  }
}
```

## 间隔（Intervals）

返回的桶间隔是根据聚合收集到的数据选择的，目的是让返回的桶数量小于或等于请求的桶数量。

可能返回的间隔包括：

- 秒：以 1、5、10 和 30 的倍数
- 分钟：以 1、5、10 和 30 的倍数
- 小时：以 1、3 和 12 的倍数
- 天：以 1 和 7 的倍数
- 月：以 1 和 3 的倍数
- 年：以 1、5、10、20、50 和 100 的倍数

:::note 提示
在最坏情况下，如果按天分桶的数量仍然远多于请求的桶数量，返回桶数可能只有请求桶数的 1/7。
:::

## 时区（Time zone）

Elasticsearch 中日期时间以 UTC 存储。默认情况下，所有分桶和取整也都在 UTC 下完成。可以使用 `time_zone` 参数指定不同的时区进行分桶。

时区可以是：

- ISO 8601 UTC 偏移，例如 `+01:00` 或 `-08:00`
- TZ 数据库中的时区 ID，例如 `America/Los_Angeles`

假设已索引以下文档：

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
PUT my-index-000001/_doc/3?refresh
{
  "date": "2015-10-01T02:30:00Z"
}
```

默认 UTC 查询：

```bash
GET my-index-000001/_search?size=0
{
  "aggs": {
    "by_day": {
      "auto_date_histogram": {
        "field":     "date",
        "buckets" : 3
      }
    }
  }
}
```

如果没有指定时区，则使用 UTC。返回三个 1 小时桶，从 2015 年 10 月 1 日的 UTC 午夜开始：

```json
{
  ...
  "aggregations": {
    "by_day": {
      "buckets": [
        {
          "key_as_string": "2015-10-01T00:00:00.000Z",
          "key": 1443657600000,
          "doc_count": 1
        },
        {
          "key_as_string": "2015-10-01T01:00:00.000Z",
          "key": 1443661200000,
          "doc_count": 1
        },
        {
          "key_as_string": "2015-10-01T02:00:00.000Z",
          "key": 1443664800000,
          "doc_count": 1
        }
      ],
      "interval": "1h"
    }
  }
}
```

如果指定 `time_zone` 为 `-01:00`，午夜会比 UTC 午夜早一小时开始。

```bash
GET my-index-000001/_search?size=0
{
  "aggs": {
    "by_day": {
      "auto_date_histogram": {
        "field":     "date",
        "buckets" : 3,
        "time_zone": "-01:00"
      }
    }
  }
}
```

此时仍返回三个 1 小时桶，但第一个桶从 2015 年 9 月 30 日晚上 11:00 开始，因为这是指定时区下的本地桶起始时间：

```json
{
  ...
  "aggregations": {
    "by_day": {
      "buckets": [
        {
          "key_as_string": "2015-09-30T23:00:00.000-01:00",
          "key": 1443657600000,
          "doc_count": 1
        },
        {
          "key_as_string": "2015-10-01T00:00:00.000-01:00",
          "key": 1443661200000,
          "doc_count": 1
        },
        {
          "key_as_string": "2015-10-01T01:00:00.000-01:00",
          "key": 1443664800000,
          "doc_count": 1
        }
      ],
      "interval": "1h"
    }
  }
}
```

`key_as_string` 表示指定时区中每一天的午夜。

:::warning 警告
使用遵循夏令时（DST）变化的时区时，靠近 DST 切换点的桶大小可能与相邻桶略有不同。例如 CET 时区在 2016 年 3 月 27 日凌晨 2 点，时钟向前拨快 1 小时到本地时间凌晨 3 点。如果聚合结果是按天分桶，覆盖当天的桶将只包含 23 小时的数据，而其他桶通常是 24 小时。对于 `12h` 这样更短的间隔也是如此：在 3 月 27 日上午 DST 切换发生时，只会产生一个 11 小时的桶。
:::

## minimum_interval 参数

`minimum_interval` 允许调用方指定使用的最小取整间隔。这可以让收集过程更高效，因为聚合不会尝试低于 `minimum_interval` 的间隔进行取整。

接受的单位包括：

- `year`
- `month`
- `day`
- `hour`
- `minute`
- `second`

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sale_date": {
      "auto_date_histogram": {
        "field": "date",
        "buckets": 10,
        "minimum_interval": "minute"
      }
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义缺少值的文档应如何处理。默认情况下，缺少值的文档会被忽略；也可以将其视为具有某个指定值。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "sale_date": {
      "auto_date_histogram": {
        "field": "date",
        "buckets": 10,
        "missing": "2000/01/01"
      }
    }
  }
}
```

`publish_date` 字段中没有值的文档，会与值为 `2000-01-01` 的文档落入同一个桶。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-autodatehistogram-aggregation.html)
