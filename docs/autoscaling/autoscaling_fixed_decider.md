# 固定决策器（Fixed decider）

此功能处于技术预览阶段，可能在未来版本中更改或移除。Elastic 会尽力修复问题，但技术预览功能不受正式 GA 功能的支持 SLA 约束。

固定决策器仅用于测试，不要在生产环境中使用。

自动扩缩容的 `fixed` 决策器返回固定的所需容量。它默认不启用，但可以通过显式配置对任何策略启用。

## 配置设置

- `storage`（可选，字节值）：所需的节点级存储量，默认 `-1`（禁用）。
- `memory`（可选，字节值）：所需的节点级内存量，默认 `-1`（禁用）。
- `processors`（可选，浮点数）：所需的处理器数量，默认禁用。
- `nodes`（可选，整数）：计算容量时使用的节点数，默认 `1`。

## 示例

下例创建名为 `my_autoscaling_policy` 的自动扩缩容策略，启用并配置固定决策器：

```http
PUT /_autoscaling/policy/my_autoscaling_policy
{
  "roles": ["data_hot"],
  "deciders": {
    "fixed": {
      "storage": "1tb",
      "memory": "32gb",
      "processors": 2.3,
      "nodes": 8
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

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-fixed-decider.html)
