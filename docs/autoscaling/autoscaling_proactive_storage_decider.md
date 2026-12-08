# 主动式存储决策器（Proactive storage decider）

自动扩缩容的主动式存储决策器（`proactive_storage`）计算容纳当前数据集以及预计新增数据量所需的存储容量。

主动式存储决策器对治理具有 `data_hot` 角色节点的所有策略都启用。

预计新增数据量基于 `forecast_window` 内过去的索引写入情况估算，只有写入数据流的索引才计入估算。

## 配置设置

- `forecast_window`（可选，时间值）：用于预测的时间窗口，默认 30 分钟。

## 示例

下例创建名为 `my_autoscaling_policy` 的自动扩缩容策略，把主动式决策器的 `forecast_window` 覆盖为 10 分钟：

```http
PUT /_autoscaling/policy/my_autoscaling_policy
{
  "roles": ["data_hot"],
  "deciders": {
    "proactive_storage": {
      "forecast_window": "10m"
    }
  }
}
```

API 返回：

```json
{"acknowledged": true}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-proactive-storage-decider.html)
