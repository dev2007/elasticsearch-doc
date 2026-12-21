# ES|QL（Elasticsearch Query Language）

Elasticsearch 查询语言（ES|QL）提供了一种强大的方式来过滤、转换和分析存储在 Elasticsearch（未来还包括其他运行时）中的数据。它旨在让最终用户、SRE 团队、应用开发人员和管理员都易于学习和使用。

用户可以编写 ES|QL 查询来查找特定事件、执行统计分析并生成可视化。它支持广泛的命令和函数，使用户能够执行各种数据操作，如过滤、聚合、时间序列分析等。

Elasticsearch 查询语言（ES|QL）使用「管道」（`|`）以逐步的方式操作和转换数据。这种方法允许用户组合一系列操作，其中一个操作的输出成为下一个操作的输入，从而实现复杂的数据转换和分析。

ES|QL 文档分为以下几节：

- **[Getting started](./getting_started)** — 帮助你开始使用 ES|QL 的教程。
- **ES|QL reference** — ES|QL 语法的参考文档：命令参考，以及函数和操作符；如何使用元数据字段和多值字段；如何使用 DISSECT 和 GROK、ENRICH 以及 LOOKUP join。
- **Using ES|QL** — 以下内容的概述：使用 ES|QL REST API；用 ES|QL 进行搜索；在 Kibana 中使用 ES|QL；在 Elastic Security 中使用 ES|QL；跨集群使用 ES|QL；任务管理。
- **Limitations** — ES|QL 的当前限制。
- **Examples** — 几个展示你可以用 ES|QL 做什么的示例。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql.html)
