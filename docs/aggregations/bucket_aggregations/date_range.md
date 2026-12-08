# 日期范围聚合（Date range aggregation）

专门用于日期值的范围聚合。它与普通范围聚合的主要区别在于：

- `from` 和 `to` 值可以使用[日期数学表达式](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/common-options.html#date-math)表达；
- 可以指定 `format`，用于设置 `from` 和 `to` 响应字段的返回格式；
- 每个范围**包含 `from` 值，排除 `to` 值**。

## 示例

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "range": {
      "date_range": {
        "field": "date",
        "format": "MM-yyyy",
        "ranges": [
          { "to": "now-10M/M" },
          { "from": "now-10M/M" }
        ]
      }
    }
  }
}
```

- `{ "to": "now-10M/M" }`：早于“当前时间减去 10 个月，并向下取整到该月月初”。
- `{ "from": "now-10M/M" }`：大于或等于“当前时间减去 10 个月，并向下取整到该月月初”。

上例创建了两个范围桶：第一个桶包含所有早于 10 个月前的文档；第二个桶包含所有自 10 个月前以来的文档。

响应：

```json
{
  ...
  "aggregations": {
    "range": {
      "buckets": [
        {
          "to": 1.4436576E12,
          "to_as_string": "10-2015",
          "doc_count": 7,
          "key": "*-10-2015"
        },
        {
          "from": 1.4436576E12,
          "from_as_string": "10-2015",
          "doc_count": 0,
          "key": "10-2015-*"
        }
      ]
    }
  }
}
```

如果 `format` 或日期值不完整，日期范围聚合会使用默认值替换缺失的组件。请参阅[缺失的日期组件](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-daterange-aggregation.html#missing-date-components)。

## 参数

- `field`

  （必需，字符串）要进行日期范围分桶的日期字段，例如 `"field": "date"`。

- `ranges`

  （必需，数组）范围数组。每一项可包含 `from`、`to` 和可选的 `key`。`from` 包含在内，`to` 不包含在内。

- `format`

  （可选，字符串）`from` / `to` 响应字段的返回格式，例如 `"MM-yyyy"`。支持表达性日期格式模式，见[日期格式 / 模式](#日期格式--模式)。

- `time_zone`

  （可选，字符串）将日期从其他时区转换为 UTC，也影响日期数学表达式中的舍入。可为 ISO 8601 UTC 偏移（如 `+01:00`、`-08:00`）或 TZ 数据库中的时区 ID（如 `CET`）。

- `keyed`

  （可选，布尔值）设为 `true` 时，为每个桶关联唯一的字符串 key，并将范围作为哈希而非数组返回。默认为 `false`。

- `missing`

  （可选，字符串）定义如何处理缺少值的文档。默认忽略；也可指定默认值，将缺少该字段的文档当作具有该日期值处理。示例为 `"missing": "1976/11/30"`。

- `key`

  （可选，字符串）可为每个范围自定义桶 key。

## 缺失值（Missing values）

`missing` 参数定义如何处理缺少值的文档。默认情况下会忽略它们；也可以将它们当作具有某个值来处理。通过添加 `fieldname : value` 映射，可以为每个字段指定默认值。

```bash
POST /sales/_search?size=0
{
   "aggs": {
       "range": {
           "date_range": {
               "field": "date",
               "missing": "1976/11/30",
               "ranges": [
                  {
                    "key": "Older",
                    "to": "2016/02/01"
                  },
                  {
                    "key": "Newer",
                    "from": "2016/02/01",
                    "to": "now/d"
                  }
              ]
          }
      }
   }
}
```

`date` 字段没有值的文档会被加入 `Older` 桶，被当作日期值为 `1976-11-30` 的文档处理。

## 日期格式 / 模式（Date format/pattern）

以下内容复制自 `DateTimeFormatter`。所有 ASCII 字母都是格式模式字母，定义如下：

| 符号 | 含义 | 表示形式 | 示例 |
|:--|:--|:--|:--|
| `G` | 纪元 | 文本 | AD; Anno Domini; A |
| `u` | 年 | 年 | 2004; 04 |
| `y` | 纪元中的年 | 年 | 2004; 04 |
| `D` | 一年中的第几天 | 数字 | 189 |
| `M/L` | 一年中的第几个月 | 数字/文本 | 7; 07; Jul; July; J |
| `d` | 一月中的第几天 | 数字 | 10 |
| `Q/q` | 季度 | 数字/文本 | 3; 03; Q3; 3rd quarter |
| `Y` | 基于周的年 | 年 | 1996; 96 |
| `w` | 基于周的年中第几周 | 数字 | 27 |
| `W` | 一月中的第几周 | 数字 | 4 |
| `E` | 星期几 | 文本 | Tue; Tuesday; T |
| `e/c` | 本地化的星期几 | 数字/文本 | 2; 02; Tue; Tuesday; T |
| `F` | 一月中的第几周 | 数字 | 3 |
| `a` | 上午/下午 | 文本 | PM |
| `h` | 上午/下午的时钟小时（1-12） | 数字 | 12 |
| `K` | 上午/下午的小时（0-11） | 数字 | 0 |
| `k` | 上午/下午的时钟小时（1-24） | 数字 | 0 |
| `H` | 一天中的小时（0-23） | 数字 | 0 |
| `m` | 一小时中的分钟 | 数字 | 30 |
| `s` | 一分钟中的秒 | 数字 | 55 |
| `S` | 秒的小数部分 | 小数 | 978 |
| `A` | 一天中的毫秒 | 数字 | 1234 |
| `n` | 秒的纳秒 | 数字 | 987654321 |
| `N` | 一天中的纳秒 | 数字 | 1234000000 |
| `V` | 时区 ID | 时区 ID | America/Los_Angeles; Z; -08:30 |
| `z` | 时区名称 | 时区名称 | Pacific Standard Time; PST |
| `O` | 本地化的时区偏移 | offset-O | GMT+8; GMT+08:00; UTC-08:00; |
| `X` | 零偏移用 Z 表示的时区偏移 | offset-X | Z; -08; -0830; -08:30; -083015; -08:30:15; |
| `x` | 时区偏移 | offset-x | +0000; -08; -0830; -08:30; -083015; -08:30:15; |
| `Z` | 时区偏移 | offset-Z | +0000; -0800; -08:00; |
| `p` | 下一个填充 | 填充修饰符 | 1 |
| `'` | 文本转义 | 分隔符 | |
| `''` | 单引号 | 字面量 | `'` |
| `[` | 可选部分开始 | | |
| `]` | 可选部分结束 | | |
| `#` | 保留供将来使用 | | |
| `{` | 保留供将来使用 | | |
| `}` | 保留供将来使用 | | |

模式字母的数量决定格式：

- **文本（Text）**：文本样式由模式字母数量决定。少于 4 个字母使用 short form；正好 4 个使用 full form；正好 5 个使用 narrow form。模式字母 `L`、`c`、`q` 指定文本样式的 stand-alone form。
- **数字（Number）**：如果字母数量为 1，则使用最小位数输出且不带 padding；否则字母数量作为输出字段宽度，必要时用 0 填充。约束：`c` 和 `F` 只能指定一个；`d`、`H`、`h`、`K`、`k`、`m`、`s` 最多两个；`D` 最多三个。
- **数字/文本（Number/Text）**：如果模式字母数量为 3 或更多，使用文本规则；否则使用数字规则。
- **小数（Fraction）**：将 nano-of-second 字段输出为 fraction-of-second。nano-of-second 有 9 位，因此模式字母数量为 1 到 9。如果少于 9，则截断，只输出最高有效位。
- **年（Year）**：字母数量决定最小字段宽度，低于该宽度会使用 padding。两个字母表示精简的两位形式：打印时输出右侧两位；解析时以 2000 为基值，得到 2000 到 2099 之间的年份。小于 4 但不是 2 个字母时，负年才按 `SignStyle.NORMAL` 输出符号；否则若超过 pad width，则按 `SignStyle.EXCEEDS_PAD` 输出符号。
- **ZoneId**：输出时区 ID，例如 `Europe/Paris`。如果字母数量为两个，输出时区 ID；其他数量会抛出 `IllegalArgumentException`。
- **时区名称（Zone names）**：输出时区 ID 的显示名称。1、2 或 3 个字母输出 short name；4 个字母输出 full name；5 个或更多会抛出 `IllegalArgumentException`。
- **偏移 X 和 x（Offset X and x）**：根据字母数量格式化偏移。1 个字母只输出小时，如 `+01`，除非分钟非零，则也输出分钟，如 `+0130`。2 个字母输出小时和分钟，无冒号，如 `+0130`。3 个字母输出小时和分钟，带冒号，如 `+01:30`。4 个字母输出小时和分钟及可选秒，无冒号，如 `+013015`。5 个字母输出小时和分钟及可选秒，带冒号，如 `+01:30:15`。6 个或更多会抛出 `IllegalArgumentException`。大写 `X` 在偏移为 0 时输出 `Z`；小写 `x` 输出 `+00`、`+0000` 或 `+00:00`。
- **偏移 O（Offset O）**：根据字母数量格式化本地化偏移。1 个字母输出 short form，如 `GMT`，小时无前导零，分钟和秒非零时可选 2 位并带冒号，例如 `GMT+8`。4 个字母输出 full form，如 `GMT+08:00`。其他数量会抛出 `IllegalArgumentException`。
- **偏移 Z（Offset Z）**：1、2 或 3 个字母输出小时和分钟，无冒号，如 `+0130`；偏移为 0 时输出 `+0000`。4 个字母输出本地化偏移的 full form，等价于 `Offset-O` 的四个字母；偏移为 0 时输出相应的本地化偏移文本。5 个字母输出小时、分钟及非零时可选秒，带冒号；偏移为 0 时输出 `Z`。6 个或更多会抛出 `IllegalArgumentException`。
- **可选部分（Optional section）**：可选部分标记与调用 `DateTimeFormatterBuilder.optionalStart()` 和 `DateTimeFormatterBuilder.optionalEnd()` 完全一样。
- **填充修饰符（Pad modifier）**：修改紧随其后的模式，使其用空格 padding。pad width 由模式字母数量决定。例如 `ppH` 将 hour-of-day 左填充空格到宽度 2。
- 任何未识别字母都是错误。除 `[`、`]`、`{`、`}`、`#` 和单引号外，任何非字母字符都会直接输出。建议对希望直接输出的字符使用单引号包裹，以避免未来变更影响应用。

## date range 聚合中的时区

可以通过 `time_zone` 参数将日期从另一个时区转换为 UTC。

时区可以指定为：

- ISO 8601 UTC 偏移，例如 `+01:00` 或 `-08:00`
- TZ 数据库中的时区 ID

`time_zone` 参数也会应用于日期数学表达式中的舍入。例如，要以 CET 时区舍入到一天开始，可以使用：

```bash
POST /sales/_search?size=0
{
   "aggs": {
       "range": {
           "date_range": {
               "field": "date",
               "time_zone": "CET",
               "ranges": [
                  { "to": "2016/02/01" },
                  { "from": "2016/02/01", "to" : "now/d" },
                  { "from": "now/d" }
              ]
          }
      }
   }
}
```

- `"2016/02/01"` 会被转换为 `2016-02-01T00:00:00.000+01:00`。
- `now/d` 会被舍入到 CET 时区的当天开始。

## 键控响应（Keyed response）

将 `keyed` 标志设为 `true`，会为每个桶关联唯一的字符串 key，并将范围作为哈希而非数组返回。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "range": {
      "date_range": {
        "field": "date",
        "format": "MM-yyy",
        "ranges": [
          { "to": "now-10M/M" },
          { "from": "now-10M/M" }
        ],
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
    "range": {
      "buckets": {
        "*-10-2015": {
          "to": 1.4436576E12,
          "to_as_string": "10-2015",
          "doc_count": 7
        },
        "10-2015-*": {
          "from": 1.4436576E12,
          "from_as_string": "10-2015",
          "doc_count": 0
        }
      }
    }
  }
}
```

也可以为每个范围自定义 key：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "range": {
      "date_range": {
        "field": "date",
        "format": "MM-yyy",
        "ranges": [
          { "from": "01-2015", "to": "03-2015", "key": "quarter_01" },
          { "from": "03-2015", "to": "06-2015", "key": "quarter_02" }
        ],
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
    "range": {
      "buckets": {
        "quarter_01": {
          "from": 1.4200704E12,
          "from_as_string": "01-2015",
          "to": 1.425168E12,
          "to_as_string": "03-2015",
          "doc_count": 5
        },
        "quarter_02": {
          "from": 1.425168E12,
          "from_as_string": "03-2015",
          "to": 1.4331168E12,
          "to_as_string": "06-2015",
          "doc_count": 2
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-daterange-aggregation.html)
