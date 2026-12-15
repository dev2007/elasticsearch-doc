# SSLHandshakeException 导致连接失败（SSLHandshakeException causes connections to fail）

## 症状

- `SSLHandshakeException` 导致到节点的连接失败，表明存在配置问题。下面列出了一些常见异常及解决提示。

## 解决方法

### 1. `java.security.cert.CertificateException: No name matching node01.example.com found`

表示客户端连接到了 `node01.example.com`，但返回的证书中不包含名称 `node01.example.com`。

**如何解决：**

- 多数情况下，可以通过确保创建证书时指定了该名称来解决。更多信息参见「使用 TLS 加密节点间通信」。
- 另一种情况是环境根本不想在证书中使用 DNS 名称。此时 `elasticsearch.yml` 中的所有设置（包括 `network.publish_host`）应仅使用 IP 地址。

### 2. `java.security.cert.CertificateException: No subject alternative names present`

表示客户端连接到了 IP 地址，但返回的证书不包含任何 `SubjectAlternativeName` 条目。

**要点：**

- 只有在创建证书时把 IP 地址指定为 `SubjectAlternativeName`，它才会用于主机名验证。
- 如果本意是用 IP 地址做主机名验证，则需要用相应的 IP 地址重新生成证书。

### 3. `javax.net.ssl.SSLHandshakeException: null cert chain` 与 `javax.net.ssl.SSLException: Received fatal alert: bad_certificate`

- `SSLHandshakeException` 表示客户端返回了**不受信任的自签名证书**，在信任库或密钥库中找不到。
- 该 `SSLException` 出现在连接的**客户端**侧。

### 4. `sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target` 与 `javax.net.ssl.SSLException: Received fatal alert: certificate_unknown`

- `SunCertPathBuilderException` 表示握手期间返回的证书**不受信任**。此消息出现在连接的**客户端**侧。
- 该 `SSLException` 出现在连接的**服务端**侧。
- 签名返回证书的 CA 证书**在密钥库或信任库中未找到**，需要添加以信任该证书。

### 5. `javax.net.ssl.SSLHandshakeException: Invalid ECDH ServerKeyExchange signature`

- 可能表示**密钥与对应证书不匹配**导致握手失败。
- 检查配置的证书颁发机构、证书和密钥所用文件的内容。尤其要**确认密钥和证书属于同一密钥对**。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-sslhandshake.html)
