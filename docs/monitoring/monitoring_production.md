# 生产环境中的监控（Monitoring in a production environment）

在生产环境中，应把监控数据发送到独立的监控集群，这样即使被监控的节点不可用，历史数据仍然可用。

Elastic Agent 和 Metricbeat 是收集和发送监控数据到监控集群的推荐方法。

如果之前配置了旧版收集方法，应迁移到 Elastic Agent 或 Metricbeat。不要将旧版收集方法与其他收集方法同时使用。

如果至少有 Gold 订阅，使用专用监控集群还能从一个中心位置监控多个集群。

要把监控数据存储在独立集群中：

1. 设置要用作监控集群的 Elasticsearch 集群，例如由 `es-mon-1` 和 `es-mon-2` 两个节点组成的集群。
   - 理想情况下，监控集群和生产集群运行相同的 Elastic Stack 版本。不过，运行 8.x 最新版本的监控集群也能与使用同一主要版本的生产集群配合；8.x 监控集群还能与使用 7.x 最新发行版的生产集群配合。
   - 监控集群中至少需要一个 ingest 节点，不必是专用 ingest 节点。

   1. （可选）确认监控集群上禁用了监控数据收集。默认情况下 `xpack.monitoring.collection.enabled` 为 `false`。

      ```http
      GET _cluster/settings

      PUT _cluster/settings
      {
        "persistent": {
          "xpack.monitoring.collection.enabled": false
        }
      }
      ```

   2. 如果监控集群启用了 Elasticsearch 安全功能，创建可发送和获取监控数据的用户。如果打算用 Kibana 查看监控数据，用户名和密码必须在 Kibana 服务器和监控集群上都有效。
      - 使用 Elastic Agent：创建具有 `remote_monitoring_collector` 内置角色的用户，并确保监控相关集成资产已安装在远程监控集群上。
      - 使用 Metricbeat：创建具有 `remote_monitoring_collector` 内置角色的用户和具有 `remote_monitoring_agent` 内置角色的用户，也可以使用内置用户 `remote_monitoring_user`。
      - 使用 HTTP exporter 通过生产集群路由数据：创建具有 `remote_monitoring_agent` 内置角色的用户。

      下例创建具有 `remote_monitoring_agent` 角色的 `remote_monitor` 用户：

      ```http
      POST /_security/user/remote_monitor
      {
        "password": "changeme",
        "roles": ["remote_monitoring_agent"],
        "full_name": "Internal Agent For Remote Monitoring"
      }
      ```

      也可以使用内置的 `remote_monitoring_user` 用户。

2. 配置生产集群收集数据并发送到监控集群：Elastic Agent 收集方法、Metricbeat 收集方法或旧版收集方法。

3. （可选）配置 Logstash 收集数据并发送到监控集群。

4. （可选）配置 Enterprise Search 监控。

5. （可选）配置 Beats 收集数据并发送到监控集群。由 Elastic Agent 管理的 Beats 跳过此步骤。可选的 Beats 包括 Auditbeat、Filebeat、Heartbeat、Metricbeat、Packetbeat、Winlogbeat。

6. （可选）配置 APM Server 监控。

7. （可选）配置 Kibana 收集数据并发送到监控集群：Elastic Agent、Metricbeat 或旧版收集方法。

8. （可选）创建专用 Kibana 实例查看监控数据，而不是用同一个 Kibana 实例同时访问生产集群和监控集群。

   如果使用 SAML、Kerberos、PKI、OpenID Connect 或 token 认证登录 Kibana，则**必须**使用专用 Kibana 实例。这些场景使用的安全令牌与集群相关，因此不能用一个 Kibana 实例同时连接生产和监控集群。

   1. （可选）在该 Kibana 实例中禁用监控数据收集：在 `kibana.yml` 中把 `xpack.monitoring.kibana.collection.enabled` 设为 `false`。

9. 配置 Kibana 获取并显示监控数据。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/monitoring-production.html)
