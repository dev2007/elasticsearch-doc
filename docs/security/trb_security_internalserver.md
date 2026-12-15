# Kibana 内部服务器错误（Internal Server Error in Kibana）

## 症状

- Kibana 中出现 `UnhandledPromiseRejectionWarning` 并显示 **Internal Server Error**。

## 解决方法

如果 **Elasticsearch 中启用了安全功能而 Kibana 中禁用了**，仍然必须在 `kibana.yml` 中设置 `elasticsearch.username` 和 `elasticsearch.password`。否则 Kibana 无法连接到 Elasticsearch。

```yaml
# kibana.yml
elasticsearch.username: "kibana_system"
elasticsearch.password: "your_password_here"
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-internalserver.html)
