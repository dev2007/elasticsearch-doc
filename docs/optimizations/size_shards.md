# 为分片选择合适大小（Size your shards）

## 什么是分片

分片是 Elasticsearch 的基本存储单元。每个索引被划分为一个或多个分片，以便在集群节点间分发数据和工作负载。这种划分让 Elasticsearch 能够处理大型数据集并高效执行搜索和索引等操作。更多分片细节参见「节点与分片」。

## 通用指南

平衡分片的数量和大小对集群的性能和稳定性非常重要：

- 分片过多会降低搜索性能并使集群不稳定，这称为过度分片（oversharding）。
- 过大的分片会拖慢搜索操作并延长故障后的恢复时间。

为避免上述状态，实施以下指南：

### 通用大小指南

- 分片大小目标在 10GB 到 50GB 之间
- 每个分片的文档数保持在 2 亿以下

### 分片分布指南

为确保每个节点最优工作，应在节点间均匀分布分片。分布不均会导致部分节点工作更重，造成性能下降和不稳定。

虽然 Elasticsearch 会自动平衡分片，但需要为索引配置合适的分片和副本数以实现跨节点均匀分布。

如果使用数据流，每个数据流由一系列索引支撑，每个索引可能有多个分片。

除这些通用指南外，还应制定考虑你的特定基础设施、用例和性能预期的分片策略。

## 制定分片策略

防止过度分片和其他分片相关问题的最佳方式是制定分片策略。分片策略帮助你确定并维护集群的最佳分片数，同时限制这些分片的大小。

遗憾的是没有放之四海皆准的分片策略。在一种环境中有效的策略在另一种环境可能无法扩展。好的分片策略必须考虑你的基础设施、用例和性能预期。

制定分片策略的最佳方式是使用与生产环境相同的查询和索引负载，在生产硬件上对生产数据做基准测试。随着测试不同分片配置，用 Kibana 的 Elasticsearch 监控工具跟踪集群的稳定性和性能。

Elasticsearch 节点的性能往往受限于底层存储的性能。查阅针对索引和搜索的存储优化建议。

以下各节提供设计分片策略时应考虑的注意事项。如果集群已经过度分片，参见「减少集群分片数」。

## 大小考量

制定分片策略时注意以下事项。

### 搜索在每个分片的单线程上运行

大多数搜索命中多个分片。每个分片在单个 CPU 线程上运行搜索。虽然一个分片可以并发运行多个搜索，跨大量分片的搜索会耗尽节点的搜索线程池，导致低吞吐和慢速搜索。

### 每个索引、分片、段和字段都有开销

每个索引和分片都需要一些内存和 CPU 资源。多数情况下，少量大分片比许多小分片使用更少资源。

段在分片的资源使用中扮演重要角色。大多数分片包含多个存储索引数据的段。Elasticsearch 把一些段元数据保存在堆内存以便搜索时快速检索。分片增长时，其段会被合并为更少、更大的段，减少段数意味着更少的堆内元数据。

每个映射字段也在内存使用和磁盘空间上有开销。默认 Elasticsearch 为索引的每篇文档的每个字段自动创建映射，但可以关闭该行为以控制映射。

此外每个段对每个映射字段需要少量堆内存。这种每段每字段的堆开销包括字段名副本（如适用以 ISO-8859-1 编码，否则 UTF-16）。通常不明显，但如果分片段数很多且映射字段很多或字段名很长，需要考虑此开销。

### Elasticsearch 在数据层内自动平衡分片

集群节点分组为数据层。Elasticsearch 在每层内尽量把索引分片分散到尽可能多的节点。新增节点或节点故障时，Elasticsearch 自动把索引分片重新平衡到该层剩余节点。

## 最佳实践

在适用处，把以下最佳实践作为分片策略的起点。

### 删除索引而非文档

删除的文档不会立即从 Elasticsearch 文件系统移除。Elasticsearch 在每个相关分片上标记文档为已删除，被标记的文档在定期段合并期间移除之前继续占用资源。

尽量删除整个索引。Elasticsearch 可以立即从文件系统移除已删除索引并释放资源。

### 对时间序列数据使用数据流和 ILM

数据流让你把时间序列数据存储在多个基于时间的后备索引中。可以使用索引生命周期管理（ILM）自动管理这些后备索引。

这种设置的一个优势是自动滚动：当前写索引达到 `max_primary_shard_size`、`max_age`、`max_docs` 或 `max_size` 阈值时创建新写索引。索引不再需要时，用 ILM 自动删除并释放资源。

ILM 还便于随时间调整分片策略：

- **想减少新索引的分片数？** 更改数据流匹配索引模板中的 `index.number_of_shards` 设置。
- **想要更大的分片或更少后备索引？** 提高 ILM 策略的滚动阈值。
- **需要跨更短时间间隔的索引？** 通过降低策略 delete 阶段的 `min_age` 阈值更快删除旧索引来抵消增加的分片数。

每个新的后备索引都是进一步调优策略的机会。

### 目标是每分片最多 2 亿文档，或大小在 10GB 到 50GB 之间

每个分片都有开销，包括集群管理和搜索性能。搜索一千个 50MB 分片比搜索单个包含相同数据的 50GB 分片代价高得多。但非常大的分片也会造成搜索变慢，故障后恢复时间更长。

分片的物理大小没有硬限制，每个分片理论上最多可容纳约二十亿篇文档。但经验表明，只要每分片文档数保持在 2 亿以下，10GB 到 50GB 之间的分片通常对许多用例都适用。

根据网络和用例可以使用更大的分片；对 Enterprise Search 及类似用例可能适合更小的分片。

如果使用 ILM，把滚动动作的 `max_primary_shard_size` 阈值设为 `50gb` 以避免超过 50GB 的分片，把 `min_primary_shard_size` 阈值设为 `10gb` 以避免小于 10GB 的分片。

用 cat shards API 查看分片当前大小：

```http
GET _cat/shards?v=true&h=index,prirep,shard,store&s=prirep,store&bytes=gb
```

`pri.store.size` 显示索引所有主分片的合并大小：

```text
index                                 prirep shard store
.ds-my-data-stream-2099.05.06-000001  p      0    50gb
```

如果索引分片因超过建议的 50GB 而性能下降，可以考虑修正分片大小。分片不可变，大小固定，必须以修正后的设置复制索引。这需要先确保有足够磁盘复制数据，然后通过以下方式之一复制：

- 运行 Split Index 增加主分片数
- 创建设置正确的目标索引，然后运行 Reindex

注意 Restore Snapshot 和/或 Clone Index 不足以解决分片大小问题。

源索引数据复制到目标索引后可以移除源索引。可以针对目标索引创建别名，使用源索引原名指向它以保持连续性。

### 主节点候选节点每 3000 个索引至少 1GB 堆

主节点可管理的索引数与其堆大小成正比。每个索引所需堆内存取决于映射大小和每索引分片数等因素。

一般经验法则：主节点每 GB 堆少于 3000 个索引。例如集群的专用主节点各有 4GB 堆，则应少于 12000 个索引。如果主节点不是专用节点，同样的容量指导适用：集群中每 3000 个索引，每个主节点候选节点应保留至少 1GB 堆。

注意该规则定义主节点可管理索引的绝对上限，但不保证涉及这么多索引的搜索或索引的性能。还必须确保数据节点有足够资源应对工作负载，整体分片策略满足所有性能要求。

用 cat nodes API 检查每个节点配置的堆大小：

```http
GET _cat/nodes?v=true&h=heap.max
```

用 cat shards API 检查每节点分片数：

```http
GET _cat/shards?v=true
```

### 添加足够节点以保持在集群分片限制内

集群分片限制阻止每节点超过 1000 个非冻结分片，以及每个专用冻结节点 3000 个冻结分片。确保集群中有足够多的各类型节点处理所需分片数。

### 为字段映射器和开销预留足够堆

映射字段在每个节点消耗一些堆内存，并在数据节点上需要额外堆。确保每个节点有足够堆容纳映射，并为工作负载相关开销留出额外空间。以下各节说明如何确定这些堆需求。

#### 集群状态中的映射元数据

集群中每个节点都有集群状态副本，包括每个索引的字段映射信息。这些信息有堆开销。可以用 Cluster stats API 获取去重压缩后所有映射总大小的堆开销：

```http
GET _cluster/stats?human&filter_path=indices.mappings.total_deduplicated_mapping_size*
```

#### 检索堆大小与字段映射器开销

可以用 Nodes stats API 获取每个节点的两个相关指标：

- 每个节点的堆大小。
- 每节点字段的额外预估堆开销。这特定于数据节点：除上述集群状态字段信息外，数据节点持有的索引的每个映射字段还有额外堆开销。非数据节点该字段可能为零。

```http
GET _nodes/stats?human&filter_path=nodes.*.name,nodes.*.indices.mappings.total_estimated_overhead*,nodes.*.jvm.mem.heap_max*
```

#### 考虑额外堆开销

除上述两个字段开销指标外，还必须为 Elasticsearch 的基线使用以及工作负载（如索引、搜索和聚合）预留足够堆。0.5GB 额外堆足以应付许多合理的工作负载，很轻的负载可能需要更少，重负载可能需要更多。

#### 示例

以上述数据节点的输出为例，节点堆至少需要：

- 集群状态字段信息 1 GB。
- 数据节点字段的额外预估堆开销 1 GB。
- 其他开销的额外堆 0.5 GB。

示例节点堆最大 4GB，足以满足总需求 2.5GB。

如果节点的堆最大值不足，考虑避免不必要的字段、扩容集群或重新分配索引分片。

注意上述规则不一定保证涉及大量索引的搜索或索引的性能。还必须确保数据节点有足够资源应对工作负载，整体分片策略满足所有性能要求。

### 避免节点热点

如果把太多分片分配给特定节点，该节点可能成为热点。例如单个节点包含索引量很大的索引的过多分片时，该节点很可能出问题。

为防止热点，使用 `index.routing.allocation.total_shards_per_node` 索引设置显式限制单节点分片数。可以通过 update index settings API 配置：

```http
PUT my-index-000001/_settings
{
  "index": {
    "routing.allocation.total_shards_per_node": 5
  }
}
```

### 避免不必要的映射字段

默认 Elasticsearch 为索引的每篇文档的每个字段自动创建映射。每个映射字段对应磁盘上的一些数据结构，用于该字段的高效搜索、检索和聚合。每个映射字段的详细信息也保存在内存中。多数情况下这些开销是不必要的，因为字段未用于任何搜索或聚合。使用显式映射而非动态映射来避免创建从不使用的字段。如果一组字段通常一起使用，考虑用 `copy_to` 在索引时合并它们。如果字段很少使用，改为运行时字段可能更好。

可以用 Field usage stats API 了解哪些字段正在使用，用 Analyze index disk usage API 分析映射字段的磁盘使用。注意不必要的映射字段也有内存开销和磁盘使用。

## 减少集群分片数

如果集群已经过度分片，可以用以下一种或多种方法减少分片数。

### 创建覆盖更长时段的索引

如果使用 ILM 且保留策略允许，避免为滚动动作使用 `max_age` 阈值。改用 `max_primary_shard_size` 避免创建空索引或许多小分片。

如果保留策略需要 `max_age` 阈值，增大它以创建覆盖更长时段的索引。例如不创建每日索引，而创建每周或每月索引。

### 删除空索引或不需要的索引

如果基于 `max_age` 阈值滚动索引，可能无意中创建没有文档的索引。这些空索引没有益处但仍消耗资源。

可以用 cat count API 找到空索引：

```http
GET _cat/count/my-index-000001?v=true
```

找到空索引列表后，用 delete index API 删除它们，也可以删除其他不需要的索引：

```http
DELETE my-index-000001
```

### 在非高峰时段强制合并

如果不再向索引写入，可以用 force merge API 把小段合并为大段。这可以减少分片开销并提升搜索速度。但强制合并是资源密集型的。尽可能在非高峰时段运行：

```http
POST my-index-000001/_forcemerge
```

### 收缩现有索引以减少分片

如果不再向索引写入，可以用 shrink index API 减少其分片数。

ILM 在 warm 阶段也有针对索引的 shrink 动作。

### 合并较小索引

也可以用 reindex API 把具有相似映射的索引合并为一个大型索引。对时间序列数据，可以把短时段的索引 reindex 到覆盖更长时间的索引。例如把 10 月的每日索引（如 `my-index-2099.10.11`）reindex 到月度 `my-index-2099.10` 索引。reindex 后删除小索引：

```http
POST _reindex
{
  "source": {
    "index": "my-index-2099.10.*"
  },
  "dest": {
    "index": "my-index-2099.10"
  }
}
```

## 排查分片相关错误

以下是常见分片相关错误的解决方法。

### `this action would add [x] total shards, but this cluster currently has [y]/[z] maximum shards open;`

`cluster.max_shards_per_node` 集群设置限制集群的最大开放分片数。该错误表示操作会超出此限制。

如果确信更改不会破坏集群稳定性，可以用 cluster update settings API 临时提高限制并重试操作：

```http
PUT _cluster/settings
{
  "persistent": {
    "cluster.max_shards_per_node": 1200
  }
}
```

这种提高应只是临时的。长期解决方案建议向过度分片的数据层添加节点或减少集群分片数。更改后用 cluster stats API 获取集群当前分片数：

```http
GET _cluster/stats?filter_path=indices.shards.total
```

长期方案到位后，建议重置 `cluster.max_shards_per_node` 限制：

```http
PUT _cluster/settings
{
  "persistent": {
    "cluster.max_shards_per_node": null
  }
}
```

### `Number of documents in the shard cannot exceed [2147483519]`

每个 Elasticsearch 分片是独立的 Lucene 索引，因此受 Lucene `MAX_DOC` 限制，最多 2,147,483,519（`(2^31)-129`）篇文档。此每分片限制适用于 Index stats API 报告的 `docs.count` 加 `docs.deleted` 之和。超出此限制会产生如下错误：

```text
Elasticsearch exception [type=illegal_argument_exception, reason=Number of documents in the shard cannot exceed [2147483519]]
```

该计算可能与 Count API 的计算不同，因为 Count API 不包括嵌套文档也不计入已删除文档。

此限制远高于建议的每分片约 2 亿文档的最大值。

遇到此问题时，尝试用 Force Merge API 合并掉一些已删除文档来缓解：

```http
POST my-index-000001/_forcemerge?only_expunge_deletes=true
```

这会启动异步任务，可通过 Task Management API 监控。删除不需要的文档，或把索引 split 或 reindex 到更多分片的索引也可能有帮助。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/size-your-shards.html)
