# 使用 Filebeat 收集日志数据（Collecting log data with Filebeat）

可以用 Filebeat 监控 Elasticsearch 日志文件、收集日志事件并发送到监控集群。最近的日志可在 Kibana 的「监控」页面查看。

如果使用 Elastic Agent，不要部署 Filebeat 收集日志，而应配置 Elasticsearch 集成来收集日志。

## 1. 确认 Elasticsearch 正在运行且监控集群已就绪

生产环境中强烈建议使用独立的监控集群，防止生产集群故障影响访问监控数据的能力，同时避免监控活动影响生产集群性能。

## 2. 确定要监控的日志

Filebeat 的 Elasticsearch 模块可处理：

- 审计日志
- 弃用日志
- GC 日志
- 服务器日志
- 慢日志

有关 Elasticsearch 日志位置，请参见 `path.logs` 设置。如果同一日志既有结构化（`.json`）版本又有非结构化纯文本版本，必须使用结构化版本，否则日志可能不会在 Kibana 的相应上下文中显示。

## 3. 安装 Filebeat

在包含要监控日志的 Elasticsearch 节点上安装 Filebeat。

## 4. 确定日志数据发送目标

在 `filebeat.yml` 中指定监控集群的 Elasticsearch 输出：

```yaml
output.elasticsearch:
  hosts: ["http://es-mon-1:9200", "http://es-mon-2:9200"]
  # protocol: "https"
  # username: "elastic"
  # password: "changeme"
```

示例中数据存储在由 `es-mon-1` 和 `es-mon-2` 组成的监控集群。如果监控集群使用加密通信，必须通过 HTTPS 访问，例如 `hosts: ["https://es-mon-1:9200"]`。

Elasticsearch 监控特性使用 ingest pipeline，因此存储监控数据的集群至少需要一个 ingest 节点。

如果监控集群启用了安全功能，需提供有效用户名和密码；敏感值应存放在 Filebeat secrets keystore 中。

## 5. 可选：确定数据可视化位置

Filebeat 提供示例 Kibana 仪表板、可视化和搜索。要把仪表板加载到相应 Kibana 实例，在每个节点的 `filebeat.yml` 中指定：

```yaml
setup.kibana:
  host: "localhost:5601"
  # username: "my_kibana_user"
  # password: "YOUR_PASSWORD"
```

生产环境中强烈建议为监控集群使用专用 Kibana 实例。如果启用了安全功能：

1. 在监控集群上创建具有 `kibana_admin` 内置角色或同等权限的用户。
2. 在 Filebeat 配置中添加 `username` 和 `password`。
3. 把敏感值存放在 Filebeat secrets keystore 中。

## 6. 启用 Elasticsearch 模块并初始化 Filebeat 环境

在每个节点上：

```sh
filebeat modules enable elasticsearch
filebeat setup -e
```

## 7. 配置 Filebeat 中的 Elasticsearch 模块

如果日志不在默认位置，在每个节点的 `modules.d/elasticsearch.yml` 中设置相应路径变量。如果存在 JSON 日志，应把 `var.paths` 指向 JSON 日志而不是纯文本日志。

## 8. 启动 Filebeat

在每个节点上启动 Filebeat。根据安装方式，运行 Filebeat 模块时可能遇到文件所有权或权限错误。

## 9. 检查相应索引是否存在

用 `cat indices` 命令确认有新的 `filebeat-*` 索引。如果要使用 Kibana 的监控 UI，还必须有 `.monitoring-*` 索引；这些索引在收集 Elastic Stack 产品指标时生成，例如使用 Metricbeat。

## 10. 在 Kibana 中查看监控数据

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/configuring-filebeat.html)
