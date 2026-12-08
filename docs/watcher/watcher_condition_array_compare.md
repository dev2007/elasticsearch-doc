# Array compare condition（数组比较条件）

数组比较条件对 payload 中的数组元素执行比较，常用于检查聚合 buckets 中是否存在满足条件的项。

```json
"condition": {
  "array_compare": {
    "ctx.payload.aggregations.errors_by_service.buckets": {
      "path": "doc_count",
      "gte": {
        "value": 100
      }
    }
  }
}
```

上例在任意一个 bucket 的 `doc_count` 大于等于 100 时为真。

也可以指定量化比较，例如要求一定比例或数量的元素满足条件：

```json
"condition": {
  "array_compare": {
    "ctx.payload.aggregations.latency.buckets": {
      "path": "avg_latency.value",
      "gte": {
        "value": 500,
        "quantifier": "some"
      }
    }
  }
}
```

`quantifier` 可取：

- `some`：至少一个元素满足；
- `all`：所有元素都满足；
- `none`：没有元素满足。

数组比较条件适合基于 terms、date_histogram 等聚合结果触发告警。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/condition-array-compare.html)
