# 管理监控（Managing watches）

Watcher 提供一组 API 用于管理监控：

- 创建或更新监控：create or update watch API
- 获取监控：get watch API
- 删除监控：delete watch API
- 激活监控：activate watch API
- 停用监控：deactivate watch API
- 确认监控：ack watch API

## 列出监控

目前没有专门的列出监控 API。但 Watcher 把监控存储在 `.watches` 索引中，可以通过搜索该索引来列出监控。

**重要**：只能对 `.watches` 索引执行读操作；创建、更新和删除监控必须使用 Watcher API。如果启用了 Elasticsearch 安全功能，建议只授予用户对 `.watches` 索引的 `read` 权限。

例如返回前 100 个监控：

```http
GET /_watcher/_query/watches
{
  "size": 100
}
```

也可以用这个 API 导出监控定义（JSON 格式），便于检查、在集群间迁移或把监控定义纳入版本控制，并可以只导出特定监控。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/managing-watches.html)
