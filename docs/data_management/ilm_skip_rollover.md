# 跳过滚动（Skip rollover）

当 `index.lifecycle.indexing_complete` 设为 `true` 时，即使索引满足滚动条件，ILM 也不会对它执行 rollover 动作。rollover 动作成功完成后，ILM 会自动设置该值。

如果需要偏离常规生命周期策略、手动更新别名以强制滚动，但仍希望 ILM 继续管理该索引，可以手动设置该值。如果使用 rollover API，则不需要手动配置。

索引的生命周期策略被移除时，该设置也会被移除。

当 `index.lifecycle.indexing_complete` 为 `true` 时，ILM 会验证该索引不再是 `index.lifecycle.rollover_alias` 指定别名的写入索引。如果它仍是写入索引，或者未设置滚动别名，索引会进入 `ERROR` 步骤。

## 示例工作流

如果需要在保留已有数据并按配置策略管理的同时，改变系列中新索引的名称，可以：

1. 为新索引模式创建一个使用同一策略的模板。
2. 引导初始索引。
3. 用 aliases API 把别名的写入索引改为引导后的索引。
4. 在旧索引上把 `index.lifecycle.indexing_complete` 设为 `true`，表示它不需要再滚动。

ILM 继续按现有策略管理旧索引。新索引按新模板命名，并由同一策略管理，不会中断。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/skipping-rollover.html)
