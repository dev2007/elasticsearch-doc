# Compare condition（比较条件）

比较条件把执行上下文中的值与指定值比较，支持 `eq`、`ne`、`gt`、`gte`、`lt`、`lte` 和 `range` 等比较操作。

```json
"condition": {
  "compare": {
    "ctx.payload.hits.total": {
      "gt": 0
    }
  }
}
```

上例在搜索命中数大于 0 时为真。

也可以比较字符串：

```json
"condition": {
  "compare": {
    "ctx.payload._status_code": {
      "eq": 200
    }
  }
}
```

范围比较：

```json
"condition": {
  "compare": {
    "ctx.payload.metrics.response_time": {
      "range": {
        "gte": 100,
        "lt": 500
      }
    }
  }
}
```

比较条件的左侧用点分路径访问 `ctx` 中的字段，右侧指定比较操作符和目标值。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/condition-compare.html)
