# 复合查询（Compound queries）

复合查询封装其他复合查询或叶子查询，用于组合它们的结果和评分、更改其行为，或在查询上下文中切换到过滤上下文。

本节包含以下查询：

- [Boolean](./boolean) — 组合 `must`、`filter`、`should`、`must_not` 子句的 `bool` 查询
- [Boosting](./boosting) — 匹配文档同时降低匹配 `negative` 查询的文档评分
- [Constant score](./constant_score) — 封装过滤器并为每个匹配赋予固定评分
- [Disjunction max](./dis_max) — 返回最佳匹配子句的评分加上并列打破
- [Function score](./function_score) — 用函数（weight、field_value_factor、random、decay、script_score）修改评分

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/compound-queries.html)
