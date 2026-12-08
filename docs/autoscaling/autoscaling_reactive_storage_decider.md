# 反应式存储决策器（Reactive storage decider）

自动扩缩容的反应式存储决策器（`reactive_storage`）计算容纳当前数据集所需的存储容量。当已有容量被超出时，它会（反应式地）发出需要额外存储容量的信号。

反应式存储决策器对治理数据节点的所有策略都启用，没有配置选项。

该决策器部分依赖基于[数据层首选项](/data_management/data_tiers)的分配，而非节点属性。特别是，如果使用基于数据层首选项的分配，把某个数据层从零扩容（启动该层的第一个节点）会启动任意空数据层中的节点。使用 ILM 的 migrate 动作在各层之间迁移是分配分片的推荐方式，并完全支持把某个层从零扩容。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-reactive-storage-decider.html)
