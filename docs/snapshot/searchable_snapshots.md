# 可搜索快照（Searchable snapshots）

可搜索快照让你把快照中的索引挂载到 Elasticsearch 并直接搜索，而无需先完整恢复到集群中。这样可以利用快照仓库的低成本存储，同时保持数据可查询。

## 使用可搜索快照

可搜索快照通常在 cold 或 frozen 数据层使用，可通过 ILM 的 searchable snapshot 动作自动创建，也可以手动挂载。挂载后的索引表现为普通索引，可以对其执行搜索和聚合，但其数据主要从快照仓库按需加载。

## 工作原理

Elasticsearch 把快照中的索引挂载为只读索引。根据挂载方式不同，索引可以是：

- **完全挂载（fully mounted）**：索引的所有数据在本地缓存，查询性能更好但仍不需要副本；常用于 cold tier。
- **部分挂载（partially mounted）**：只缓存部分数据，其余按需从仓库读取；常用于 frozen tier，存储成本最低但查询较慢。

## 挂载选项

可以手动把快照中的索引挂载为可搜索快照，例如：

```http
POST _snapshot/my_repository/my_snapshot/_mount
{
  "index": "my_index",
  "renamed_index": "my_searchable_index",
  "index_settings": {
    "index.routing.allocation.require._tier": "data_cold"
  },
  "ignore_index_settings": [
    "index.refresh_interval"
  ]
}
```

通过 ILM 的 searchable snapshot 动作挂载时，Elasticsearch 会根据阶段自动设置 `_tier_preference`，把索引放到对应的数据层。

## 降低成本

可搜索快照可以显著降低存储成本：

- **副本成本**：完全挂载索引不需要副本，故障时可从未底层快照恢复，相比普通索引可节省约一半本地存储。
- **数据传输成本**：部分挂载索引只从仓库读取必要数据，适合访问频率很低的数据。

## 备份与恢复可搜索快照

可搜索快照索引的底层数据仍在快照仓库中。删除可搜索快照索引不会删除其底层快照，具体取决于 ILM delete 动作中 `delete_searchable_snapshot` 的设置。备份时仍需按普通快照策略保护底层仓库。

## 可靠性

可搜索快照依赖快照仓库的可用性和性能。仓库访问变慢或不可用时，相关搜索可能变慢或失败。应确保仓库具有高可靠性、足够带宽，并避免 Elasticsearch 之外的进程修改仓库内容。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/searchable-snapshots.html)
