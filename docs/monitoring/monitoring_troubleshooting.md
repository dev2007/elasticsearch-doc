# 监控故障排查（Troubleshooting monitoring）

使用本节信息排查常见问题并回答常见问题。另请参见 Logstash 中的监控故障排查。

如果问题无法自行解决：现有 Elastic 客户如有支持合同，请在 Elastic Support 门户创建工单；也可以在 Elastic 论坛发帖。

## Kibana 中看不到监控数据

**症状**：Kibana 的「Stack Monitoring」页面上没有集群信息。

**解决方案**：检查监控集群上是否存在相应索引。例如用 `cat indices` 命令确认是否有用于 Kibana 监控数据的 `.monitoring-kibana*` 索引，以及用于 Elasticsearch 监控数据的 `.monitoring-es*` 索引。如果使用 Metricbeat 收集监控数据，索引名中带有 `-mb`。如果索引不存在，请检查配置，例如参见[生产环境中的监控](./monitoring_production)。

## Kibana 中缺少部分 Elastic Stack 节点或实例的监控数据

**症状**：Kibana 的「Stack Monitoring」页面没有显示集群中某些节点或实例的信息。

**解决方案**：确认缺失项具有唯一 UUID。每个 Elasticsearch 节点、Logstash 节点、Kibana 实例、Beat 实例和 APM Server 都根据其位于 `path.data` 目录中的持久化 UUID 被视为唯一实例；也可以在启动时的产品日志中找到 UUID。

某些情况下也可以通过 API 获取这些信息：

- Beat 实例：用 HTTP 端点获取 `uuid` 属性，例如为 Filebeat 指标配置 HTTP 端点。
- Kibana 实例：用 status 端点获取 `uuid` 属性。
- Logstash 节点：用监控 API 的根资源获取 `id` 属性。

安装 Elasticsearch、Logstash、Kibana、APM Server 或 Beats 时，其 `path.data` 目录应不存在或为空，不要从其他安装中复制该目录。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/monitoring-troubleshooting.html)
