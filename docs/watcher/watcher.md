# Watcher（监控集群与索引事件）

Watcher 可以监视数据中的变化或异常，并采取相应行动。例如：

- 监控社交媒体，当某区域帖子数超过阈值时通知服务技术人员；
- 监控基础设施磁盘使用量，几天内可能耗尽空间时开帮助台工单；
- 跟踪网络活动以检测恶意行为，并主动修改防火墙配置；
- 监控 Elasticsearch，节点离开集群或查询吞吐超范围时立即通知管理员；
- 跟踪应用响应时间，页面加载超过 SLA 五分钟时开工单，超过一小时时呼叫值班管理员。

这些用例有几个共同特征：相关数据或变化可通过定期 Elasticsearch 查询识别；查询结果可对照条件检查；条件为真时执行一个或多个动作——发邮件、通知第三方系统或保存查询结果。

Kibana Alerting 提供与 APM、Metrics、Security、Uptime 等应用集成的内置动作和告警，可检测复杂条件并触发动作。

## 监控如何工作

告警功能提供创建、管理和测试监控（watch）的 API。一个 watch 描述单个告警，可包含多个通知动作，由四个简单组件构成：

- **调度（Schedule）**：运行查询并检查条件的时间表；
- **查询（Query）**：作为条件输入的查询，支持完整 Elasticsearch 查询语言，包括聚合；
- **条件（Condition）**：决定是否执行动作的条件，可以是始终为真，也可以用脚本实现复杂场景；
- **动作（Actions）**：一个或多个动作，如发邮件、通过 webhook 推送到第三方系统，或索引查询结果。

所有监控的完整历史保存在 Elasticsearch 索引中，记录每次触发、查询结果、条件是否满足以及执行了哪些动作。

## 备份与恢复

可以用快照与恢复功能备份和恢复 watch。确保快照包含 `watcher` 特性状态；默认包含所有特性状态。恢复时恢复 `watcher` 特性状态即可恢复已定义的监控。

也可以用 `/_watcher/_query/watches` API 导出监控定义（JSON），便于检查、集群间迁移或纳入版本控制，并可只导出特定监控。

## 子页面

- [Watcher 入门](./watcher_getting_started)
- [Watcher 工作原理](./watcher_how_works)
- [加密敏感数据](./watcher_encrypting_data)
- [输入](./watcher_inputs)
- [触发器](./watcher_triggers)
- [条件](./watcher_conditions)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/xpack-alerting.html)
