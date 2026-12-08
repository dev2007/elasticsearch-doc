# Always condition（始终条件）

Always 条件始终求值为 `true`，因此监控每次执行都会运行其动作。适合只依赖调度、不需要数据判断的监控，或用于调试。

```json
"condition": {
  "always": {}
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/condition-always.html)
