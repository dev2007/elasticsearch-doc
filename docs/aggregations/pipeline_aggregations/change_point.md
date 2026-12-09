# 变点聚合（Change point aggregation）

`change_point` 兄弟管道聚合检测指标中的尖峰、低谷和变化点。给定兄弟多桶聚合提供的值分布，当变化具有统计显著性时，该聚合会指出尖峰或低谷所在的桶，以及值分布发生最大变化的桶。

在版本化的 Elastic Stack 中，此聚合需要 Platinum 或 Enterprise 许可。在 Elastic Cloud Serverless 上，Observability Logs Essentials 项目不可用此聚合。

> 提示：推荐使用变点聚合检测基于时间的数据变化，但也可以使用任何指标来创建桶。

## 参数

- `buckets_path`

  （必需，字符串）指向包含一组待检测变化点值的桶的路径。必须有至少 22 个分桶值，最好少于 1,000 个。语法参见 `buckets_path` 语法。

- `gap_policy`

  （可选，字符串）决定如何处理不含文档的桶。默认 `skip`。各策略的完整说明参见「处理数据中的缺口」。更早的版本接受此参数但始终表现为 `skip`。

  - `skip`：空桶在检测变化点前被丢弃。由于稀疏序列可能因此低于 22 值的最小值，数据中可见的变化点可能被报告为 `indeterminable`。
  - `keep_values`：只要指标仍报告有限值，空桶就保留。对空桶求 `sum` 报告 `0`，这些桶会被分析；对空桶求 `min`、`max` 或 `avg` 没有可保留的值，这些桶仍被丢弃。
  - `insert_zeros`：无论指标报告什么值，空桶都按 `0` 分析。

  以 `_count` 结尾的 `buckets_path` 不受此设置影响，因为文档计数永远不会被视为缺失。

> **警告**：`date_histogram` 默认 `min_doc_count: 0`，稀疏序列可能产生大量空桶。使用 `insert_zeros` 时每个空桶都按 `0` 分析，这可能主导结果，并使序列超出此聚合设计的 1,000 桶上限。

## 语法

```json
{
  "change_point": {
    "buckets_path": "date_histogram>_count"
  }
}
```

`buckets_path` 指向包含待检验值的桶。

## 响应体

### `bucket`

（可选，对象）指示发现的变化点的桶的值。未找到变化点时不返回。桶中的所有聚合也会一并返回。

`bucket` 的属性：

- `key`

  （值）匹配桶的键，可以是字符串或数字。

- `doc_count`

  （数字）桶的文档计数。

- `type`

  （对象）发现的变化点类型及其相关值。可能的类型：

  - `dip`：在此变化点出现显著低谷
  - `distribution_change`：值的整体分布发生显著变化
  - `non_stationary`：没有变化点，但值不来自平稳分布
  - `spike`：在此点出现显著尖峰
  - `stationary`：未发现变化点
  - `step_change`：变化表明值分布出现统计显著的阶跃上升或下降
  - `trend_change`：在此点出现整体趋势变化

## 示例

以下示例使用 Kibana 示例 Web 日志数据集：

```http
GET kibana_sample_data_logs/_search
{
  "aggs": {
    "date": {
      "date_histogram": {
        "field": "@timestamp",
        "fixed_interval": "1d"
      },
      "aggs": {
        "avg": {
          "avg": {
            "field": "bytes"
          }
        }
      }
    },
    "change_points_avg": {
      "change_point": {
        "buckets_path": "date>avg"
      }
    }
  }
}
```

- 按 1 天间隔创建桶的 date_histogram 聚合。
- `date` 聚合的兄弟聚合，计算每个桶中 `bytes` 字段的平均值。
- 变点检测聚合的配置对象。
- 要检测变化点的聚合值路径。本例中变点聚合的输入是 `avg` 的值，它是 `date` 的兄弟聚合。

请求返回类似以下的响应：

```json
"change_points_avg": {
  "bucket": {
    "key": "2023-04-29T00:00:00.000Z",
    "doc_count": 329,
    "avg": {
      "value": 4737.209726443769
    }
  },
  "type": {
    "dip": {
      "p_value": 3.8999455212466465e-10,
      "change_point": 41
    }
  }
}
```

- 作为变化点的桶键。
- 该桶的文档数量。
- 桶中聚合的值。
- 发现的变化类型。
- `p_value` 表示变化的显著程度；值越低变化越大。
- 发生变化的具体桶（索引从 `0` 开始）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-change-point-aggregation.html)
