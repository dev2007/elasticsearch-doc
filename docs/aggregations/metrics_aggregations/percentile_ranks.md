# 百分位排名聚合（Percentile ranks aggregation）

百分位排名聚合是一个多值指标聚合，用于计算从聚合文档中提取的一个或多个数值的百分位排名。

这些值可以来自文档中的特定数值字段或 histogram 字段。`load_time` 字段必须是数值字段。

关于近似计算、性能和内存使用，可参阅 percentiles 聚合中的[百分位通常是近似值](./percentiles#百分位通常是近似值)、压缩与执行提示相关说明。

百分位排名表示低于某个值的观测值百分比。例如，如果某个值大于或等于 95% 的观测值，则称其处于第 95 百分位排名。

假设数据包含网站加载时间，可能有如下服务协议：

- 95% 的页面加载在 500ms 内完成
- 99% 的页面加载在 600ms 内完成

## 示例

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_ranks": {
      "percentile_ranks": {
        "field": "load_time",
        "values": [ 500, 600 ]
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
    "load_time_ranks": {
      "values": {
        "500.0": 55.0,
        "600.0": 64.0
      }
    }
  }
}
```

含义：

- `500.0` 对应的百分位排名为 `55.0`
- `600.0` 对应的百分位排名为 `64.0`

由此可判断已达成了 99% 加载时间目标（600ms 阈值下有 64%？原文如此表述），但尚未达成 95% 加载时间目标。

## 键控响应（Keyed response）

默认情况下，`keyed` 为 `true`，会为每个值关联一个唯一字符串 key，并以哈希 / 对象形式返回。

设置 `keyed: false` 后，返回结果为数组：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_ranks": {
      "percentile_ranks": {
        "field": "load_time",
        "values": [ 500, 600 ],
        "keyed": false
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
    "load_time_ranks": {
      "values": [
        {
          "key": 500.0,
          "value": 55.0
        },
        {
          "key": 600.0,
          "value": 64.0
        }
      ]
    }
  }
}
```

## 脚本 / 运行时字段

如果需要对未索引的值运行聚合，可以使用运行时字段。例如，原始 `load_time` 以毫秒存储，但希望以秒为单位计算百分位排名：

```bash
GET latency/_search
{
  "size": 0,
  "runtime_mappings": {
    "load_time.seconds": {
      "type": "long",
      "script": {
        "source": "emit(doc['load_time'].value / params.timeUnit)",
        "params": {
          "timeUnit": 1000
        }
      }
    }
  },
  "aggs": {
    "load_time_ranks": {
      "percentile_ranks": {
        "values": [ 500, 600 ],
        "field": "load_time.seconds"
      }
    }
  }
}
```

## HDR 直方图（HDR histogram）

HDR Histogram（High Dynamic Range Histogram）是一种替代实现，适用于计算延迟测量值的百分位排名。

特点：

- 通常比 t-digest 实现更快
- 内存占用更大
- 通过“有效数字位数”指定固定的最坏百分比误差

例如，数据范围从 1 微秒到 1 小时，即 `3,600,000,000 microseconds`。当 histogram 设置为 3 位有效数字时：

- 对不超过 1 毫秒的值，可保持 1 微秒分辨率
- 对最大跟踪值 1 小时，可保持约 3.6 秒或更好的分辨率

使用 `hdr` 对象指定 HDR Histogram：

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_ranks": {
      "percentile_ranks": {
        "field": "load_time",
        "values": [ 500, 600 ],
        "hdr": {
          "number_of_significant_value_digits": 3
        }
      }
    }
  }
}
```

- `number_of_significant_value_digits` 指定 histogram 的值分辨率，以有效数字位数表示。
- HDRHistogram 仅支持正值；传入负值会报错。
- 如果值范围未知，不建议使用 HDRHistogram，否则可能导致高内存使用。

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少字段值的文档。默认情况下会忽略它们，也可以将其视为具有指定值。

```bash
GET latency/_search
{
  "size": 0,
  "aggs": {
    "load_time_ranks": {
      "percentile_ranks": {
        "field": "load_time",
        "values": [ 500, 600 ],
        "missing": 10
      }
    }
  }
}
```

设置 `missing: 10` 后，缺少 `load_time` 字段的文档会被当作 `load_time = 10` 处理，与真实值为 `10` 的文档落入同一处理范围。

## 参数

- `field`

  （必需，字符串）要计算百分位排名的字段，例如 `load_time`，必须是数值字段。

- `values`

  （必需，数组）要计算百分位排名的一个或多个数值数组，例如 `[500, 600]`。

- `keyed`

  （可选，布尔值）默认 `true`。为 `true` 时返回以字符串数值为 key 的对象；为 `false` 时返回 `{key, value}` 数组。

- `missing`

  （可选）定义缺少字段值的文档如何处理。默认忽略；设置后将这些文档视为指定值。

- `hdr.number_of_significant_value_digits`

  （可选，整数）使用 HDR Histogram 时的值分辨率，以有效数字位数表示。仅支持正值；值范围未知时可能导致高内存使用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-percentile-rank-aggregation.html)
