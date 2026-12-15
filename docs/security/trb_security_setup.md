# Setup-passwords 命令因连接失败而报错（Setup-passwords command fails due to connection failure）

`elasticsearch-setup-passwords` 命令通过发送用户管理 API 请求为内置用户设置密码。如果集群的 HTTP（REST）接口使用 SSL/TLS，该命令会尝试通过 HTTPS 协议建立连接。如果连接尝试失败，命令也会失败。

## 症状

**1. Elasticsearch 运行 HTTPS，但命令未能检测到，返回如下错误：**

```text
Cannot connect to elasticsearch node.
java.net.SocketException: Unexpected end of file from server
...
ERROR: Failed to connect to elasticsearch at
http://127.0.0.1:9200/_security/_authenticate?pretty.
Is the URL correct and elasticsearch running?
```

**2. 配置了 SSL/TLS 但无法建立信任，命令返回如下错误：**

```text
SSL connection to
https://127.0.0.1:9200/_security/_authenticate?pretty
failed: sun.security.validator.ValidatorException:
PKIX path building failed:
sun.security.provider.certpath.SunCertPathBuilderException:
unable to find valid certification path to requested target
Please check the elasticsearch SSL settings under
xpack.security.http.ssl.
...
ERROR: Failed to establish SSL connection to elasticsearch at
https://127.0.0.1:9200/_security/_authenticate?pretty.
```

**3. 主机名验证失败导致命令失败，返回如下错误：**

```text
SSL connection to
https://idp.localhost.test:9200/_security/_authenticate?pretty
failed: java.security.cert.CertificateException:
No subject alternative DNS name matching
elasticsearch.example.com found.
Please check the elasticsearch SSL settings under
xpack.security.http.ssl.
...
ERROR: Failed to establish SSL connection to elasticsearch at
https://elasticsearch.example.com:9200/_security/_authenticate?pretty.
```

## 解决方法

1. 如果集群的 HTTP 接口使用 TLS/SSL 但命令尝试建立非安全连接，用 `--url` 命令选项显式指定 HTTPS URL，或者把 `xpack.security.http.ssl.enabled` 设置为 `true`：

   ```bash
   elasticsearch-setup-passwords --url https://127.0.0.1:9200
   ```

2. 如果命令不信任 Elasticsearch 服务器，检查是否配置了 `xpack.security.http.ssl.certificate_authorities` 设置或 `xpack.security.http.ssl.truststore.path` 设置：

   ```yaml
   xpack.security.http.ssl.certificate_authorities: "path/to/ca.crt"
   ```

   或

   ```yaml
   xpack.security.http.ssl.truststore.path: "path/to/truststore.p12"
   ```

3. 如果主机名验证失败，可以把 `xpack.security.http.ssl.verification_mode` 设置为 `certificate` 来禁用该验证：

   ```yaml
   xpack.security.http.ssl.verification_mode: certificate
   ```

有关这些设置的更多信息参见「安全设置」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-setup.html)
