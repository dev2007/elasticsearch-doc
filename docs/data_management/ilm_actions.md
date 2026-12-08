# 索引生命周期动作（Index lifecycle actions）

本节提供索引生命周期动作的详细参考。有关概述、入门和概念性信息，请参见 ILM 管理索引生命周期。

- [Allocate（分配）](./ilm_allocate)：把分片移动到具有不同性能特征的节点，并减少副本数量。
- [Delete（删除）](./ilm_delete)：永久删除索引。
- [Force merge（强制合并）](./ilm_forcemerge)：减少索引段数量并清除已删除文档。
- [Migrate（迁移）](./ilm_migrate)：把索引分片移动到与当前 ILM 阶段相对应的数据层。
- [Read only（只读）](./ilm_readonly)：阻止对索引的写操作。
- [Rollover（滚动）](./ilm_rollover)：移除索引作为滚动别名写入索引的身份，并开始向新索引写入。
- [Downsample（降采样）](./ilm_downsample)：聚合索引的时间序列数据，把结果存入新的只读索引。例如把每小时数据汇总为每日或每周摘要。
- [Searchable snapshot（可搜索快照）](./ilm_searchable_snapshot)：在配置的仓库中为受管索引创建快照，并挂载为可搜索快照。
- [Set priority（设置优先级）](./ilm_set_priority)：索引在生命周期中移动时降低其优先级，确保热索引优先恢复。
- [Shrink（收缩）](./ilm_shrink)：通过把索引收缩为新索引来减少主分片数量。
- [Unfollow（取消跟随）](./ilm_unfollow)：把跟随索引转换为普通索引，在滚动、收缩或可搜索快照动作前自动执行。
- [Wait for snapshot（等待快照）](./ilm_wait_for_snapshot)：确保删除索引前已存在快照。

Freeze 动作已在 8.0 移除，8.18 不再提供该动作；冻结数据改用 frozen tier 与 frozen 阶段的可搜索快照。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-actions.html)
