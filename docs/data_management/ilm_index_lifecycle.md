# 索引生命周期（Index lifecycle）

ILM 定义了五个索引生命周期阶段：

- **Hot（热）**：索引正在被 actively 更新和查询。
- **Warm（温）**：索引不再被更新，但仍被查询。
- **Cold（冷）**：索引不再被更新且很少被查询。信息仍需可搜索，但查询较慢也可以接受。
- **Frozen（冻结）**：索引不再被更新且极少被查询。信息仍需可搜索，但查询极慢也可以接受。
- **Delete（删除）**：索引不再需要，可以安全移除。

索引的生命周期策略指定适用哪些阶段、每个阶段执行什么动作，以及何时在阶段之间转换。

创建索引时可以手动应用生命周期策略。对于时间序列索引，需要把生命周期策略与用于创建该系列中新索引的索引模板关联。当索引滚动时，手动应用的策略不会自动应用到新索引。

如果使用 Elasticsearch 的安全功能，ILM 会以最后更新策略的用户身份执行操作，并且只拥有该用户在最后一次策略更新时所具备的角色。

## 阶段转换

ILM 根据索引存在时间推动其经历生命周期。要控制转换时机，需要为每个阶段设置最小存在时间（`min_age`）。索引要进入下一阶段，当前阶段的所有动作必须完成，且索引存在时间必须超过下一阶段的最小存在时间。配置的最小存在时间必须在后续阶段递增，例如 `min_age` 为 10 天的 warm 阶段，其后的 cold 阶段只能不设置 `min_age` 或设置为大于等于 10 天。

最小存在时间默认为零，这会导致当前阶段所有动作完成后 ILM 立即把索引移到下一阶段。

如果索引已经滚动，`min_age` 是相对于滚动时间计算的，而不是索引创建时间。

如果索引有未分配的分片且集群健康状态为黄色，索引仍可以根据其生命周期策略转换到下一阶段。但由于 Elasticsearch 只能在绿色集群上执行某些清理任务，可能出现意外的副作用。为避免磁盘使用量增加和可靠性问题，应及时解决集群健康问题。

## 阶段执行

ILM 控制阶段内动作的执行顺序，以及为每个动作执行必要索引操作所需的步骤。

当索引进入某个阶段时，ILM 会把阶段定义缓存在索引元数据中。这确保策略更新不会让索引进入永远无法退出该阶段的状态。如果更改可以安全应用，ILM 会更新缓存的阶段定义；如果不能，阶段执行继续使用缓存的定义。

ILM 会定期运行，检查索引是否满足策略条件并执行所需步骤。为避免竞态条件，ILM 可能需要运行多次才能完成一个动作的所有步骤。例如，ILM 判断索引已满足滚动条件后，会开始执行完成滚动动作所需的步骤；如果到达无法安全进入下一步的位置，执行就会停止。下一次 ILM 运行时，会从中断处继续执行。这意味着即使 `indices.lifecycle.poll_interval` 设为 10 分钟且索引满足滚动条件，滚动完成也可能需要 20 分钟。

## 阶段动作

ILM 在每个阶段支持以下动作，并按列出的顺序执行：

**Hot**

- Set Priority（设置优先级）
- Unfollow（取消跟随）
- Rollover（滚动）
- Read-Only（只读）
- Downsample（降采样）
- Shrink（收缩）
- Force Merge（强制合并）
- Searchable Snapshot（可搜索快照）

**Warm**

- Set Priority
- Unfollow
- Read-Only
- Downsample
- Allocate（分配）
- Migrate（迁移）
- Shrink
- Force Merge

**Cold**

- Set Priority
- Unfollow
- Read-Only
- Downsample
- Searchable Snapshot
- Allocate
- Migrate

**Frozen**

- Unfollow
- Searchable Snapshot

**Delete**

- Wait For Snapshot（等待快照）
- Delete（删除）

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-index-lifecycle.html)
