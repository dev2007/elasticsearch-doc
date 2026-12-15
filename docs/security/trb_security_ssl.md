# 常见 SSL/TLS 异常（Common SSL/TLS exceptions）

## 症状

日志中可能出现与 SSL/TLS 相关的异常。下面列出了一些常见异常及解决提示。

## 解决方法

### 1. `WARN: received plaintext http traffic on a https channel, closing connection`

表示收到了明文 HTTP 请求。通常是外部应用尝试对 REST 接口发起未加密调用。请确保在启用了 SSL 的 REST 接口上所有应用都使用 https。

### 2. `org.elasticsearch.common.netty.handler.ssl.NotSslRecordException: not an SSL/TLS record:`

表示 SSL 连接上收到了明文流量。通常发生在未配置加密通信的节点尝试连接使用加密通信的节点时。请验证所有节点对 `xpack.security.transport.ssl.enabled` 使用相同设置。

修复示例——确保所有节点在 `elasticsearch.yml` 中使用相同的传输层 SSL 设置：

```yaml
xpack.security.transport.ssl.enabled: true
```

### 3. `java.io.StreamCorruptedException: invalid internal transport message format, got`

表示传输接口上收到未知格式的数据。可能发生在启用了加密通信的节点连接到禁用加密通信的节点时。请验证所有节点对 `xpack.security.transport.ssl.enabled` 使用相同设置。

### 4. `java.lang.IllegalArgumentException: empty text`

此异常通常出现在向未使用 https 的节点发起 https 请求时。如果需要 https，请确保 `elasticsearch.yml` 中有如下设置：

```yaml
xpack.security.http.ssl.enabled: true
```

### 5. `ERROR: unsupported ciphers [...] were requested but cannot be used in this JVM`

当指定的 SSL/TLS 加密套件无法被 Elasticsearch 运行的 JVM 支持时会出现此错误。安全功能会尽量使用该 JVM 支持的指定加密套件。

使用安全默认配置时也可能出现此错误，因为部分 OpenJDK 发行版默认不启用 PKCS11 提供程序。此时建议查阅 JVM 文档了解如何启用 PKCS11 提供程序。

另一个常见原因是在 Oracle JDK 上请求使用超过 128 位密钥长度加密的加密套件。此时必须安装 **JCE Unlimited Strength Jurisdiction Policy Files**。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-ssl.html)
