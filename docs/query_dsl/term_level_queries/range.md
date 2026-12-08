# Range 查询（Range query）

`range` 查询返回包含指定范围内词项的文档。

## 示例

以下搜索返回 `age` 字段包含 10 到 20 之间词项的文档：

```bash
GET /_search
{
  "query": {
    "range": {
      "age": {
        "gte": 10,
        "lte": 20,
        "boost": 2.0
      }
    }
  }
}
```

## 顶层参数

- `<field>`

  （必需，对象）要搜索的字段。

`<field>` 的参数：

- `gt`（可选）：大于
- `gte`（可选）：大于等于
- `lt`（可选）：小于
- `lte`（可选）：小于等于

- `format`

  （可选，字符串）用于转换查询中日期值的日期格式。默认使用 `<field>` 映射中提供的日期格式，此参数会覆盖映射格式。如果格式或日期值不完整，range 查询会用默认值替换缺失的日期组件。

- `relation`

  （可选，字符串）表示 range 查询如何匹配 range 字段的值：

  - `INTERSECTS`（默认）：匹配字段范围值与查询范围有交集的文档。
  - `CONTAINS`：匹配字段范围值完全包含查询范围的文档。
  - `WITHIN`：匹配字段范围值完全位于查询范围内的文档。

- `time_zone`

  （可选，字符串）用于将查询中的日期值转换为 UTC 的 UTC 偏移量或 IANA 时区。有效值包括 ISO 8601 UTC 偏移量（如 `+01:00`、`-08:00`）和 IANA 时区 ID（如 `America/Los_Angeles`）。

  `time_zone` 不影响 date math 值 `now`（始终是 UTC 当前系统时间），但会转换基于 `now` 与 date math 舍入计算出的日期，例如 `now/d`。

- `boost`

  （可选，浮点数）降低或提高查询的相关性评分，默认 `1.0`。`0` 到 `1.0` 降低评分，大于 `1.0` 提高评分。

## 对 text 和 keyword 字段使用 range 查询

如果 `search.allow_expensive_queries` 设为 `false`，对 `text` 或 `keyword` 字段的 range 查询不会执行。

## 对 date 字段使用 range 查询

当 `<field>` 是 date 类型时，可以在 `gt`、`gte`、`lt`、`lte` 中使用 date math。以下搜索返回 `timestamp` 在今天与昨天之间的文档：

```bash
GET /_search
{
  "query": {
    "range": {
      "timestamp": {
        "gte": "now-1d/d",
        "lte": "now/d"
      }
    }
  }
}
```

## 缺失日期组件

对于 range 查询和 date range 聚合，Elasticsearch 用以下默认值替换缺失的日期组件：

| 日期组件 | 默认值 |
|---|---|
| `MONTH_OF_YEAR` | `01` |
| `DAY_OF_MONTH` | `01` |
| `HOUR_OF_DAY` | `23` |
| `MINUTE_OF_HOUR` | `59` |
| `SECOND_OF_MINUTE` | `59` |
| `NANO_OF_SECOND` | `999_999_999` |

缺失的年份组件不会被替换。例如格式为 `yyyy-MM` 时，`gt` 值 `2099-12` 会转换为：

```text
2099-12-01T23:59:59.999_999_999Z
```

## 数值型日期范围值

- 未指定日期格式且 range 查询目标是 date 字段时，数值会被解释为自 epoch 以来的毫秒数。
- 如果数值表示年份（如 `2020`），必须作为字符串传递（如 `"2020"`），字符串会按默认格式或 `format` 解析。

## Date math 与舍入

Elasticsearch 对参数中的 date math 值按如下方式舍入：

- `gt`：向上舍入到未被舍入日期覆盖的第一毫秒。例如 `2014-11-18||/M` → `2014-12-01T00:00:00.000`，排除整个 11 月。
- `gte`：向下舍入到第一毫秒。例如 `2014-11-18||/M` → `2014-11-01T00:00:00.000`，包含整个 11 月。
- `lt`：向下舍入到舍入值之前的最后一毫秒。例如 `2014-11-18||/M` → `2014-10-31T23:59:59.999`，排除整个 11 月。
- `lte`：向上舍入到舍入间隔内的最后一毫秒。例如 `2014-11-18||/M` → `2014-11-30T23:59:59.999`，包含整个 11 月。

## 使用 time_zone 的示例

```bash
GET /_search
{
  "query": {
    "range": {
      "timestamp": {
        "time_zone": "+01:00",
        "gte": "2020-01-01T00:00:00",
        "lte": "now"
      }
    }
  }
}
```

`"time_zone": "+01:00"` 表示日期值使用 UTC 偏移量 `+01:00`。此时 `2020-01-01T00:00:00` 会被转换为 `2019-12-31T23:00:00 UTC`。`time_zone` 不影响 `now` 值。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-range-query.html)
