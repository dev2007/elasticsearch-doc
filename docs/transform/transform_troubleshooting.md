# Transform 故障排查（Troubleshooting transforms）

使用本节信息排查常见问题。如果问题无法自行解决，现有 Elastic 客户如有支持合同，可在 Elastic Support 门户创建工单；也可以在 Elastic 论坛发帖。

遇到 transform 问题时，可以从以下文件和 API 收集更多信息：

- 轻量审计消息存储在 `.transform-notifications-read` 索引中，可按 `transform_id` 搜索。
- get transform statistics API 提供 transform 状态和失败信息。
- 如果 transform 仍以任务形式存在，可以用任务管理 API 收集任务信息，例如：

```http
GET _tasks?actions=data_frame/transforms*&detailed
```

通常 transform 处于已启动或失败状态时会存在任务。

- 运行 transform 的节点上的 Elasticsearch 日志也可能包含有用信息。可以从通知消息中识别节点；如果任务仍存在，也可以从 get transform statistics API 获取该信息。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-troubleshooting.html)
