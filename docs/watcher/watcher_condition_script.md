# Script condition（脚本条件）

脚本条件用 Painless 脚本求值条件，适合比较条件或数组比较条件无法表达的复杂逻辑。脚本必须返回布尔值。

```json
"condition": {
  "script": {
    "source": "return ctx.payload.hits.total > params.threshold",
    "params": {
      "threshold": 100
    }
  }
}
```

也可以检查多个指标：

```json
"condition": {
  "script": {
    "source": """
      return ctx.payload.hits.total > 100 &&
             ctx.payload.aggregations.avg_latency.value > 500
    """
  }
}
```

脚本条件可访问完整执行上下文 `ctx`，包括输入 payload、触发时间和监控元数据。为实现可预测的性能和安全的执行，脚本使用 Painless 语言并受其白名单限制。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/condition-script.html)
