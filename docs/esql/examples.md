# ES|QL 示例（ES|QL examples）

## 聚合并充实 Windows 事件日志

```esql
FROM logs-*
| WHERE event.code IS NOT NULL
| STATS event_code_count = COUNT(event.code) BY event.code, host.name
| ENRICH win_events ON event.code WITH event_description
| WHERE event_description IS NOT NULL AND host.name IS NOT NULL
| RENAME event_description AS event.description
| SORT event_code_count DESC
| KEEP event_code_count, event.code, host.name, event.description
```

- 首先从匹配 `logs-*` 模式的索引中查询日志。
- 过滤 `event.code` 字段不为 null 的事件。
- 按 `event.code` 和 `host.name` 聚合事件计数。
- 使用 `EVENT_DESCRIPTION` 字段为事件充实额外信息。
- 过滤掉 `EVENT_DESCRIPTION` 或 `host.name` 为 null 的事件。
- 将 `EVENT_DESCRIPTION` 重命名为 `event.description`。
- 按 `event_code_count` 降序对结果排序。
- 只保留选定字段：`event_code_count`、`event.code`、`host.name` 和 `event.description`。

## 汇总进程 `curl.exe` 的出站流量

```esql
FROM logs-endpoint
| WHERE process.name == "curl.exe"
| STATS bytes = SUM(destination.bytes) BY destination.address
| EVAL kb = bytes/1024
| SORT kb DESC
| LIMIT 10
| KEEP kb, destination.address
```

- 从 `logs-endpoint` 源查询日志。
- 过滤 `process.name` 字段为 `curl.exe` 的事件。
- 计算发送到目标地址的字节总数并转换为千字节（KB）。
- 按 `kb`（千字节）降序对结果排序。
- 将输出限制为前 10 条结果。
- 只保留 `kb` 和 `destination.address` 字段。

## 处理 DNS 日志以找出每个注册域名下大量唯一 DNS 查询

```esql
FROM logs-*
| GROK dns.question.name "%{DATA}\\.%{GREEDYDATA:dns.question.registered_domain:string}"
| STATS unique_queries = COUNT_DISTINCT(dns.question.name) BY dns.question.registered_domain, process.name
| WHERE unique_queries > 10
| SORT unique_queries DESC
| RENAME unique_queries AS `Unique Queries`, dns.question.registered_domain AS `Registered Domain`, process.name AS `Process`
```

- 从匹配 `logs-*` 模式的索引中查询日志。
- 使用 grok 模式从 `dns.question.name` 字段提取注册域名。
- 按注册域名和进程名称计算唯一 DNS 查询的数量。
- 过滤 `unique_queries` 大于 10 的结果。
- 按 `unique_queries` 降序对结果排序。
- 为清晰起见重命名字段：`unique_queries` 重命名为 `Unique Queries`，`dns.question.registered_domain` 重命名为 `Registered Domain`，`process.name` 重命名为 `Process`。

## 识别大量出站用户连接

```esql
FROM logs-*
| WHERE NOT CIDR_MATCH(destination.ip, "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16")
| STATS destcount = COUNT(destination.ip) BY user.name, host.name
| ENRICH ldap_lookup_new ON user.name
| WHERE group.name IS NOT NULL
| EVAL follow_up = CASE(destcount >= 100, "true", "false")
| SORT destcount DESC
| KEEP destcount, host.name, user.name, group.name, follow_up
```

- 从匹配 `logs-*` 模式的索引中查询日志。
- 过滤掉目标 IP 地址位于私有 IP 地址范围内（例如 10.0.0.0/8、172.16.0.0/12、192.168.0.0/16）的事件。
- 按 `user.name` 和 `host.name` 计算唯一目标 IP 的数量。
- 使用 LDAP 组信息充实 `user.name` 字段。
- 过滤掉 `group.name` 为 null 的结果。
- 使用 `CASE` 语句创建 `follow_up` 字段：当 `destcount` 大于等于 100 时设为 `true`，否则设为 `false`。
- 按 `destcount` 降序对结果排序。
- 保留选定字段：`destcount`、`host.name`、`user.name`、`group.name` 和 `follow_up`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-examples.html)
