# Force merge（强制合并）

允许的阶段：hot、warm。

把索引强制合并到指定的最大段数。在 `forcemerge` 期间正在迁移的分片不会被合并。

要在 hot 阶段使用 `forcemerge` 动作，策略中**必须**存在 `rollover` 动作；如果没有配置 rollover，ILM 会拒绝该策略。

## 性能注意事项

强制合并是资源密集型操作。如果同时触发过多强制合并，会对集群产生负面影响。把包含强制合并动作的 ILM 策略应用到现有索引时就可能出现这种情况：如果它们满足 `min_age` 条件，可能立即连续经过多个阶段。可以通过增大 `min_age` 或设置 `index.lifecycle.origination_date` 改变索引存在时间的计算方式来避免。

如果出现强制合并任务队列积压，可能需要增大强制合并线程池大小，让索引可以并行强制合并。做法是配置集群设置 `thread_pool.force_merge.size`。这可能带来连锁性能影响，应监控集群性能并缓慢增加线程池大小以减少积压。

强制合并由索引当前所在阶段的节点执行。hot 阶段的强制合并使用可能更快的 hot 节点，但对摄取影响更大；warm 阶段的强制合并使用 warm 节点，耗时可能更长，但不会影响 hot tier 的摄取。

## 选项

- `max_num_segments`（必需，整数）：要合并到的段数。要完全合并索引，设为 `1`。
- `index_codec`（可选，字符串）：用于压缩文档存储的编解码器。唯一可接受的值是 `best_compression`，它使用 ZSTD 以获得更高压缩比，但存储字段性能较慢。要使用默认 LZ4 编解码器，省略该参数。

如果使用 `best_compression`，ILM 会在强制合并前先关闭索引再重新打开。关闭期间索引无法读写。

## 示例

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-forcemerge.html)
