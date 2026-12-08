# 配置用于监控的数据流/索引（Configuring data streams/indices for monitoring）

监控数据存储在 Elasticsearch 的数据流或索引中。默认的数据流或索引设置可能不适合你的场景。例如，可能希望：

- 更改索引生命周期管理（ILM）设置；
- 添加自定义映射；
- 更改分片和副本数量。

更改这些设置的步骤取决于监控方法：

- 配置由 Elastic Agent 创建的 Stack 监控数据流；
- 配置由 Metricbeat 创建的 Stack 监控数据流；
- 配置由旧版收集方法创建的 Stack 监控索引。

重要提示：更改映射或设置可能导致监控仪表板无法正常工作。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/config-monitoring-indices.html)
