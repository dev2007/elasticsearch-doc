# Set priority（设置优先级）

允许的阶段：hot、warm、cold。

当策略进入 hot、warm 或 cold 阶段时，设置索引的优先级。节点重启后，优先级较高的索引会先于优先级较低的索引恢复。

通常 hot 阶段的索引应设为最高值，cold 阶段设为最低值。例如 hot 为 100、warm 为 50、cold 为 0。未设置该值的索引默认优先级为 1。

## 选项

- `priority`（必需，整数）：索引的优先级，必须大于等于 0。设为 `null` 可移除优先级。

## 示例

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "set_priority": {
            "priority": 50
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-set-priority.html)
