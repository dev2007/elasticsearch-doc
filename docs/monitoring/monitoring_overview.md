# 监控概览（Monitoring overview）

监控集群时，可以从集群中的 Elasticsearch 节点、Logstash 节点、Kibana 实例、Enterprise Search、APM Server 和 Beats 收集数据，也可以收集日志。

所有监控指标都存储在 Elasticsearch 中，因此可以轻松在 Kibana 中可视化这些数据。默认情况下，监控指标存储在本地索引中。

如果使用 Elastic Cloud Hosted，可以用 AutoOps 监控集群。AutoOps 通过性能建议、资源利用率可见性、实时问题检测和解决路径，显著简化集群管理。

在生产环境中，强烈建议使用独立的监控集群。使用独立监控集群可防止生产集群故障影响你访问监控数据的能力，也能防止监控活动影响生产集群性能。出于同样原因，也建议使用独立的 Kibana 实例查看监控数据。

可以使用 Elastic Agent 或 Metricbeat 收集数据并直接发送到监控集群，而不是通过生产集群路由。

一个有独立生产集群和监控集群的典型监控架构如下图所示（示例使用 Metricbeat，也可以改用 Elastic Agent）。

如果有相应许可证，可以把多个生产集群的数据路由到同一个监控集群。不同订阅级别的差异参见 https://www.elastic.co/subscriptions。

一般来说，监控集群和被监控集群应运行相同版本的 Elastic Stack。监控集群无法监控运行更新版本 Stack 的生产集群；必要时，监控集群可以监控运行上一个主要版本最新发行版的生产集群。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/monitoring-overview.html)
