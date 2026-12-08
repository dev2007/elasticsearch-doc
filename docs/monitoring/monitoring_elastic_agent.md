# 使用 Elastic Agent 收集监控数据（Collecting monitoring data with Elastic Agent）

可以使用 Elastic Agent 收集关于 Elasticsearch 的数据并发送到监控集群。

## 前置条件

- （可选）按自管集群启用 Stack 监控的说明创建监控集群。
- 在生产集群上创建一个具有 `remote_monitoring_collector` 内置角色的用户。

## 添加 Elasticsearch 监控数据

要收集 Elasticsearch 监控数据，需向 Elastic Agent 添加 Elasticsearch 集成，并把它部署到运行 Elasticsearch 的主机上。

1. 在导航菜单中找到「集成」，或使用全局搜索字段。
2. 搜索并选择「Elasticsearch」。
3. 如果打开集成的「概览」页面，点击「添加 Elasticsearch」。
4. 如果打开「准备添加第一个集成？」页面，点击「仅添加集成（跳过 agent 安装）」。
5. 配置集成名称，可选添加描述，然后更新以下设置：
   1. 在「日志」下，修改日志路径以匹配 Elasticsearch 环境。
   2. 在「指标（Stack Monitoring）」下，确认 hosts 设置指向 Elasticsearch 主机 URL。默认从 `localhost:9200` 收集监控指标；如果主机和端口不正确，需更新 hosts。如果配置了加密通信，必须通过 HTTPS 访问，例如 `https://localhost:9200`。
   3. 展开「高级选项」。如果启用了 Elastic 安全功能，输入具有 `remote_monitoring_collector` 角色的用户的用户名和密码。
   4. 指定 scope：
      - 如果 hosts 列表中的每一项代表一个不同 Elasticsearch 集群的单一端点（例如前面有负载均衡代理，把请求导向非主节点候选节点），指定 `cluster`。
      - 否则接受默认值 `node`。该 scope 下需要在每个 Elasticsearch 节点上安装 Elastic Agent 才能收集所有指标。Elastic Agent 会从选举出的主节点收集大部分指标，因此必须扩容所有主节点候选节点以承担额外负载；如果有专用主节点，不要使用 `node`。
6. 选择添加集成策略的位置。点击「新建主机」添加到新的 agent 策略，或点击「现有主机」添加到已有策略。
7. 点击「保存并继续」。这一步需要一两分钟。完成后，会得到一个包含 Elasticsearch 监控数据收集集成的 agent 策略。
8. 如果已有 Elastic Agent 分配给该策略并部署到运行 Elasticsearch 的主机，就完成了；否则需要部署 Elastic Agent：进入「Fleet → Agents」，点击「添加 agent」，按弹出面板中的步骤下载、安装并注册 Elastic Agent，务必选择前面创建的 agent 策略。
9. 等待一两分钟，确认数据已进入。
10. 在 Kibana 中查看监控数据。

## 后续步骤

监控数据开始流动后，可以：

- 可视化监控数据：在 Kibana 的 Stack Monitoring 应用中查看 Elasticsearch、Logstash、Kibana 和 Beats 的健康与性能指标，并在 Discover 中结合指标查看日志。
- 配置 Stack 监控告警：通过 Slack、电子邮件或 PagerD 等连接器，为集群健康、资源利用率和错误情况设置通知。

> [原文链接](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/collecting-monitoring-data-with-elastic-agent)
