# Rollup 搜索限制（Rollup search limitations）

此功能自 8.11.0 起已弃用。Rollup 将在未来版本中移除，请迁移到降采样。

Rollup 以灵活性换取存储效率，因为汇总数据无法保留全部原始细节。

## 每次搜索只能有一个 rollup 索引

Rollup 搜索端点接受一个或多个索引，但一次只能指定**一个** rollup 索引。规则如下：

- 至少指定一个索引或索引模式；
- 不允许省略 index 参数或使用 `_all`；
- 可以指定多个普通（非 rollup）索引；
- 只能指定一个 rollup 索引；
- 可以使用索引模式，但如果模式匹配到多个 rollup 索引会抛异常。

例如，搜索一个 rollup 索引加普通索引是允许的；同一请求中搜索两个 rollup 索引不允许；使用解析到多个 rollup 索引的模式也不允许。原因是为查询选择「最佳」rollup 任务很复杂，选错可能导致聚合结果不准确，例如重复计数或指标错误。

## 只能聚合已存储的内容

Rollup 搜索只能使用 rollup 任务中配置并存储的字段和聚合。如果字段已存储，但没有以请求的聚合类型存储，查询会失败。例如任务中保存了 `temperature` 字段的某个指标，但没有保存 `avg`，那么请求 `temperature` 的 `avg` 无效，会返回 400 错误，说明没有 rollup 任务为该字段提供请求的聚合。

## 间隔粒度

Rollup 数据按配置的时间间隔存储，由 rollup 配置中的 `date_histogram` 分组定义。

- 搜索/聚合间隔必须大于等于 rollup 间隔；
- 小于配置间隔的请求不可用，会抛异常；
- 请求间隔必须是配置 rollup 间隔的整数倍。

例如按小时汇总的数据可以用小时或更大间隔查询；按 `3d` 汇总时，`3d`、`6d`、`9d` 有效，而 `4d` 不行。Rollup 搜索端点支持「升采样」间隔，因此建议只配置一个使用最小所需粒度的 rollup 任务，让搜索请求按需升采样。如果一个 rollup 索引中有多个不同间隔的任务，搜索端点会识别并使用满足请求的最大间隔任务。

## 有限的查询组件

Rollup 搜索只支持有限的查询组件。

允许的查询：

- Term query
- Terms query
- Range query
- MatchAll query
- 复合查询，如 Boolean、Boosting、ConstantScore 等

限制：查询只能引用 rollup 任务中保存为分组的字段。例如要按 keyword 字段 `hostname` 过滤，任务中必须把 `hostname` 配置为 terms 分组。不支持的查询或引用未配置字段的查询会抛异常。

## 时区

Rollup 文档按任务 `date_histogram` 分组中配置的时区存储。如果未指定时区，rollup 时间戳默认为 UTC。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/rollup-search-limitations.html)
