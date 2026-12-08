# Rollup 聚合限制（Rollup aggregation limitations）

此功能自 8.11.0 起已弃用。Rollup 将在未来版本中移除，请迁移到降采样。

字段如何汇总/聚合存在一些限制。本页列出主要限制，以便你提前了解。

## 有限的聚合组件

Rollup 功能允许字段使用以下聚合进行分组：

- Date Histogram 聚合
- Histogram 聚合
- Terms 聚合

数值字段允许指定以下指标：

- Min 聚合
- Max 聚合
- Sum 聚合
- Average 聚合
- Value Count 聚合

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/rollup-agg-limitations.html)
