# 旧版收集方法（Legacy collection methods）

此功能在 7.16 中已弃用。

使用 Elasticsearch Monitoring 插件收集和发送监控数据已被弃用。Elastic Agent 和 Metricbeat 是向监控集群收集和发送监控数据的推荐方法。如果之前配置了旧版收集方法，应迁移到 Elastic Agent 或 Metricbeat。

这种收集 Elasticsearch 指标的方法通过 exporter 把指标发送到监控集群。高级监控设置可以控制数据收集频率、配置超时时间，并设置本地存储监控索引的保留期，还可以调整监控数据的显示方式。

## 1. 配置集群以收集监控数据

1. 确认集群中每个节点上的 `xpack.monitoring.elasticsearch.collection.enabled` 设置为 `true`（默认值）。可以在每个节点的 `elasticsearch.yml` 中指定，也可以作为动态集群设置全局指定。如果启用了安全功能，需要 `monitor` 集群权限查看设置、`manage` 集群权限修改设置。

2. 把集群中每个节点上的 `xpack.monitoring.collection.enabled` 设为 `true`，默认禁用（`false`）。同样可在 `elasticsearch.yml` 或动态集群设置中配置。例如：

   ```http
   GET _cluster/settings

   PUT _cluster/settings
   {
     "persistent": {
       "xpack.monitoring.collection.enabled": true
     }
   }
   ```

   也可以在 Kibana 中启用：在侧边导航点击「监控」，如果数据收集被禁用，会提示打开。

3. 可选：指定要监控的索引。默认监控 agent 从所有 Elasticsearch 索引收集数据。要只收集特定索引，配置 `xpack.monitoring.collection.indices`，可用逗号分隔列表或索引模式，例如：

   ```yaml
   xpack.monitoring.collection.indices: logstash-*, index1, test2
   ```

   可在索引名或模式前加 `-` 显式排除，例如 `test*,-test3` 包含所有以 test 开头但不含 test3 的索引。要包含 `.security`、`.kibana` 等系统索引，把 `.*` 加入列表，例如 `.*,test*,-test3`。

4. 可选：指定收集监控数据的频率。`xpack.monitoring.collection.interval` 默认 10 秒。

## 2. 确定监控数据存储位置

默认通过 `local` exporter 把数据存储在同一集群。也可以使用 `http` exporter 把数据发送到独立的监控集群。

Elasticsearch 监控特性使用 ingest pipeline，因此存储监控数据的集群至少需要一个 ingest 节点。

## 3. 使用 http exporter

1. 在要监控的集群（通常称生产集群）上，配置每个节点把指标发送到监控集群。在 `elasticsearch.yml` 的 `xpack.monitoring.exporters` 中配置 HTTP exporter，例如：

   ```yaml
   xpack.monitoring.exporters:
     id1:
       type: http
       host: ["http://es-mon-1:9200", "http://es-mon-2:9200"]
   ```

2. 如果监控集群启用了安全功能，必须提供相应凭据：
   1. 在监控集群上创建具有 `remote_monitoring_agent` 内置角色的用户，或使用内置用户 `remote_monitoring_user`。
   2. 把用户名和密码添加到每个节点 `elasticsearch.yml` 中的 exporter 设置，密码须放在 keystore 中：

      ```yaml
      xpack.monitoring.exporters:
        id1:
          type: http
          host: ["http://es-mon-1:9200", "http://es-mon-2:9200"]
          auth.username: remote_monitoring_user
          # "xpack.monitoring.exporters.id1.auth.secure_password" 必须在 keystore 中设置
      ```

3. 如果监控集群配置了加密通信，hosts 必须使用 HTTPS 协议，并指定用于验证监控集群节点身份的可信 CA 证书。可以用 `certificate_authorities` 指定 PEM 证书路径：

   ```yaml
   xpack.monitoring.exporters:
     id1:
       type: http
       host: ["https://es-mon1:9200", "https://es-mon-2:9200"]
       auth:
         username: remote_monitoring_user
         # "xpack.monitoring.exporters.id1.auth.secure_password" 必须在 keystore 中设置
       ssl:
         certificate_authorities: ["/path/to/ca.crt"]
   ```

   也可以用 truststore（包含证书的 Java Keystore）配置可信证书：

   ```yaml
   xpack.monitoring.exporters:
     id1:
       type: http
       host: ["https://es-mon1:9200", "https://es-mon-2:9200"]
       auth:
         username: remote_monitoring_user
         # "xpack.monitoring.exporters.id1.auth.secure_password" 必须在 keystore 中设置
       ssl:
         truststore.path: /path/to/file
         truststore.password: password
   ```

## 4. 配置路由

配置集群，把 Kibana、Beats、Logstash 等来源的监控数据路由到监控集群。

## 5. 重启 Elasticsearch

如果修改了生产集群的 `elasticsearch.yml`，重启 Elasticsearch。重启前可临时禁用分片分配，避免安装过程中不必要的分片重分配。

## 6. 可选：配置存储监控数据的索引

## 7. 在 Kibana 中查看监控数据

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/collecting-monitoring-data.html)
