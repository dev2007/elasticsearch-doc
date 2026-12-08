# 脚本指标聚合（Scripted metric aggregation）

`scripted_metric` 是一种使用脚本执行并返回指标结果的指标聚合。

:::warning 注意
- `scripted_metric` 在 Elastic Cloud Serverless 中不可用。
- 使用脚本可能导致搜索速度变慢，参阅脚本、缓存与搜索速度相关文档。
- 使用 scripted metric aggregation 时，其中间状态会被序列化为内存中的 byte array，并在聚合过程中传输到其他节点。因此，复杂的 scripted metric aggregation 可能遇到 Java arrays 的 2GB 限制。
:::

`init_script` 是可选参数，其他脚本都是必需参数。

下面示例展示如何使用 script aggregation 计算 sale 和 cost 交易的总利润：

```bash
POST ledger/_search?size=0
{
  "query": {
    "match_all": {}
  },
  "aggs": {
    "profit": {
      "scripted_metric": {
        "init_script": "state.transactions = []",
        "map_script": "state.transactions.add(doc.type.value == 'sale' ? doc.amount.value : -1 * doc.amount.value)",
        "combine_script": "double profit = 0; for (t in state.transactions) { profit += t } return profit",
        "reduce_script": "double profit = 0; for (a in states) { profit += a } return profit"
      }
    }
  }
}
```

响应示例：

```json
{"took":218,... "aggregations":{"profit":{"value":240.0}}}
```

上述示例也可以使用 stored scripts 指定：

```bash
POST ledger/_search?size=0
{
  "aggs": {
    "profit": {
      "scripted_metric": {
        "init_script": {
          "id": "my_init_script"
        },
        "map_script": {
          "id": "my_map_script"
        },
        "combine_script": {
          "id": "my_combine_script"
        },
        "params": {
          "field": "amount"
        },
        "reduce_script": {
          "id": "my_reduce_script"
        }
      }
    }
  }
}
```

`init`、`map` 和 `combine` 脚本的脚本参数必须放在全局 `params` 对象中，以便这些脚本之间共享。

## 允许的返回类型（Allowed return types）

虽然在单个脚本中可以使用任何有效的 script object，但脚本返回值或存储在 `state` 对象中的值只能是以下类型：

- Primitive types
- String
- Map：其中 key 和 value 只能是此处列出的类型
- Array：其中元素只能是此处列出的类型

## 脚本作用域（Scope of scripts）

scripted metric aggregation 在执行的 4 个阶段使用脚本：

### init_script

在执行任何文档收集之前执行，允许 aggregation 设置初始状态。

在示例中，`init_script` 在 `state` 对象中创建了 `transactions` 数组。

### map_script

对每个被收集的文档执行一次。该脚本是必需的。

在示例中，`map_script` 检查 `type` 字段的值。如果值是 `sale`，则将 `amount` 字段的值添加到 `transactions` 数组；如果 `type` 字段的值不是 `sale`，则将 `amount` 字段值的负数添加到 `transactions`。

### combine_script

在每个 shard 上完成文档收集后执行一次。该脚本是必需的，用于合并每个 shard 返回的状态。

在示例中，`combine_script` 遍历所有存储的 transactions，将值累加到 `profit` 变量中，并最终返回 `profit`。

### reduce_script

在所有 shard 返回结果后，在 coordinating node 上执行一次。该脚本是必需的。

该脚本可以访问 `states` 变量，它是一个数组，包含每个 shard 上 `combine_script` 的结果。

在示例中，`reduce_script` 遍历每个 shard 返回的 `profit`，求和后返回最终合并的 profit，作为 aggregation 响应返回。

## 完整示例（Worked example）

假设将以下文档索引到一个包含 2 个 shard 的索引中：

```bash
PUT transactions/_bulk?refresh
{"index":{"_id":1}}
{"type":"sale","amount":80}
{"index":{"_id":2}}
{"type":"cost","amount":10}
{"index":{"_id":3}}
{"type":"cost","amount":30}
{"index":{"_id":4}}
{"type":"sale","amount":130}
```

假设文档 1 和 3 位于 shard A，文档 2 和 4 位于 shard B。下面分解展示示例聚合在每个阶段的结果。

### init_script 之前

`state` 被初始化为新的空对象：

```json
"state": {}
```

### init_script 之后

该脚本在每个 shard 上执行一次，在文档收集之前执行，因此每个 shard 都有一份副本：

Shard A：

```json
"state": {
  "transactions": []
}
```

Shard B：

```json
"state": {
  "transactions": []
}
```

### map_script 之后

每个 shard 收集其文档，并对每个收集的文档运行 `map_script`：

Shard A：

```json
"state": {
  "transactions": [80, -30]
}
```

Shard B：

```json
"state": {
  "transactions": [-10, 130]
}
```

### combine_script 之后

`combine_script` 在每个 shard 上完成文档收集后执行，并将所有 transactions 缩减为每个 shard 的单个 profit 数值，然后传递给 coordinating node：

```text
Shard A: 50
Shard B: 120
```

### reduce_script 之后

`reduce_script` 接收 `states` 数组，其中包含每个 shard 的 combine script 结果：

```json
"states": [50, 120]
```

它将各 shard 的响应求和，得到最终的整体 profit，并作为 aggregation 结果返回：

```json
{... "aggregations":{"profit":{"value":170}}}
```

## 其他参数

### params

可选。一个对象，其内容会作为变量传递给 `init_script`、`map_script` 和 `combine_script`。这可用于控制 aggregation 的行为，以及在脚本之间存储状态。

如果未指定，默认值等同于：

```json
"params": {}
```

## 空桶（Empty buckets）

如果 scripted metric aggregation 的父 bucket 没有收集任何文档，则 shard 会返回空 aggregation 响应，其值为 `null`。

在这种情况下，`reduce_script` 的 `states` 变量将包含来自该 shard 的 `null` 响应。因此，`reduce_script` 应该预期并处理来自 shard 的 `null` 响应。

## 参数汇总

- `init_script`

  （可选）在文档收集前执行，用于设置初始状态。

- `map_script`

  （必需）对每个被收集的文档执行一次。

- `combine_script`

  （必需）在每个 shard 上完成文档收集后执行一次，用于合并每个 shard 的状态。

- `reduce_script`

  （必需）在所有 shard 返回结果后，在协调节点上执行一次。

- `params`

  （可选）作为变量传递给 `init_script`、`map_script` 和 `combine_script` 的对象，默认 `{}`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-scripted-metric-aggregation.html)
