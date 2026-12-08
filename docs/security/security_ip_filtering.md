# 使用 IP 过滤限制连接（Restricting connections with IP filtering）

可以对应用客户端、节点客户端、transport 客户端、远程集群客户端，以及尝试加入集群的其他节点应用 IP 过滤。如果某节点的 IP 在拒绝列表中，Elasticsearch 安全功能允许连接但会立即丢弃，不处理任何请求。

## 过滤范围

IP 过滤可应用于：

- HTTP 层：限制客户端通过 HTTP 访问 Elasticsearch；
- Transport 层：限制节点间通信以及远程集群连接。

## 配置示例

在 `elasticsearch.yml` 中配置允许和拒绝列表：

```yaml
xpack.security.http.filter.allow: ["192.168.1.0/24"]
xpack.security.http.filter.deny: "_all"
```

Transport 层示例：

```yaml
xpack.security.transport.filter.allow: ["192.168.1.1", "192.168.1.2"]
xpack.security.transport.filter.deny: "_all"
```

`_all` 可用于拒绝所有未显式允许的连接。IP 过滤也支持 IPv6 地址和 CIDR 表示法。

## 远程集群与 transport 过滤

远程集群连接使用 transport 接口，因此远程集群过滤与 transport 过滤必须同时启用或禁用，但两者可以使用不同的允许和拒绝列表。

## 动态更新 IP 过滤设置

在 IP 地址高度动态的环境中（如云托管），预先知道地址很困难。可以不用修改配置文件，而通过集群设置 API 动态更新过滤规则。

## 注意事项

- 过滤规则应同时考虑应用客户端和节点间通信，避免误拒绝必要连接。
- 配置拒绝所有后，确保允许列表包含所有必要的节点和客户端地址，以免集群不可用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ip-filtering.html)
