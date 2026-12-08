# 启用审计日志（Enable audit logging）

Elastic Stack 安全功能可以维护审计记录，显示谁在访问集群以及做了什么。可以配置审计级别，决定记录哪些事件类型，包括失败的认证尝试、用户访问被拒、节点连接被拒等。分析访问模式和失败尝试有助于洞察攻击企图和数据泄露；保留可审计日志也有助于诊断运维问题。

## 审计设置

审计日志通过 `xpack.security.audit.enabled` 启用。日志可以输出到文件（logfile）或集群索引（需在高级设置中配置）。常用审计设置包括：

- `xpack.security.audit.enabled`：是否启用审计；
- `xpack.security.audit.logfile.events.include`：要记录的事件类型；
- `xpack.security.audit.logfile.events.exclude`：要排除的事件类型；
- `xpack.security.audit.logfile.events.emit_request_body`：是否在审计事件中记录请求体；
- `xpack.security.audit.logfile.prefix.emit_node_name`、`prefix.emit_node_host_address`、`prefix.emit_node_id`：日志前缀中包含哪些节点信息。

配置示例：

```yaml
xpack.security.audit.enabled: true
xpack.security.audit.logfile.events.include: ["access_denied", "authentication_failed", "connection_denied"]
```

## 审计事件

常见审计事件包括：

- `access_allowed`、`access_denied`：访问被允许或拒绝；
- `authentication_success`、`authentication_failed`：认证成功或失败；
- `connection_granted`、`connection_denied`：节点连接被允许或拒绝；
- `runas_granted`、`runas_denied`：代表其他用户执行请求的授权结果；
- `tampered_request`：检测到请求被篡改。

## 日志文件输出

默认审计事件写入 Elasticsearch 日志目录中的日志文件。可以配置日志文件名、滚动策略和事件格式。

## 忽略策略

可以配置 logfile audit events ignore policies，按用户、realm、动作或索引忽略特定审计事件，减少噪音。例如忽略某个健康检查用户的高频访问事件。

## 审计搜索查询

可以记录搜索查询内容以便审计，但这可能产生大量日志并包含敏感信息。需谨慎启用 `emit_request_body` 或相关查询审计设置。

## 相关页面

- Elasticsearch 应用日志
- 使用 Filebeat 收集日志数据

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/auditing.html)
