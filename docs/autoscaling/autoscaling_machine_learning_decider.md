# 机器学习决策器（Machine learning decider）

自动扩缩容的机器学习决策器（`ml`）计算运行机器学习任务和训练模型所需的内存和 CPU。

机器学习决策器对治理 `ml` 节点的所有策略都启用。

要让机器学习任务在集群规模不合适时仍能打开，应把 `xpack.ml.max_lazy_ml_nodes` 设为可能的机器学习节点最大数量。在 Elasticsearch Service 中会自动设置。

## 配置设置

`num_anomaly_jobs_in_queue` 和 `num_analytics_jobs_in_queue` 都用于延迟扩容事件。如果集群太小，这些设置表示每类任务允许有多少个未分配。两项设置都只考虑在当前规模下可以打开的任务。如果某个任务对任何节点规模都过大，或在没有用户干预（例如用户对实时异常检测任务调用 `_stop`）的情况下无法分配，则该任务的这些数值会被忽略。

- `num_anomaly_jobs_in_queue`（可选，整数）：允许排队的异常检测任务数，默认 `0`。
- `num_analytics_jobs_in_queue`（可选，整数）：允许排队的数据框分析任务数，默认 `0`。
- `down_scale_delay`（可选，时间值）：缩容前的延迟时间，默认 1 小时。如果整个时间窗口内都可以缩容，则会请求缩容；如果窗口期间需要扩容，则窗口会重置。

## 示例

下例创建名为 `my_autoscaling_policy` 的自动扩缩容策略，覆盖机器学习决策器的默认配置：

```http
PUT /_autoscaling/policy/my_autoscaling_policy
{
  "roles": ["ml"],
  "deciders": {
    "ml": {
      "num_anomaly_jobs_in_queue": 5,
      "num_analytics_jobs_in_queue": 3,
      "down_scale_delay": "30m"
    }
  }
}
```

API 返回：

```json
{
  "acknowledged": true
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-machine-learning-decider.html)
