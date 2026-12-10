# 近似 kNN 搜索调优（Tune approximate kNN search）

Elasticsearch 支持近似 k 近邻（kNN）搜索，可以高效查找与查询向量最接近的 k 个向量。由于近似 kNN 搜索的工作方式与其他查询不同，其性能有一些特殊注意事项。

其中许多建议也有助于提升搜索速度。对近似 kNN 而言，索引算法在底层运行搜索以构建向量索引结构，因此这些建议同样有助于提升索引速度。

## 减少向量内存占用

默认 `element_type` 为 `float`，但可以在索引时通过量化（quantization）自动量化。量化可以把所需内存减少 4 倍、8 倍甚至高达 32 倍，但也会降低向量精度并增加该字段的磁盘使用量（分别最多增加 25%、12.5% 或 3.125%）。磁盘增加是因为 Elasticsearch 同时存储量化和未量化向量。例如对 40GB 浮点向量做 int8 量化时，会额外存储 10GB 量化向量数据；总磁盘使用量为 50GB，但快速搜索的内存使用量降至 10GB。

对 `dim` 大于等于 384 的 `float` 向量，强烈建议使用量化索引。

## 降低向量维度

kNN 搜索速度与向量维度数呈线性关系，因为每次相似度计算都要考虑两个向量的每个元素。应尽量使用低维向量。一些嵌入模型提供不同「尺寸」，有低维和高维选项。也可以试验 PCA 等降维技术。试验不同方法时，务必测量对相关性的影响，确保搜索质量仍可接受。

## 从 `_source` 中排除向量字段

Elasticsearch 把索引时传入的原始 JSON 文档存储在 `_source` 字段。默认情况下，搜索结果的每个命中包含完整文档 `_source`。当文档包含高维 `dense_vector` 字段时，`_source` 可能非常大且加载昂贵，这可能显著拖慢 kNN 搜索速度。

> reindex、update 和 update by query 操作通常需要 `_source` 字段。禁用字段存储可能导致这些操作出现意外行为，例如 reindex 后的新索引可能不包含 `dense_vector` 字段。

可以通过 `excludes` 映射参数禁止在 `_source` 中存储 `dense_vector` 字段。这可以避免在搜索时加载和返回大向量，并缩小索引大小。被排除的向量仍可用于 kNN 搜索，因为它依赖独立的数据结构执行搜索。使用 `excludes` 前请了解从 `_source` 排除字段的缺点。

另一种选择是使用合成 `_source`。

## 确保数据节点有足够内存

Elasticsearch 使用 HNSW 算法做近似 kNN 搜索。HNSW 是基于图的算法，只有大部分向量数据驻留内存时才能高效工作。应确保数据节点有至少足够的 RAM 容纳向量数据和索引结构。可以用 Analyze index disk usage API 检查向量数据大小。

不同 element 类型和量化级别的估算：

- `element_type: float`：`num_vectors * num_dimensions * 4`
- `element_type: float` 且 `quantization: int8`：`num_vectors * (num_dimensions + 4)`
- `element_type: float` 且 `quantization: int4`：`num_vectors * (num_dimensions/2 + 4)`
- `element_type: float` 且 `quantization: bbq`：`num_vectors * (num_dimensions/8 + 14)`
- `element_type: byte`：`num_vectors * num_dimensions`
- `element_type: bit`：`num_vectors * (num_dimensions/8)`

使用 HNSW 时图也必须在内存中，估算所需字节用 `num_vectors * 4 * HNSW.m`。`HNSW.m` 默认 16，即默认 `num_vectors * 4 * 16`。

注意所需 RAM 指文件系统缓存，与 Java 堆无关。

数据节点还应为其他 RAM 需求留出缓冲。例如索引可能还包含文本字段和数值字段，它们同样受益于文件系统缓存。建议用你的特定数据集跑基准测试，确保有足够内存获得良好搜索性能。

## 预热文件系统缓存

运行 Elasticsearch 的机器重启后，文件系统缓存为空，操作系统把索引热点区域加载到内存需要时间。可以使用 `index.store.preload` 设置显式告诉操作系统按文件扩展名优先加载哪些文件。

在太多索引或文件上急切加载，若缓存不足以容纳所有数据，反而会拖慢搜索。请谨慎使用。

近似 kNN 搜索使用的文件扩展名（按量化类型划分）：

- `vex`：HNSW 图
- `vec`：所有未量化向量值（包括 `float`、`byte`、`bit`）
- `veq`：以 `quantization: int4` 或 `int8` 索引的量化向量
- `veb`：以 `quantization: bbq` 索引的二进制向量
- `vem`、`vemf`、`vemq`、`vemb`：元数据，通常很小，无需预加载

一般而言，使用量化索引时应只预加载相关量化值和 HNSW 图。预加载原始向量没有必要且可能适得其反。

## 减少索引段数量

Elasticsearch 分片由段（segment）组成。对近似 kNN 搜索，Elasticsearch 把每个段的向量值存为单独的 HNSW 图，因此 kNN 搜索必须检查每个段。最近的 kNN 搜索并行化让跨多段搜索快了很多，但段更少时 kNN 搜索仍可快数倍。默认情况下 Elasticsearch 通过后台合并进程定期把小段合并为大段。如果不够，可以显式采取措施减少索引段数。

### 增大最大段大小

`index.merge.policy.max_merged_segment` 控制合并过程中创建的段的最大大小。增大该值可以减少索引段数。默认 5GB，对高维向量可能太小。考虑增大到 10GB 或 20GB。

### 批量索引期间创建大段

常见模式是先做初始批量上传，再让索引可搜索。可以调整索引设置鼓励 Elasticsearch 创建更大的初始段，而不是强制合并：

- 确保批量上传期间没有搜索，并把 `index.refresh_interval` 设为 `-1` 禁用刷新，避免创建额外段。
- 给 Elasticsearch 较大的索引缓冲，让它在 flush 前接受更多文档。默认 `indices.memory.index_buffer_size` 为堆大小的 10%，32GB 这样的大堆通常足够。要允许使用完整索引缓冲，还应增大 `index.translog.flush_threshold_size` 上限。

## 避免搜索期间的重索引

主动索引文档会对近似 kNN 搜索性能产生负面影响，因为索引线程会抢占搜索的计算资源。同时索引和搜索时，Elasticsearch 还会频繁刷新，产生多个小段，进一步损害搜索性能（段越多近似 kNN 搜索越慢）。

尽可能避免在近似 kNN 搜索期间重度索引。如果需要重建全部数据（例如向量嵌入模型变更），最好把新文档 reindex 到单独索引而不是原地更新。这可以避免上述拖慢，并防止频繁文档更新导致的昂贵合并操作。

## 在 Linux 上使用适度的预读值避免页缓存抖动

搜索会产生大量随机读 I/O。底层块设备的预读值很大时，可能产生大量不必要的读 I/O，尤其当文件通过内存映射访问时。

大多数 Linux 发行版对单个普通设备使用合理的 128KiB 预读值，但使用软件 RAID、LVM 或 dm-crypt 时，承载 Elasticsearch `path.data` 的块设备预读值可能非常大（几 MiB 量级），通常会导致严重的页缓存抖动，损害搜索性能。

用 `lsblk -o NAME,RA,MOUNTPOINT,TYPE,SIZE` 检查当前值（KiB）。建议预读值 128KiB。`blockdev` 以 512 字节扇区为单位，例如把 `/dev/nvme0n1` 临时设为 128KiB 用 `blockdev --setra 256 /dev/nvme0n1`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/tune-knn-search.html)
