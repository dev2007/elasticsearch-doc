# 使用 Metricbeat 收集监控数据（Collecting monitoring data with Metricbeat）

从 6.5 起，可以用 Metricbeat 收集 Elasticsearch 数据并发送到监控集群，而不必像旧版收集方法那样通过 exporter 路由。

想改用 Elastic Agent？请参见使用 Elastic Agent 收集监控数据。

## 1. 安装 Metricbeat

理想情况下，安装单个 Metricbeat 实例，配置 `scope: cluster`，并把 hosts 指向一个端点（例如负载均衡代理），由该端点把请求导向集群中的非主节点候选节点。如果做不到，则为生产集群中每个 Elasticsearch 节点安装一个 Metricbeat 实例，并使用默认的 `scope: node`。

`scope: node` 时必须为每个 Elasticsearch 节点安装 Metricbeat，否则部分指标不会被收集。该模式下 Metricbeat 从集群选举出的主节点收集大部分指标，因此必须扩容所有主节点候选节点以承担额外负载；如果有专用主节点，不应使用该模式。

## 2. 在每个 Elasticsearch 节点上启用 Elasticsearch 模块

例如，在 `modules.d` 目录中启用 Elastic Stack 监控特性的默认配置：

```sh
metricbeat modules enable elasticsearch-xpack
```

## 3. 配置 Elasticsearch 模块

`modules.d/elasticsearch-xpack.yml` 包含以下设置：

```yaml
- module: elasticsearch
  xpack.enabled: true
  period: 10s
  hosts: ["http://localhost:9200"]
  #scope: node
  #username: "user"
  #password: "secret"
  #ssl.enabled: true
  #ssl.certificate_authorities: ["/etc/pki/root/ca.pem"]
  #ssl.certificate: "/etc/pki/client/cert.pem"
  #ssl.key: "/etc/pki/client/cert.key"
  #ssl.verification_mode: "full"
```

默认从 `http://localhost:9200` 收集指标；若主机和端口不正确，需更新 `hosts`。如果 Elasticsearch 使用加密通信，必须通过 HTTPS 访问，例如 `https://localhost:9200`。

默认 `scope` 为 `node`，`hosts` 列表中每项代表集群中的不同节点。若设为 `cluster`，每项代表一个不同 Elasticsearch 集群的单一端点（例如集群前的负载均衡代理）。如果集群有专用主节点，应使用 `scope: cluster`，并确保 hosts 中的端点不会把请求导向专用主节点。

如果启用了 Elastic 安全功能，还需提供用户名和密码：

1. 在生产集群上创建具有 `remote_monitoring_collector` 内置角色的用户，或使用内置用户 `remote_monitoring_user`。
2. 在模块配置文件中添加 `username` 和 `password`。
3. 如果 Elasticsearch HTTP 层启用了 TLS，必须在 hosts 中使用 `https` 或添加 `ssl.enabled: true`，并视 TLS 配置指定其他 `ssl.*` 设置。

## 4. 可选：禁用 system 模块

system 模块默认启用，但它收集的信息不会显示在 Kibana 的监控页面。除非另有用途，可运行：

```sh
metricbeat modules disable system
```

## 5. 确定监控数据发送目标

生产环境中强烈建议使用独立的监控集群。它可防止生产集群故障影响访问监控数据的能力，也防止监控活动影响生产集群性能。

在 `metricbeat.yml` 中指定 Elasticsearch 输出：

```yaml
output.elasticsearch:
  hosts: ["http://es-mon-1:9200", "http://es-mon-2:9200"]
  #protocol: "https"
  #username: "elastic"
  #password: "changeme"
```

示例中数据存储在由 `es-mon-1` 和 `es-mon-2` 组成的监控集群。如果监控集群使用加密通信，必须通过 HTTPS 访问，例如 `https://es-mon-1:9200`。

Elasticsearch 监控特性使用 ingest pipeline，因此存储监控数据的集群至少需要一个 ingest 节点。

如果监控集群启用了安全功能，需提供有效用户名和密码：创建具有 `remote_monitoring_agent` 内置角色的用户（或使用 `remote_monitoring_user`），并在配置文件中添加这些设置。

## 6. 在每个节点上启动 Metricbeat

## 7. 在 Kibana 中查看监控数据

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/configuring-metricbeat.html)
