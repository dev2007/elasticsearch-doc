# 冻结分片决策器（Frozen shards decider）

自动扩缩容的冻结分片决策器（`frozen_shards`）计算搜索 frozen tier 中当前部分挂载索引所需的内存。它基于每个分片所需的内存量，计算 frozen tier 所需的内存容量。

## 配置设置

- `memory_per_shard`（可选，字节值）：每个分片所需的内存（字节）。默认按每 64GB 节点 2000 个分片计算，约为每分片 32MB。注意这是总内存而非堆内存，假设使用 Elasticsearch 默认的堆大小机制且节点不超过 64GB。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-frozen-shards-decider.html)
