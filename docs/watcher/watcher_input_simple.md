# Simple input（简单输入）

简单输入把静态数据直接加载到 execution context 的 `ctx.payload` 中。它不会执行查询或请求，适合作为条件或动作的固定数据。

```json
"input": {
  "simple": {
    "key1": "value1",
    "key2": 2
  }
}
```

执行时可以通过 `ctx.payload.key1`、`ctx.payload.key2` 访问这些值。

也可以在简单输入中使用 mustache 模板引用监控上下文字段：

```json
"input": {
  "simple": {
    "triggered_at": "{{ctx.execution_time}}"
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/input-simple.html)
