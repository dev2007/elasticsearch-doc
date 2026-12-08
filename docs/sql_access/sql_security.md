# 安全（Security）

如果集群启用了安全功能，Elasticsearch SQL 会与之集成。此时，Elasticsearch SQL 既支持传输层安全（加密消费者与服务器之间的通信），也支持访问层身份验证。

## SSL/TLS 配置

在加密传输的情况下，需要在 Elasticsearch SQL 中启用 SSL/TLS 支持，才能与 Elasticsearch 正常通信。做法是将 `ssl` 属性设为 `true`，或在 URL 中使用 `https` 前缀。

根据 SSL 配置情况（证书是否由 CA 签名、证书是 JVM 全局的还是仅某个应用本地的），可能需要设置 keystore 和/或 truststore：keystore 存放凭据（通常是私钥和证书），truststore 用于验证凭据（通常存放第三方证书，即 CA 证书颁发机构的证书）。通常（请再次注意，你的环境可能差异很大），如果未在 JVM 层面为 Elasticsearch SQL 配置 SSL，那么当 Elasticsearch SQL 的安全配置要求客户端认证（PKI，公钥基础设施）时需要设置 keystore，启用 SSL 时需要设置 truststore。

## 身份验证

Elasticsearch SQL 支持两种身份验证方式：

- **用户名/密码**：通过 `user` 和 `password` 属性设置。
- **PKI/X.509**：使用 X.509 证书向 Elasticsearch 验证 Elasticsearch SQL 的身份。为此，需要设置包含对应用户私钥和证书的 keystore（用户需已在 Elasticsearch 中配置），以及包含用于对 Elasticsearch 集群 SSL/TLS 证书签名的 CA 证书的 truststore。也就是说，既要设置用于验证 Elasticsearch SQL 身份的密钥，也要设置用于确认其正确性的证书。为此，应设置 `ssl.keystore.location` 和 `ssl.truststore.location` 属性来指定要使用的 keystore 和 truststore。建议用密码保护这些文件，此时需要提供 `ssl.keystore.pass` 和 `ssl.truststore.pass` 属性。

## 权限（服务端）

在服务端，需要为用户添加一些权限才能运行 SQL。运行 SQL 至少需要 `read` 和 `indices:admin/get` 权限，API 的某些部分还需要 `cluster:monitor/main`。

可以通过创建角色并将角色分配给用户来添加权限。角色可以通过 Kibana、API 调用或 `roles.yml` 配置文件创建。推荐使用 Kibana 或角色管理 API 来定义角色；基于文件的角色管理适用于定义不需要变更的角色。不能使用角色管理 API 查看或编辑 `roles.yml` 中定义的角色。

### 使用角色管理 API 添加权限

以下示例配置一个角色，可通过 JDBC 在 `test` 索引上运行 SQL：

```http
POST /_security/role/cli_or_drivers_minimal
{
  "cluster": ["cluster:monitor/main"],
  "indices": [
    {
      "names": ["test"],
      "privileges": ["read", "indices:admin/get"]
    }
  ]
}
```

### 向 roles.yml 添加权限

以下示例配置一个角色，可通过 JDBC 在 `test` 和 `bort` 索引上运行 SQL。将以下内容添加到 `roles.yml`：

```yaml
cli_or_drivers_minimal:
  cluster:
    - "cluster:monitor/main"
  indices:
    - names: test
      privileges: [read, "indices:admin/get"]
    - names: bort
      privileges: [read, "indices:admin/get"]
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-security.html)
