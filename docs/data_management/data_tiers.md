# 数据层（Data tiers）

数据层（data tier）是集群中共享同一 data node 角色、并配备与该角色相称硬件配置的节点集合。Elastic 建议同一层中的节点使用相同硬件配置，以避免热点问题。

使用哪些数据层以及如何使用，取决于数据的类别：

**内容数据（content data）**

- content tier 节点处理非时间序列索引（如产品目录）的索引和查询负载。

**时间序列数据（time series data）**

- hot tier 节点处理时间序列数据（如日志或指标）的索引负载，保存最新、最频繁访问的数据。
- warm tier 节点保存访问频率较低、很少需要更新的时间序列数据。
- cold tier 节点保存访问不频繁、通常不更新的时间序列数据。为节省空间，可以在 cold tier 保留可搜索快照的完全挂载索引。这些完全挂载索引不需要副本，相比普通索引可将所需磁盘空间减少约 50%。
- frozen tier 节点保存极少访问且永不更新的时间序列数据。该层只存储可搜索快照的部分挂载索引，可把存储容量进一步扩展至 warm tier 的 20 倍。

Elasticsearch 节点的性能往往受底层存储和硬件配置限制。Elasticsearch 假定同一数据层中的节点共享相同硬件配置（CPU、RAM、磁盘容量等）；资源不对等的节点更容易出现热点。

数据层的使用方式通常取决于数据类别：

- 内容数据在整个生命周期中都留在 content tier。
- 时间序列数据可根据性能、弹性和保留要求，依次经过热度递减的数据层（hot、warm、cold、frozen）。可以使用数据流生命周期或自定义索引生命周期管理自动完成这些转换。

## 可用数据层

### Content tier

content tier 中的数据通常是产品目录或文章归档等条目集合。与时间序列数据不同，内容的价值随时间基本保持不变，因此没有理由随数据老化把它移到性能特征不同的层。内容数据通常有较长的保留要求，而且无论数据多旧都希望能快速检索。

content tier 节点通常针对查询性能做了优化——优先考虑处理能力而非 IO 吞吐量，以便快速处理复杂搜索和聚合。它们也负责索引，但内容数据的摄取速率通常不如日志和指标等时间序列数据高。从弹性角度看，该层索引应配置一个或多个副本。

content tier 是必需的，通常与 hot tier 部署在同一节点分组中。系统索引以及不属于数据流的索引会自动分配到 content tier。

### Hot tier

hot tier 是 Elasticsearch 处理时间序列数据的入口，保存最新、搜索最频繁的时间序列数据。hot tier 节点需要同时具备快速的读写能力，因此需要更多硬件资源和更快的存储（SSD）。为保证弹性，该层索引应配置一个或多个副本。

hot tier 是必需的。作为数据流一部分创建的新索引会自动分配到 hot tier。

### Warm tier

当时间序列数据的查询频率低于 hot tier 中最近索引的数据时，就可以移到 warm tier。warm tier 通常保存最近几周的数据，仍允许更新但可能很少发生。warm tier 节点的速度通常不必像 hot tier 那样快。为保证弹性，该层索引应配置一个或多个副本。

### Cold tier

当不再需要定期搜索时间序列数据时，可以把它从 warm tier 移到 cold tier。该层仍可搜索，但通常针对更低的存储成本而非搜索速度做了优化。

为了更节省存储，可以在 cold tier 保留可搜索快照的完全挂载索引。与普通索引不同，这些完全挂载索引不需要副本即可保证可靠性；发生故障时可以从底层快照恢复数据，从而可能将数据所需的本地存储减半。在 cold tier 使用完全挂载索引需要快照仓库，且索引是只读的。

也可以不使用可搜索快照，而是在 cold tier 用带副本的普通索引存储数据。这样可以把较旧的数据放在更便宜的硬件上，但与 warm tier 相比并不会减少所需磁盘空间。

### Frozen tier

当数据不再被查询或极少被查询时，可以从 cold tier 移到 frozen tier，并在其生命周期余下时间留在那里。

frozen tier 需要快照仓库。它使用部分挂载索引从快照仓库存储和加载数据，既减少本地存储和运营成本，又仍能搜索冻结数据。由于 Elasticsearch 有时必须从快照仓库获取冻结数据，frozen tier 上的搜索通常比 cold tier 慢。

## 配置数据层

按部署类型遵循相应说明配置数据层。

**Elasticsearch Service 或 Elastic Cloud Enterprise**

Elastic Cloud 部署的默认配置包含一个共享层，用于 hot 和 content 数据。该层是必需的，无法移除。

创建部署时添加 warm、cold 或 frozen 层：

1. 在「创建部署」页面点击「高级设置」。
2. 对要添加的数据层点击「+ 添加容量」。
3. 点击页面底部的「创建部署」保存更改。

为已有部署添加数据层：

1. 登录 Elastic Cloud 控制台。
2. 在「部署」页面选择你的部署。
3. 在部署菜单中选择「编辑」。
4. 对要添加的数据层点击「+ 添加容量」。
5. 点击页面底部的「保存」保存更改。

要移除数据层，请参考「禁用数据层」。

**自管部署**

对于自管部署，每个节点的 data 角色在 `elasticsearch.yml` 中配置。例如，集群中性能最高的节点可以同时分配给 hot 和 content 层：

```yaml
node.roles: ["data_hot", "data_content"]
```

建议 frozen tier 使用专用节点。

## 数据层索引分配

`index.routing.allocation.include._tier_preference` 设置决定索引应分配到哪个层。

创建索引时，Elasticsearch 默认把 `_tier_preference` 设为 `data_content`，自动把索引分片分配到 content tier。当 Elasticsearch 作为数据流的一部分创建索引时，默认设为 `data_hot`，自动分配到 hot tier。

创建索引时可以通过索引模板或在创建索引请求体中显式设置首选项，覆盖默认设置。创建后也可以通过更新索引设置覆盖。

该设置还接受按优先顺序排列的多个层，以避免首选层没有可用节点时索引保持未分配。例如，ILM 把索引迁移到 cold 阶段时，会把 `_tier_preference` 设为 `data_cold,data_warm,data_hot`。

要移除数据层首选项，把 `_tier_preference` 设为 `null`。这样索引可以分配到集群中的任何数据节点；设为 `null` 不会恢复默认值。注意对于受管索引，migrate 动作可能会重新设置新值。

## 查看当前数据层首选项

可以通过查询索引设置来检查现有索引的数据层首选项：

```http
GET /my-index-000001/_settings?filter_path=*.settings.index.routing.allocation.include._tier_preference
```

## 故障排查

`_tier_preference` 设置可能与其他分配设置冲突，导致分片无法分配。当集群尚未完全迁移到数据层时可能出现这种冲突。该设置不会取消已分配分片的分配，但可能阻止它从当前位置迁移到指定数据层。排查时可调用集群分配解释 API，并指定疑似有问题的分片。

## 自动数据层迁移

ILM 通过 migrate 动作自动让受管索引在可用数据层之间转换。默认情况下，该动作会自动注入每个阶段。也可以显式指定 migrate 动作并设置 `"enabled": false` 来禁用自动迁移，例如在使用 allocate 动作手动指定分配规则时。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/data-tiers.html)
