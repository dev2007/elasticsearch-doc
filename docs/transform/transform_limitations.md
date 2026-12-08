# Transform 限制（Transform limitations）

以下限制和已知问题适用于 Elastic transform 功能的 8.18.8 版本，分为配置限制、运行限制和 Kibana 限制。

## 配置限制

### latest transform 会省略以下划线开头的字段名

如果使用 `latest` 类型 transform，且源索引中的字段名以下划线 `_` 开头，这些字段会被视为内部字段，不会出现在目标索引的文档中。

### 正确配置远程集群时支持跨集群搜索

如果使用跨集群搜索，远程集群必须支持 transform 中使用的搜索和聚合。transform 会验证配置；如果验证失败，请确认远程集群支持所使用的查询和聚合。

### 在 transform 中使用脚本

只要聚合支持脚本，transform 就支持。但使用时需注意：

- 字段由脚本创建时，transform 无法推导输出字段的索引映射。此时最好在创建 transform 前自行定义目标索引映射。
- 脚本字段可能增加 transform 的运行时间。
- 如果 `group_by` 中所有分组都使用脚本，transform 无法优化查询，会收到警告信息。

### transform 中 Painless 脚本的弃用警告

如果 transform 包含使用弃用语法的 Painless 脚本，预览或启动时会显示弃用警告。但无法批量检查所有 transform 的弃用警告，因为运行所需查询可能是资源密集型操作，因此升级助手中不会提供此类警告。

### transform 在已索引字段上性能更好

transform 按用户定义的时间字段排序，该字段会被频繁访问。如果时间字段是运行时字段，在查询时计算字段值会显著降低 transform 速度。使用 transform 时应使用已索引字段作为时间字段。

### 持续 transform 的调度限制

持续 transform 会定期检查源数据变化，调度器目前是基本的周期计时器，范围为 1 秒到 1 小时，默认 1 分钟，设计上是「少量、频繁」。选择 `frequency` 时要考虑摄取速率，以及 transform 搜索/索引操作对集群中其他用户的影响。重试也按 `frequency` 间隔发生。

## 运行限制

### 聚合响应可能与目标索引映射不兼容

pivot transform 首次启动时会根据源索引字段类型和所用聚合推导目标索引所需映射。如果字段来自 `scripted_metrics` 或 `bucket_scripts`，会使用动态映射。某些情况下推导出的映射可能与实际数据不兼容，例如数值溢出，或动态映射字段同时包含数字和字符串。如果怀疑发生这种情况，请检查 Elasticsearch 日志。

可以用 preview transform API 查看推导出的映射，即响应中的 `generated_dest_index` 对象。如需自定义映射，可在启动 transform 前用 create index API 创建目标索引；因为索引模板无法覆盖推导出的映射，只有 create index API 能定义自定义映射，索引模板只适用于使用动态映射的脚本派生字段。

### 批处理 transform 可能不考虑已变更文档

批处理 transform 使用 composite 聚合高效遍历所有桶。composite 聚合尚不支持搜索上下文，因此如果在批处理数据帧生成过程中源数据发生变化（删除、更新、新增），结果可能不包含这些变化。

### 持续 transform 的一致性不考虑已删除或更新的文档

transform 允许随着新数据摄入持续重新计算，但也有一些限制。只有实体的时间字段同时更新且落在变更检查范围内时，才会识别该实体的变化。这在设计上适用于新数据带有摄取时间戳的场景。

如果源索引模式范围内的索引被删除（例如删除历史时间索引），连续检查点执行的 composite 聚合会搜索不同的源数据，只存在于已删除索引中的实体不会从数据帧目标索引中移除。根据用例，可能需要在删除后完全重建 transform；或者如果用例能容忍历史归档，可在聚合中加入最大摄取时间戳，以便在查看目标索引时排除最近未更新的结果。

### 删除 transform 不会删除目标索引或 Kibana 索引模式

用 `DELETE _transform/index` 删除 transform 时，目标索引以及可能创建的 Kibana 索引模式都不会被删除，必须单独删除这些对象。

### 聚合页大小的动态调整

transform 开发过程中优先考虑可控性而非性能：宁可在后台安静地花更长时间完成，也不要快速完成并优先占用资源。

composite 聚合适合高基数数据的分页。如果执行 composite 聚合搜索时发生熔断内存异常，会减少请求的桶数重试。该熔断基于集群内所有活动计算，而不只是 transform 的活动，因此可能只是临时的资源可用问题。

批处理 transform 请求的桶数只会向下调整，这可能导致检查点耗时更长。持续 transform 在每个检查点开始时会把桶数重置为默认值，因此 Elasticsearch 日志中可能反复出现熔断异常。transform 默认每批检索 500 个桶，可用 `max_page_search_size` 修改，最小值 10。如果减到最小仍失败，transform 会被置为失败状态。

### 多词条场景的动态调整

每个检查点会识别自上次检查以来变化的实体，并把这些实体作为 terms 查询一页一页传给 transform 的 composite 聚合，然后逐页更新目标索引。页大小由 `max_page_search_size` 定义，它同时决定 composite 聚合搜索返回的桶数，默认 500，最小 10。

索引设置 `index.max_terms_count` 定义 terms 查询中可使用的最大词条数，默认 65536。如果 `max_page_search_size` 超过 `index.max_terms_count`，transform 会失败。使用较小的 `max_page_search_size` 可能导致检查点耗时更长。

### 失败 transform 的处理

失败的 transform 仍作为持久化任务保留，应妥善处理：删除它，或解决根本原因后重新启动。用 API 删除失败的 transform 时，先使用 `_stop?force=true` 停止，再删除。

### 文档尚不可搜索时持续 transform 可能结果不正确

文档索引后到可搜索之间有极短延迟。持续 transform 定期检查上次检查时间到 `now` 减去 `sync.time.delay` 之间变化的实体，这个时间窗口不重叠地向前移动。如果最近索引文档的时间戳落在该窗口内，但文档尚不可搜索，该实体不会被更新。

如果 `sync.time.field` 表示数据摄取时间，且 `sync.time.delay` 为零或很小，更容易出现此问题。

### 对 date nanoseconds 数据类型的支持

如果数据使用 `date_nanos` 数据类型，聚合仍按毫秒分辨率进行。这一限制同样影响 transform 中的聚合。

### 不支持数据流作为目标索引

transform 会更新目标索引中的数据，需要向目标写入。数据流设计为只追加，不能直接发送更新或删除请求，因此不支持把数据流作为 transform 的目标索引。

### 用 ILM 管理目标索引可能导致重复文档

不建议把 ILM 管理的索引用作 transform 目标索引。transform 更新当前目标中的文档，但无法删除 ILM 之前使用过的索引中的文档。当 transform 与 ILM 结合且发生 rollover 时，这可能导致重复文档。

如果要用 ILM 管理基于时间的索引，请考虑改用 Date index name processor；当 transform 包含基于 `date_histogram` 的 `group_by` 时，该处理器不会产生重复文档。

## Kibana 中的限制

### transform 在所有 Kibana 空间中可见

空间可让你在 Kibana 中组织源索引、目标索引和其他已保存对象，并只看到属于该空间的对象。但 transform 是在集群级别管理的长时间运行任务，因此不限于某些空间。可以在 Stack Management > Kibana 中为数据视图实现空间感知，从而授予对 transform 目标索引的权限。

### Kibana 最多列出 1000 个 transform

Kibana 的 transform 管理页面最多列出 1000 个 transform。

### Kibana 可能不支持所有 transform 配置项

某些通过 transform API 提供的配置项在 Kibana 中可能不受支持。完整配置项列表请参考 API 文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-limitations.html)
