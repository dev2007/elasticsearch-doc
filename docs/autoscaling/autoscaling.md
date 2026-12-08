# 自动扩缩容（Autoscaling）

此功能专为 Elasticsearch Service、Elastic Cloud Enterprise 和 Elastic Cloud on Kubernetes 间接使用而设计，不支持直接使用。

自动扩缩容功能让运维人员可以配置若干节点层（tier），这些节点能根据运维人员定义的策略自我监控是否需要扩缩容。随后 Elasticsearch 集群可以通过自动扩缩容 API 报告是否需要额外资源来满足策略。例如，运维人员可以定义一个策略：warm tier 应根据可用磁盘空间扩缩容。Elasticsearch 会监控并预测 warm tier 的可用磁盘空间；如果预测表明集群很快会因磁盘空间不足而无法分配现有及未来的分片副本，自动扩缩容 API 就会报告集群因磁盘空间需要扩容。添加集群所请求的资源仍由运维人员负责。

策略由角色列表和决策器（decider）列表组成。匹配这些角色的节点受该策略治理。决策器各自独立估算所需容量。可用的决策器请参见自动扩缩容决策器。

自动扩缩容支持专用机器学习节点的扩容和缩容，也支持基于存储容量对数据节点进行扩容。

Debian 8 不支持自动扩缩容。

## 子页面

- [自动扩缩容决策器](./autoscaling_deciders)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/xpack-autoscaling.html)
