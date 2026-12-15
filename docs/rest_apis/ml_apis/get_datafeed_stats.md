# 获取数据源统计 API（Get datafeed statistics API）

检索数据源（datafeed）的使用信息。

## 请求

```text
GET _ml/datafeeds/<feed_id>/_stats
GET _ml/datafeeds/<feed_id>,<feed_id>/_stats
GET _ml/datafeeds/_stats
GET _ml/datafeeds/_all/_stats
```

## 前提条件

需要 `monitor_ml` 集群权限。该权限包含在 `machine_learning_user` 内置角色中。

## 描述

- 如果数据源已停止，你只会收到 `datafeed_id` 和 `state` 信息。
- 此 API 最多返回 10,000 个数据源。

## 路径参数

`<feed_id>`
: （可选，字符串）数据源的标识符。可以是数据源标识符或通配符表达式。

通过逗号分隔的数据源列表或通配符表达式，可以在单个 API 请求中获取多个数据源的统计信息。使用 `_all`、把 `*` 作为数据源标识符或省略标识符，可以获取所有数据源的统计信息。

## 查询参数

`allow_no_match`
: （可选，布尔值）指定请求出现以下情况时的行为：
- 包含通配符表达式且没有匹配的数据源。
- 包含 `_all` 字符串或没有标识符且没有匹配项。
- 包含通配符表达式且只有部分匹配项。

默认值 `true`：没有匹配项时返回空的 `datafeeds` 数组，有部分匹配项时返回该子集结果。如果此参数为 `false`，没有匹配项或只有部分匹配项时请求返回 `404` 状态码。

## 响应体

API 返回数据源计数对象数组。所有这些属性都是信息性的，无法更新其值。

`assignment_explanation`
: （字符串）仅适用于已启动的数据源，包含与节点选择相关的消息。

`datafeed_id`
: （字符串）唯一标识数据源的数字字符字符串。此标识符可包含小写字母数字字符（`a-z` 和 `0-9`）、连字符和下划线，必须以字母数字字符开头和结尾。

`node`
: （对象）仅适用于已启动的数据源，此信息与数据源启动所在的节点有关。

  详情：
  - `attributes` —（对象）列出节点属性，例如 `ml.machine_memory` 或 `ml.max_open_jobs` 设置。
  - `ephemeral_id` —（字符串）节点的临时 ID。
  - `id` —（字符串）节点的唯一标识符。
  - `name` —（字符串）节点名称。例如 `0-o0tOo`。
  - `transport_address` —（字符串）接受传输 HTTP 连接的主机和端口。

`running_state`
: （对象）包含此数据源运行状态的对象。仅在数据源已启动时提供。

  详情：
  - `real_time_configured` —（布尔值）指示数据源是否为「实时」；即数据源未配置 `end` 时间。
  - `real_time_running` —（布尔值）指示数据源是否已完成对可用历史数据的运行。对于未配置 `end` 时间的数据源，这意味着数据源现在正在运行「实时」数据。
  - `search_interval` —（可选，对象）提供数据源最近搜索的时间间隔。
    - `start_ms` — 开始时间（epoch 毫秒）。
    - `end_ms` — 结束时间（epoch 毫秒）。

`state`
: （字符串）数据源的状态，取值之一：
  - `starting`：数据源已被请求启动但尚未启动。
  - `started`：数据源正在接收数据。
  - `stopping`：数据源已被请求优雅停止，正在完成最后的操作。
  - `stopped`：数据源已停止，重新启动前不会接收数据。

`timing_stats`
: （对象）提供此数据源计时方面统计信息的对象。

  详情：
  - `average_search_time_per_bucket_ms` —（双精度浮点数）每桶的平均搜索时间（毫秒）。
  - `bucket_count` —（long）已处理的桶数。
  - `exponential_average_search_time_per_hour_ms` —（双精度浮点数）每小时的指数平均搜索时间（毫秒）。

`job_id`
: 异常检测作业的标识符。

`search_count`
: 数据源运行的搜索次数。

`total_search_time_ms`
: 数据源用于搜索的总时间（毫秒）。

## 响应码

`404`（资源缺失）
: 如果 `allow_no_match` 为 `false`，此状态码表示没有与请求匹配的资源或只有部分匹配。

## 示例

以下示例获取 `datafeed-high_sum_total_sales` 数据源的统计信息：

```text
GET _ml/datafeeds/datafeed-high_sum_total_sales/_stats
```

API 返回如下结果：

```json
{
  "count": 1,
  "datafeeds": [
    {
      "datafeed_id": "datafeed-high_sum_total_sales",
      "state": "started",
      "node": {
        "id": "7bmMXyWCRs-TuPfGJJ_yMw",
        "name": "node-0",
        "ephemeral_id": "hoXMLZB0RWKfR9UPPUCxXX",
        "transport_address": "127.0.0.1:9300",
        "attributes": {
          "ml.machine_memory": "17179869184",
          "ml.max_open_jobs": "512"
        }
      },
      "assignment_explanation": "",
      "timing_stats": {
        "job_id": "high_sum_total_sales",
        "search_count": 7,
        "bucket_count": 743,
        "total_search_time_ms": 134.0,
        "average_search_time_per_bucket_ms": 0.180349932705249,
        "exponential_average_search_time_per_hour_ms": 11.514712961628677
      }
    }
  ]
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ml-get-datafeed-stats.html)
