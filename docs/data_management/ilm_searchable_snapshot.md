# Searchable snapshot（可搜索快照）

允许的阶段：hot、cold、frozen。

在配置的仓库中为受管索引创建快照，并把它挂载为可搜索快照。如果索引属于数据流，挂载的索引会替换流中的原索引。

searchable snapshot 动作需要数据层。该动作使用 `index.routing.allocation.include._tier_preference` 设置把索引直接挂载到对应阶段的数据层。在 frozen 阶段，动作把带 `partial-` 前缀的部分挂载索引挂载到 frozen tier；在其他阶段，把带 `restored-` 前缀的完全挂载索引挂载到对应层。

在 frozen tier 中，该动作会忽略原索引中的 `index.routing.allocation.total_shards_per_node` 设置，以适应 frozen 层与其他层节点数量的差异。要为可搜索快照设置该值，可在 ILM 策略 frozen 阶段的 `searchable_snapshot` 动作中配置 `total_shards_per_node` 选项。

不要在 hot 和 cold 阶段同时包含 searchable snapshot 动作，这可能导致索引在 cold 阶段无法自动迁移到 cold tier。

如果在 hot 阶段使用 searchable snapshot 动作，后续阶段不能包含 shrink 或 forcemerge 动作。

该动作不能作用于数据流的写入索引，尝试这样做会失败。要转换索引，请先手动滚动数据流以创建新的写入索引；由于该索引不再是流的写入索引，就可以转换为可搜索快照。在 hot 阶段使用带 rollover 动作的策略可以避免这种情况以及未来受管索引的手动滚动。

挂载和迁移可搜索快照索引的分片涉及从快照仓库复制分片内容，其成本可能与普通索引节点间复制不同，通常更低，但在某些环境中可能更高。

默认情况下，delete 阶段的 delete 动作会删除该快照。要保留快照，可在 delete 动作中把 `delete_searchable_snapshot` 设为 `false`。该快照保留由 ILM 策略控制，不受 SLM 策略影响。

## 选项

- `snapshot_repository`（必需，字符串）：用于存储快照的仓库。
- `replicate_for`（可选，TimeValue）：默认情况下可搜索快照索引不带副本挂载。使用该选项会在指定时间段内以单个副本挂载，之后移除副本。该选项只允许用于策略中的第一个 searchable snapshot 动作。
- `force_merge_index`（可选，布尔值）：把受管索引强制合并到一个段，默认 `true`。如果之前已通过 forcemerge 动作强制合并过，则该步骤为空操作。强制合并期间正在迁移的分片不会被合并；即使并非所有分片都被强制合并，searchable snapshot 动作也会继续执行。强制合并发生在 searchable snapshot 动作之前索引所在的阶段，例如 hot 阶段使用时会由 hot 节点执行，cold 阶段使用时会由进入 cold 前的层（hot 或 warm）执行。
- `total_shards_per_node`：可搜索快照索引分配到单个节点上的最大分片数（包括主分片和副本），默认无限制。

## 示例

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "cold": {
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "backing_repo"
          }
        }
      }
    }
  }
}
```

## 挂载带副本十四天的可搜索快照

下例在 hot 阶段挂载带一个副本的可搜索快照，并保留该副本 14 天。之后索引继续保留 14 天（无副本），然后进入 delete 阶段被删除。

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb"
          },
          "searchable_snapshot": {
            "snapshot_repository": "backing_repo",
            "replicate_for": "14d"
          }
        }
      },
      "delete": {
        "min_age": "28d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

如果指定了 `replicate_for`，其值必须小于策略中下一阶段的最小存在时间。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-searchable-snapshot.html)
