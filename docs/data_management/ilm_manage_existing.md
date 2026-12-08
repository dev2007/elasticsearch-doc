# 管理现有索引（Manage existing indices）

如果一直用 Curator 或其他机制管理周期性索引，迁移到 ILM 时有两种选择：

- 设置索引模板，用 ILM 策略管理新索引。ILM 管理当前写入索引后，可以对旧索引应用相应策略。
- 把数据 reindex 到受 ILM 管理的索引中。

从 Curator 5.7 开始，Curator 会忽略受 ILM 管理的索引。

## 对现有时间序列索引应用策略

最简单的过渡方式是配置索引模板，让新索引应用生命周期策略。当前写入索引由 ILM 管理后，可以手动对旧索引应用策略。

为旧索引定义单独的策略，并且不要包含 rollover 动作。rollover 用于管理新数据的写入位置，对旧索引不适用。

注意：应用到现有索引的策略会把每个阶段的 `min_age` 与索引原始创建日期比较，因此可能立即连续经过多个阶段。如果策略执行强制合并等资源密集型操作，切换到 ILM 时不希望大量索引同时执行这些操作。

可以在给现有索引使用的策略中设置不同的 `min_age`，或者设置 `index.lifecycle.origination_date` 来控制索引存在时间的计算方式。

所有 ILM 之前的索引都过期并移除后，就可以删除用于管理它们的策略。

如果使用 Beats 或 Logstash，7.0 及更高版本中启用 ILM 会自动管理新索引。如果通过 Logstash 使用 Beats，可能需要修改 Logstash 输出配置并调用 Beats setup，才能用 ILM 管理新数据。

## Reindex 到受管索引

另一种选择是把数据 reindex 到受 ILM 管理的索引。当创建数据量很小的周期性索引导致分片数量过多，或持续写入同一索引导致分片过大和性能问题时，可能需要这样做。

先设置新的受 ILM 管理索引：

1. 更新索引模板，加入必要的 ILM 设置。
2. 引导初始索引作为写入索引。
3. 停止向旧索引写入，改用指向引导索引的别名写入新文档。

然后执行 reindex：

1. 如果不想把新旧数据混在受管索引中，先暂停写入新文档。混合新旧数据是安全的，但合并后的索引需要保留到可以删除新数据时为止。

2. 缩短 ILM 轮询间隔，确保等待滚动检查期间索引不会增长过大。默认每 10 分钟检查一次。下例改为每分钟检查：

   ```http
   PUT _cluster/settings
   {
     "persistent": {
       "indices.lifecycle.poll_interval": "1m"
     }
   }
   ```

3. 用 reindex API 迁移数据。如果想按原始索引顺序分区，可以分别执行多个 reindex 请求。文档保留原有 ID；如果没有使用自动生成的文档 ID，且从多个源索引 reindex，可能需要额外处理以避免 ID 冲突，例如在 reindex 调用中用脚本把原始索引名追加到文档 ID。

   ```http
   POST _reindex
   {
     "source": {
       "index": "mylogs-*"
     },
     "dest": {
       "index": "mylogs",
       "op_type": "create"
     }
   }
   ```

   - `mylogs-*` 匹配现有索引；为新索引用前缀可以让索引模式更容易编写。
   - `mylogs` 是指向引导索引的别名。
   - `op_type: create` 在多个文档 ID 相同时停止 reindex，避免不同源索引中 ID 重复时意外覆盖文档。

4. reindex 完成后，把 ILM 轮询间隔恢复为默认值，避免给主节点带来不必要负载：

   ```http
   PUT _cluster/settings
   {
     "persistent": {
       "indices.lifecycle.poll_interval": null
     }
   }
   ```

5. 用同一个别名恢复写入新数据。此时通过别名查询会同时搜索新数据和 reindex 过来的数据。

6. 确认所有 reindex 的数据都已在新受管索引中可用后，可以安全删除旧索引。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-with-existing-indices.html)
