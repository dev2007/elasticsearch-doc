# Wait for snapshot（等待快照）

允许的阶段：delete。

在删除索引前等待指定的 SLM 策略执行，确保被删除索引存在可用快照。

## 选项

- `policy`（必需，字符串）：delete 动作要等待的 SLM 策略名称。

## 示例

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "delete": {
        "actions": {
          "wait_for_snapshot": {
            "policy": "slm-policy-name"
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-wait-for-snapshot.html)
