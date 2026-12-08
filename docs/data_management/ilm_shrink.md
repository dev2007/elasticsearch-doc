# Shrink（收缩）

允许的阶段：hot、warm。

阻塞源索引的写入，并把它收缩为具有更少主分片的新索引。生成索引名为 `shrink-<随机 uuid>-<原索引名>`。该动作对应 shrink API。

shrink 动作完成后，原来指向源索引的别名会指向新的收缩索引。如果 ILM 对数据流的一个后备索引执行 shrink，收缩后的索引会替换流中的源索引。不能对写入索引执行 shrink。

要在 hot 阶段使用 shrink 动作，策略中**必须**存在 rollover 动作；否则 ILM 会拒绝该策略。

shrink 动作会取消索引的 `index.routing.allocation.total_shards_per_node` 设置，即不再限制，以确保索引所有分片都能复制到单个节点。即使步骤完成，该设置更改也会保留在索引上。

如果 shrink 动作作用于跟随索引，策略执行会等待主索引滚动（或以其他方式标记为完成），然后先用 unfollow 动作把跟随索引转换为普通索引，再执行收缩。

## 选项

- `number_of_shards`（可选，整数）：要收缩到的分片数，必须是源索引分片数的因子。该参数与 `max_primary_shard_size` 冲突，只能设置其中一个。
- `max_primary_shard_size`（可选，字节单位）：目标索引的最大主分片大小，用于自动计算目标索引的最佳分片数。设置该参数后，目标索引中每个分片的存储不会超过该值，目标分片数仍是源分片数的因子；如果该参数小于源索引单个分片大小，则目标分片数等于源分片数。例如设为 50gb 时：源索引有 60 个主分片共 100gb，目标为 2 个主分片各 50gb；源索引 60 个主分片共 1000gb，目标为 20 个主分片；源索引 60 个主分片共 4000gb，目标仍是 60 个主分片。
- `allow_write_after_shrink`（可选，布尔值）：为 true 时，通过移除写阻塞使收缩后的索引可写，默认 false。

## 示例

### 显式设置新索引的分片数

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "shrink": {
            "number_of_shards": 1
          }
        }
      }
    }
  }
}
```

### 自动计算最佳主分片数

下例用 `max_primary_shard_size` 根据源索引存储大小自动计算收缩索引的主分片数：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "shrink": {
            "max_primary_shard_size": "50gb"
          }
        }
      }
    }
  }
}
```

## shrink 的分片分配

shrink 期间，ILM 会把源索引的主分片分配到单个节点。收缩完成后，ILM 再按分配规则把收缩索引的分片重新分配到合适节点。

这些步骤可能因以下原因失败：

- shrink 期间有节点被移除；
- 没有节点有足够磁盘空间承载源索引分片；
- 分配规则冲突导致无法重新分配收缩索引。

分配步骤失败时，ILM 会等待 `index.lifecycle.step.wait_time_threshold` 指定的时间，默认 12 小时，让集群有机会解决问题。如果超过该时间仍未完成收缩，ILM 会尝试把源索引主分片分配到另一个节点；如果已收缩但未能在阈值内重新分配，ILM 会删除收缩索引并重试整个 shrink 动作。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-shrink.html)
