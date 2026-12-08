# Transform 概览（Transform overview）

可以选择两种方式转换数据：pivot（透视）或 latest（最新）。

- 所有 transform 都不会修改源索引，而是创建一个专用于转换后数据的新索引。
- API 提供的 transform 配置项可能多于 Kibana 中的选项，完整配置请参见 API 文档。

transform 是持久化任务，存储在集群状态中，因此对节点故障具有韧性。更多机制细节参见检查点工作原理与错误处理。

## Pivot transform

可以用 transform 把数据透视成以实体为中心的新索引。通过转换和汇总数据，可以用不同且有趣的方式可视化和分析数据。

很多 Elasticsearch 索引按事件流组织，每个事件是一个独立文档，例如一次商品购买。transform 能把这类数据汇总为更有条理、更便于分析的格式，例如汇总某个客户的所有购买。

定义 pivot 时，先选择一个或多个用于分组的字段，可以是类别字段（terms）和数值字段；数值字段按指定间隔分桶。第二步决定如何聚合分组数据。此外还可以添加查询进一步限定聚合范围。

transform 执行 composite 聚合，对源索引查询定义的所有数据分页，聚合输出存入目标索引。每次查询源索引都会创建一个检查点。可以选择让 transform 只运行一次或持续运行。批处理 transform 是单次操作，只有一个检查点；持续 transform 会随着新源数据摄入不断递增并处理检查点。

例如经营一家卖衣服的网店，每笔订单生成一个文档，包含唯一订单 ID、商品名称和类别、价格、数量、下单日期和客户信息。如果希望查看上一个财年各类别的销售额，可定义一个 transform，按商品类别和订单日期分组，订单日期间隔设为一年，再添加订单数量的 sum 聚合。结果是以实体为中心的索引，显示去年每个商品类别售出的商品数量。

## Latest transform

latest 类型 transform 可把最新文档复制到新索引。需要指定一个或多个字段作为分组的唯一键，以及一个按时间顺序排序的日期字段。例如可用它跟踪每个客户的最新购买或每台主机的最新事件。

与 pivot 一样，latest transform 可以运行一次或持续运行。它对源索引中的数据执行 composite 聚合，并把输出存入目标索引。持续运行时，新的唯一键值会自动加入目标索引，已有键值的最新文档会在每个检查点自动更新。

## 性能注意事项

transform 先对源索引执行搜索聚合，再把结果索引到目标索引，因此耗时和资源消耗不会低于聚合和索引过程本身。

如果 transform 需要处理大量历史数据，初始阶段（尤其第一个检查点）资源占用会很高。

为获得更好性能，应确保搜索聚合和查询已优化，并且 transform 只处理必要数据。可以考虑给 transform 添加源查询以缩小处理范围，也要考虑集群是否有足够资源同时支持 composite 聚合搜索和结果索引。

如果希望把对集群的影响摊开（代价是 transform 变慢），可以在创建或更新 transform 时设置 `docs_per_second` 限制来限制搜索和索引请求速率。要计算当前速率，可以使用 get transform stats API 中的信息：

```text
documents_processed / search_time_in_ms * 1000
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-overview.html)
