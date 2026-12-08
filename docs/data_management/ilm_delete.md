# Delete（删除）

允许的阶段：delete。

永久删除索引。

## 选项

### `delete_searchable_snapshot`

（可选，布尔值）删除在之前阶段创建的可搜索快照，默认 `true`。该选项适用于之前阶段使用了 searchable snapshot 动作的情况。

如果设为 `false`，请在不再需要时用 Delete snapshots API 从快照仓库中移除可搜索快照。如果在 ILM delete 阶段运行前手动删除了索引，ILM 不会删除底层可搜索快照，需要自行用 Delete snapshots API 清理。

如果把一个包含 searchable snapshot 动作的策略应用到已有的可搜索快照索引，支撑该索引的快照**不会**被删除，因为它不是由该策略创建的。要清理该快照，请在索引删除后用 delete snapshot API 手动删除；可以用 get index API 找到仓库和快照名。

## 示例

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "delete": {
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-delete.html)
