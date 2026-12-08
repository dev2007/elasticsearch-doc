# 时间序列聚合（Time series aggregation）

:::warning 技术预览
此功能处于 **technical preview**（技术预览），未来版本可能变更或移除。Elastic 会努力修复问题，但 technical preview 功能不受正式 GA 功能的支持 SLA 约束。
:::

`time_series` 聚合用于查询通过 **Time series data stream（TSDS）** 创建的数据。此类数据通常是 metrics 或其他带有时间成分的数据流，并且需要使用 **time series mode** 创建索引。

执行 time series aggregation 时，需要指定 `"time_series"` 作为聚合类型。当布尔参数 `"keyed"` 为 `true` 时，每个 bucket 会获得唯一 key。

该聚合默认返回时间序列中的所有结果；更典型的查询会使用子聚合来减少返回的数据量。

## 示例

先写入示例数据：

```bash
PUT /my-time-series-index-0/_bulk
{ "index": {} }
{ "key": "a", "val": 1, "@timestamp": "2022-01-01T00:00:10Z" }
{ "index": {}}
{ "key": "a", "val": 2, "@timestamp": "2022-01-02T00:00:00Z" }
{ "index": {} }
{ "key": "b", "val": 2, "@timestamp": "2022-01-01T00:00:10Z" }
{ "index": {}}
{ "key": "b", "val": 3, "@timestamp": "2022-01-02T00:00:00Z" }
```

执行聚合：

```bash
GET /_search
{
  "aggs": {
    "ts": {
      "time_series": { "keyed": false }
    }
  }
}
```

## 参数

- `keyed`

  （可选，布尔值）决定 buckets 是否以 map 形式返回，并为每个 bucket 分配唯一 key。默认 `false`，buckets 以数组形式返回；设为 `true` 时，每个 bucket 都有唯一 key。

- `size`

  （可选，整数）默认返回 `10000` 个结果。可使用 `size` 参数进一步限制结果数量；也可以通过子聚合限制返回的时间序列值数量。

## 限制

`time_series` 聚合存在多项限制：

- 许多聚合性能优化会被禁用。
- `filter by filter` 优化被禁用。
- `collect mode breadth first` 被禁用。
- `terms` 和 `multi_terms` 聚合会被强制使用 `depth first` 收集模式。
- 以下聚合与 `time_series` 聚合组合使用时会失败：
  - `auto_date_histogram`
  - `variable_width_histogram`
  - `rare_terms`
  - `global`
  - `composite`
  - `sampler`
  - `random_sampler`
  - `diversified_sampler`

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-time-series-aggregation.html)
