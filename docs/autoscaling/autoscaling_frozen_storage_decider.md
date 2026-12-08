# 冻结存储决策器（Frozen storage decider）

自动扩缩容的冻结存储决策器（`frozen_storage`）按部分挂载索引总数据集大小的百分比，计算搜索当前部分挂载索引所需的本地存储。当现有容量小于该百分比乘以数据集大小时，它会发出需要额外存储容量的信号。

冻结存储决策器对治理 frozen 数据节点的所有策略都启用。

## 配置设置

- `percentage`（可选，数值）：本地存储相对数据集大小的百分比，默认 `5`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-frozen-storage-decider.html)
