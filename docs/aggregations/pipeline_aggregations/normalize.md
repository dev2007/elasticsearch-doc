# 归一化聚合（Normalize aggregation）

`normalize` 是一种父级管道聚合，用于计算某个桶值的特定归一化 / 重缩放值。无法归一化的值会使用 `skip` gap policy 跳过。

## 语法

```json
{
  "normalize": {
    "buckets_path": "normalized",
    "method": "percent_of_sum"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）要归一化的桶路径。

- `method`

  （必需，字符串）要应用的归一化方法。

- `format`

  （可选，字符串）输出值的 Java `DecimalFormat` 格式。如果指定，格式化后的值会返回在聚合的 `value_as_string` 属性中，默认为 `null`。

## 归一化方法（Methods）

所有方法示例均基于以下原始桶值：

```text
[5, 5, 10, 50, 10, 20]
```

### rescale_0_1

将数据重缩放为：最小值为 0，最大值为 1，其余值线性归一。

```text
x' = (x - min_x) / (max_x - min_x)
```

示例输出：`[0, 0, .1111, 1, .1111, .3333]`

### rescale_0_100

将数据重缩放为：最小值为 0，最大值为 100，其余值线性归一。

```text
x' = 100 * (x - min_x) / (max_x - min_x)
```

示例输出：`[0, 0, 11.11, 100, 11.11, 33.33]`

### percent_of_sum

将每个值归一化为其占总和的百分比。

```text
x' = x / sum_x
```

示例输出：`[5%, 5%, 10%, 50%, 10%, 20%]`

### mean

根据每个值与平均值的差异进行归一化。

```text
x' = (x - mean_x) / (max_x - min_x)
```

页面给出的示例输出为 `[4.63, 4.63, 9.63, 49.63, 9.63, 9.63, 19.63]`（原文为 7 个值，与前述 6 个输入值不一致，此处按原文保留）。

### z-score

将每个值表示为相对于标准差、距离均值多远。

```text
x' = (x - mean_x) / stdev_x
```

示例输出：`[-0.68, -0.68, -0.39, 1.94, -0.39, 0.19]`

### softmax

对每个值取指数，并相对于原始值指数之和进行归一化。

```text
x' = e^x / sum_e_x
```

示例输出：`[2.862E-20, 2.862E-20, 4.248E-18, 0.999, 9.357E-14, 4.248E-18]`

:::note 提示
8.18 文档中可确认的 `method` 取值只有：`rescale_0_1`、`rescale_0_100`、`percent_of_sum`、`mean`、`z-score`、`softmax`。
:::

## 示例

该示例计算每个月的销售额占总销售额的百分比：

```bash
POST /sales/_search
{
  "size": 0,
  "aggs": {
    "sales_per_month": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "sales": {
          "sum": {
            "field": "price"
          }
        },
        "percent_of_total_sales": {
          "normalize": {
            "buckets_path": "sales",
            "method": "percent_of_sum",
            "format": "00.00%"
          }
        }
      }
    }
  }
}
```

- `buckets_path`：指示该 `normalize` 聚合使用 `sales` 聚合的输出进行重缩放。
- `method`：`percent_of_sum` 会计算每个月销售额占父桶中所有销售额的百分比。
- `format`：使用 Java `DecimalFormat` 模式格式化指标字符串，此处乘以 100 并添加 `%`。

响应：

```json
{
  "took": 11,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "sales_per_month": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "sales": {
            "value": 550.0
          },
          "percent_of_total_sales": {
            "value": 0.5583756345177665,
            "value_as_string": "55.84%"
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "sales": {
            "value": 60.0
          },
          "percent_of_total_sales": {
            "value": 0.06091370558375635,
            "value_as_string": "06.09%"
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "sales": {
            "value": 375.0
          },
          "percent_of_total_sales": {
            "value": 0.38071065989847713,
            "value_as_string": "38.07%"
          }
        }
      ]
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-normalize-aggregation.html)
