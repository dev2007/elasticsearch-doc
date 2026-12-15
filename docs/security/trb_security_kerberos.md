# 常见 Kerberos 异常（Common Kerberos exceptions）

## 症状

由于 GSS 协商失败或服务登录失败（服务端或 Elasticsearch http 客户端中），用户认证失败。下面列出一些常见异常及解决提示。

## 解决方法

### 1. `Failure unspecified at GSS-API level (Mechanism level: Checksum failed)`

- **HTTP 客户端侧**：可能与密码不正确有关。
- **Elasticsearch 服务端日志**：可能与 Elasticsearch 服务 keytab 有关。keytab 文件存在但以该用户登录失败。请检查 keytab 是否过期，并检查其中凭据是否为最新；否则需要替换。

可以用 `klist` 或 `ktab` 等工具列出 keytab 中的主体并验证它们；可以用 `kinit` 测试能否用该 keytab 获取初始票据。请查阅 Kerberos 环境中的这些工具及其文档。

Kerberos 依赖正确的主机名解析，请检查 DNS 基础设施。不正确的 DNS 设置、DNS SRV 记录或 `krb5.conf` 中 KDC 服务器的配置都可能导致主机名解析问题。

### 2. `Failure unspecified at GSS-API level (Mechanism level: Request is a replay (34))` 与 `Failure unspecified at GSS-API level (Mechanism level: Clock skew too great (37))`

为防止重放攻击，Kerberos V5 对计算机时钟同步设置了最大容差，通常为 5 分钟。请检查域内各机器的时间是否同步。

### 3. `gss_init_sec_context() failed: An unsupported mechanism was requested` 与 `No credential found for: 1.2.840.113554.1.2.2 usage: Accept`

通常在使用 `curl` 测试 Elasticsearch Kerberos 设置时在客户端侧看到这些消息。例如使用旧版本 curl 时缺少 Kerberos Spnego 支持。Elasticsearch 的 Kerberos realm 仅支持 **Spnego 机制（Oid 1.3.6.1.5.5.2）**，尚不支持 Kerberos 机制（Oid 1.2.840.113554.1.2.2）。

确保：

- 已安装 curl **7.49 或更高版本**，旧版本 curl 有已知的 Kerberos 缺陷。
- `curl -V` 输出中列出 GSS-API、Kerberos 和 SPNEGO 特性；否则需要编译带这些支持的 curl 版本。

最新 curl 版本可从 https://curl.haxx.se/download.html 下载。

## 启用调试日志

Kerberos 日志往往晦涩难懂，且由于依赖 DNS 和 NTP 等外部服务，可能出问题的环节很多，可能需要启用额外的调试日志来确定根本原因。

Elasticsearch 使用 JAAS Kerberos 登录模块提供 Kerberos 支持。要为登录模块启用调试日志，使用以下 Kerberos realm 设置：

```yaml
xpack.security.authc.realms.kerberos.<realm-name>.krb.debug: true
```

更多信息参见 Kerberos realm 设置。

有时可能需要深入理解 SPNEGO GSS 上下文协商期间的问题或查看 Kerberos 消息交换。要在 JVM 上启用 Kerberos/SPNEGO 调试日志，添加以下 JVM 系统属性：

```properties
-Dsun.security.krb5.debug=true
-Dsun.security.spnego.debug=true
```

更多 JVM 系统属性信息参见「设置 JVM 选项」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-kerberos.html)
