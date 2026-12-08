# Never condition（从不条件）

Never 条件始终求值为 `false`，因此监控永远不会执行动作。适合临时停用某个监控的动作而不删除监控定义。

```json
"condition": {
  "never": {}
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/condition-never.html)
