# 监控工作原理（How monitoring works）

每个被监控的 Elastic Stack 组件都根据持久化 UUID 在集群中被视为唯一实例，该 UUID 在节点或实例启动时写入 `path.data` 目录。

监控文档就是普通的 JSON 文档，由按指定收集间隔对各个 Elastic Stack 组件进行监控而生成。如果要改变这些文档的结构或存储方式，请参见[配置用于监控的数据流/索引](./monitoring_config_indices)。

可以使用 Elastic Agent 或 Metricbeat 收集监控数据，并直接发送到监控集群。

要了解如何收集监控数据，请参考以下主题（取决于希望如何从 Elasticsearch 收集监控数据）：

- [使用 Elastic Agent 收集监控数据](./monitoring_elastic_agent)：用单一 agent 收集日志和指标，可在 Fleet 中集中管理。
- [使用 Metricbeat 收集监控数据](./monitoring_metricbeat)：用轻量级 Beats shipper 收集指标。如果已在使用 Beats 或尚未准备好使用 Elastic Agent，可能更适合这种方式。
- [旧版收集方法](./monitoring_legacy)：使用内部 exporter 收集指标，不推荐。如果之前配置了旧版收集方法，应迁移到 Elastic Agent 或 Metricbeat。

此外还可以监控 Kibana、Logstash、Enterprise Search、Beats（Auditbeat、Filebeat、Heartbeat、Metricbeat、Packetbeat、Winlogbeat）、APM Server，以及 Elastic Agent（Fleet 管理的 agent 或独立 agent）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/how-monitoring-works.html)
