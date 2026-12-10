# 时间序列数据流（Time series data stream，TSDS）

时间序列数据流（TSDS）把带时间戳的指标数据建模为一条或多条时间序列。

使用 TSDS 可以更高效地存储指标数据。在我们的基准测试中，存储在 TSDS 中的指标数据比普通数据流少占用 70% 的磁盘空间。具体影响因数据集而异。

## 何时使用 TSDS

普通数据流和 TSDS 都可以存储带时间戳的指标数据。只有当你通常以近实时方式、按 `@timestamp` 顺序向 Elasticsearch 添加指标数据时，才使用 TSDS。

TSDS 仅用于指标数据。对于其他带时间戳的数据（例如日志或链路追踪），请使用日志数据流或普通数据流。

## 与普通数据流的差异

TSDS 的工作方式与普通数据流类似，但有一些关键差异：

- TSDS 匹配的索引模板需要一个带有 `index.mode: time_series` 选项的 `data_stream` 对象。该选项启用大多数 TSDS 相关功能。
- 除 `@timestamp` 外，TSDS 中的每个文档必须包含一个或多个维度字段（dimension）。TSDS 匹配的索引模板必须包含至少一个 `keyword` 维度的映射。TSDS 文档通常还包含一个或多个指标字段（metric）。
- Elasticsearch 为 TSDS 中的每个文档生成隐藏的 `_tsid` 元数据字段。
- TSDS 使用有时间边界的后备索引，把同一时间段的数据存储在同一个后备索引中。
- TSDS 匹配的索引模板必须包含 `index.routing_path` 索引设置。TSDS 使用该设置执行基于维度的路由。
- TSDS 使用内部索引排序，按 `_tsid` 和 `@timestamp` 排序分片段。
- TSDS 文档只支持自动生成的文档 `_id`。对 TSDS 文档而言，`_id` 是文档维度与 `@timestamp` 的哈希。TSDS 不支持自定义文档 `_id`。
- TSDS 使用合成 `_source`，因此会受到应用于 `_source` 字段的一些限制和修改。

时间序列索引可以包含维度或指标之外的字段。

## 什么是时间序列

时间序列是针对特定实体的一系列观测值。这些观测值让你可以跟踪实体随时间的变化。例如，时间序列可以跟踪：

- 一台计算机的 CPU 和磁盘使用量
- 一只股票的价格
- 一个天气传感器的温度和湿度读数

在 TSDS 中，每个 Elasticsearch 文档代表特定时间序列中的一个观测值或数据点。虽然 TSDS 可以包含多条时间序列，但一个文档只能属于一条时间序列。一条时间序列不能跨越多个数据流。

### 维度

维度是共同标识文档所属时间序列的字段名和值。在大多数情况下，维度描述你所测量实体的某个方面。例如，同一天气传感器的文档可能始终具有相同的 `sensor_id` 和 `location` 值。

TSDS 文档由其时间序列和时间戳唯一标识，两者共同用于生成文档 `_id`。因此，具有相同维度和相同时间戳的两个文档被视为重复文档。使用 `_bulk` 端点向 TSDS 添加文档时，第二个具有相同时间戳和维度的文档会覆盖第一个。使用 `PUT /<target>/_create/<_id>` 格式添加单个文档时，如果已存在具有相同 `_id` 的文档，会产生错误。

使用布尔值 `time_series_dimension` 映射参数把字段标记为维度。支持 `time_series_dimension` 参数的字段类型：

- `keyword`
- `ip`
- `byte`
- `short`
- `integer`
- `long`
- `unsigned_long`
- `boolean`

对于 flattened 字段，使用 `time_series_dimensions` 参数把一组字段配置为维度。详情参见 flattened 文档。

维度定义可以通过 passthrough 字段简化。

### 指标

指标是包含数值测量值的字段，以及基于这些测量值的聚合和/或降采样值。虽然不是必需，但 TSDS 中的文档通常包含一个或多个指标字段。

指标与维度的区别在于：维度通常保持不变，而指标会随时间变化，即使很少或很慢。

把字段标记为指标需要使用 `time_series_metric` 映射参数指定指标类型。支持 `time_series_metric` 参数的字段类型：

- `aggregate_metric_double`
- 所有数值字段类型

接受的指标类型因字段类型而异：

**`time_series_metric` 的有效值**

`counter`

只单调递增或重置为 `0` 的累计指标。例如错误计数或已完成任务数。

counter 字段具有额外的语义含义，因为它表示累计计数器。这与 `rate` 聚合配合良好，因为速率可以从累计单调递增计数器推导。但一些聚合（例如 `sum`）对 counter 字段计算的结果没有意义，因为其累计性质。

只有数值和 `aggregate_metric_double` 字段支持 `counter` 指标类型。

由于 counter 字段的累计性质，以下聚合受支持且预期给出有意义的结果：`rate`、`histogram`、`range`、`min`、`max`、`top_metrics` 和 `variable_width_histogram`。为避免影响现有集成和自定义仪表板，也允许以下聚合，即使结果对计数器可能无意义：`avg`、`box plot`、`cardinality`、`extended stats`、`median absolute deviation`、`percentile ranks`、`percentiles`、`stats`、`sum` 和 `value count`。

`gauge`

表示可以任意增减的单一数值的指标。例如温度或可用磁盘空间。

只有数值和 `aggregate_metric_double` 字段支持 `gauge` 指标类型。

`null`（默认）

不是时间序列指标。

## 时间序列模式

TSDS 匹配的索引模板必须包含带 `index_mode: time_series` 选项的 `data_stream` 对象。该选项确保 TSDS 创建的后备索引具有 `time_series` 的 `index.mode` 设置。该设置在后备索引中启用大多数 TSDS 相关功能。

如果将现有数据流转换为 TSDS，只有转换后创建的后备索引才具有 `time_series` 的 `index.mode`。不能更改现有后备索引的 `index.mode`。

### `_tsid` 元数据字段

向 TSDS 添加文档时，Elasticsearch 自动为文档生成 `_tsid` 元数据字段。`_tsid` 是包含文档维度的对象。同一 TSDS 中具有相同 `_tsid` 的文档属于同一条时间序列。

`_tsid` 字段不可查询也不可更新，也无法通过 get document 请求检索文档的 `_tsid`。但可以在聚合中使用 `_tsid` 字段，并使用 `fields` 参数在搜索中检索 `_tsid` 值。

不应依赖 `_tsid` 字段的格式，它可能随版本变化。

### 有时间边界的索引

在 TSDS 中，每个后备索引（包括最新的后备索引）都有可接受的 `@timestamp` 值范围。该范围由 `index.time_series.start_time` 和 `index.time_series.end_time` 索引设置定义。

向 TSDS 添加文档时，Elasticsearch 根据其 `@timestamp` 值把文档添加到合适的后备索引。因此 TSDS 可以向任何可接收写入的 TSDS 后备索引添加文档，即使该索引不是最新的后备索引。

一些 ILM 动作会把源索引标记为只读，或期望索引不再被主动写入以保证良好性能。这些动作包括：Delete、Downsample、Force merge、Read only、Searchable snapshot、Shrink。

在表示可接收写入上限的 `index.time_series.end_time` 索引设置到期之前，索引生命周期管理**不会**继续执行这些动作。

如果没有后备索引能接收文档的 `@timestamp` 值，Elasticsearch 会拒绝该文档。

Elasticsearch 在索引创建和滚动过程中自动配置 `index.time_series.start_time` 和 `index.time_series.end_time` 设置。

### 前瞻时间

使用 `index.look_ahead_time` 索引设置配置可以把文档添加到索引的未来多久。为 TSDS 创建新写索引时，Elasticsearch 把索引的 `index.time_series.end_time` 计算为：

`now + index.look_ahead_time`

在时间序列轮询间隔（由 `time_series.poll_interval` 设置控制）时，Elasticsearch 检查写索引是否满足其索引生命周期策略中的滚动条件。如果不满足，Elasticsearch 刷新 `now` 值并把写索引的 `index.time_series.end_time` 更新为：

`now + index.look_ahead_time + time_series.poll_interval`

此过程持续到写索引滚动。索引滚动时，Elasticsearch 为该索引设置最终的 `index.time_series.end_time` 值。该值与新写索引的 `index.time_series.start_time` 相邻。这确保相邻后备索引的 `@timestamp` 范围始终相接但不重叠。

### 回溯时间

使用 `index.look_back_time` 索引设置配置可以把文档添加到索引的过去多久。为 TSDS 创建数据流时，Elasticsearch 把索引的 `index.time_series.start_time` 计算为：

`now - index.look_back_time`

该设置只在数据流创建时使用，控制第一个后备索引的 `index.time_series.start_time` 索引设置。当需要接受 `@timestamp` 字段值早于 2 小时（`index.look_back_time` 默认值）的文档时，配置此设置会很有用。

### 添加数据的可接受时间范围

TSDS 设计用于摄取当前指标数据。首次创建 TSDS 时，初始后备索引具有：

- `index.time_series.start_time` 值设为 `now - index.look_back_time`
- `index.time_series.end_time` 值设为 `now + index.look_ahead_time`

只有落在该范围内的数据才能被索引。

可以使用 get data stream API 检查写入任何 TSDS 的可接受时间范围。

### 基于维度的路由

在每个 TSDS 后备索引内，Elasticsearch 使用 `index.routing_path` 索引设置把具有相同维度的文档路由到相同分片。

为 TSDS 创建匹配的索引模板时，必须在 `index.routing_path` 设置中指定一个或多个维度。TSDS 中的每个文档必须包含一个或多个与 `index.routing_path` 设置匹配的维度。

`index.routing_path` 设置接受通配符模式（例如 `dim.*`），并可动态匹配新字段。但 Elasticsearch 会拒绝任何添加与 `index.routing_path` 值匹配的脚本字段、运行时字段或非维度字段的映射更新。

passthrough 字段可以配置为维度容器。此时其子字段会自动纳入路由路径。

TSDS 文档不支持自定义 `_routing` 值。同样，TSDS 的映射中不能要求 `_routing` 值。

### 索引排序

Elasticsearch 使用压缩算法压缩重复值。当重复值彼此靠近存储时——同一索引、同一分片、同一分片段中相邻——压缩效果最好。

大多数时间序列数据包含重复值。维度在同一条时间序列的文档间重复。时间序列的指标值也可能随时间缓慢变化。

每个 TSDS 后备索引内部使用索引排序按 `_tsid` 和 `@timestamp` 排序分片段，使重复值更有可能相邻存储以获得更好压缩。TSDS 不支持任何 `index.sort.*` 索引设置。

## 下一步

了解基础知识后，就可以创建 TSDS 或把现有数据流转换为 TSDS。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/tsds.html)
