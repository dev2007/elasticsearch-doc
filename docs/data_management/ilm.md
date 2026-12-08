# ILM：管理索引生命周期（ILM: Manage the index lifecycle）

可以配置索引生命周期管理（ILM）策略，根据性能、弹性和保留要求自动管理索引。例如，可以用 ILM：

- 当索引达到一定大小或文档数量时创建新索引；
- 每天、每周或每月创建新索引并归档旧索引；
- 删除过时索引以执行数据保留标准。

可以通过 Kibana Management 或 ILM API 创建和管理索引生命周期策略。使用 Elastic Agent、Beats 或 Logstash Elasticsearch 输出插件向 Elastic Stack 发送数据时，会自动创建默认的索引生命周期管理策略。

要自动备份索引并管理快照，可使用快照生命周期策略。

## 子页面

- [教程：自定义内置策略](./ilm_customize_builtin)
- [教程：自动滚动](./ilm_automate_rollover)
- [概览](./ilm_overview)
- [概念](./ilm_concepts)
- [配置生命周期策略](./ilm_configure_policy)
- [排查索引生命周期管理错误](./ilm_troubleshooting)
- [启动和停止索引生命周期管理](./ilm_start_stop)
- [管理现有索引](./ilm_manage_existing)
- [跳过滚动](./ilm_skip_rollover)
- [恢复受管数据流或索引](./ilm_restore)
- [索引生命周期动作](./ilm_actions)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/index-lifecycle-management.html)
