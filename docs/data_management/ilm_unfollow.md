# Unfollow（取消跟随）

允许的阶段：hot、warm、cold、frozen。

把 CCR 跟随索引转换为普通索引，从而可以安全地对跟随索引执行 shrink、rollover 和 searchable snapshot 动作。也可以在把跟随索引推进生命周期时直接使用 unfollow。对非跟随索引没有影响，阶段执行只会进入下一个动作。

rollover、shrink 和 searchable snapshot 动作作用于跟随索引时会自动触发该动作。

该动作会等待可以安全地把跟随索引转换为普通索引，需满足：

- 主索引必须已把 `index.lifecycle.indexing_complete` 设为 `true`。使用 rollover 动作滚动主索引时会自动设置，也可以手动用 index settings API 设置。
- 主索引上执行的所有操作都已复制到跟随索引，确保转换时不丢失操作。

条件满足后，unfollow 执行：

- 暂停跟随索引的索引跟随；
- 关闭跟随索引；
- 取消跟随主索引；
- 打开跟随索引（此时它已是普通索引）。

## 选项

无。

## 示例

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "unfollow": {}
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-unfollow.html)
