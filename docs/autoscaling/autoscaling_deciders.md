# 自动扩缩容决策器（Autoscaling deciders）

- **Reactive storage decider（反应式存储决策器）**：估算当前数据集所需的存储容量。适用于治理数据节点的策略。
- [Proactive storage decider（主动式存储决策器）](./autoscaling_proactive_storage_decider)：根据当前向 hot 节点的摄取估算所需存储容量。适用于治理 hot 数据节点的策略。
- [Frozen shards decider（冻结分片决策器）](./autoscaling_frozen_shards_decider)：根据部分挂载分片的数量估算所需内存容量。适用于治理 frozen 数据节点的策略。
- [Frozen storage decider（冻结存储决策器）](./autoscaling_frozen_storage_decider)：按部分挂载索引总数据集的百分比估算所需存储容量。适用于治理 frozen 数据节点的策略。
- [Frozen existence decider（冻结存在决策器）](./autoscaling_frozen_existence_decider)：当任意索引进入 frozen ILM 阶段时，估算所需的最小冻结内存和存储容量。
- [Machine learning decider（机器学习决策器）](./autoscaling_machine_learning_decider)：根据机器学习任务估算所需内存容量。适用于治理机器学习节点的策略。
- [Fixed decider（固定决策器）](./autoscaling_fixed_decider)：返回固定的所需容量，仅用于测试。

反应式存储决策器没有单独的配置选项，见[反应式存储决策器](./autoscaling_reactive_storage_decider)。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/autoscaling-deciders.html)
