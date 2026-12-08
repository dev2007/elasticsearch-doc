# SQL JDBC

Elasticsearch 的 SQL JDBC 驱动是功能丰富、特性完整的 Elasticsearch JDBC 驱动。它是 Type 4 驱动，即平台无关、独立、直连数据库的纯 Java 驱动，可将 JDBC 调用转换为 Elasticsearch SQL。

## 安装

可以通过以下途径获取 JDBC 驱动：

- 专用下载页面：elastic.co 提供链接，通常用于手动下载。
- Maven 依赖：兼容 Maven 的工具可以自动将其作为依赖项获取：

```xml
<dependency>
  <groupId>org.elasticsearch.plugin</groupId>
  <artifactId>x-pack-sql-jdbc</artifactId>
  <version>8.18.8</version>
</dependency>
```

来自 Maven Central Repository，或通过将以下内容加入仓库列表从 artifacts.elastic.co/maven 获取：

```xml
<repositories>
  <repository>
    <id>elastic.co</id>
    <url>https://artifacts.elastic.co/maven</url>
  </repository>
</repositories>
```

## 版本兼容性

驱动版本必须与 Elasticsearch 版本兼容。驱动版本不能比 Elasticsearch 版本更新，例如 Elasticsearch 7.10.0 不兼容 8.18.8 驱动。

| Elasticsearch 版本 | 兼容的驱动版本 | 示例 |
|---|---|---|
| 8.0.0–8.18.8 | 相同版本；任何更早的 8.x 版本；7.7.0 之后的任何 7.x 版本。 | Elasticsearch 8.18.8 兼容 8.18.8 及更早的 8.x 驱动，也兼容 7.7.0 及之后的 7.x 驱动。 |
| 7.7.1–7.17 | 相同版本；早于当前版本的 7.x 驱动，最低到 7.7.0。 | Elasticsearch 7.10.0 兼容 7.7.0–7.10.0 驱动。 |
| 7.7.0 及更早版本 | 仅相同版本。 | Elasticsearch 7.6.1 只兼容 7.6.1 驱动。 |

## 设置

驱动主类是 `org.elasticsearch.xpack.sql.jdbc.EsDriver`。注意该驱动实现了 JDBC 4.0 Service Provider 机制，只要在类路径中可用就会自动注册。

注册后，驱动识别以下 URL 语法：

```text
jdbc:[es|elasticsearch]://[[http|https]://]?[host[:port]]?/[prefix]?[\?[option=value]&]*
```

- `jdbc:[es|elasticsearch]://` — 前缀，必需。
- `[[http|https]://]` — 要使用的 HTTP 连接类型，可选值为 `http`（默认）或 `https`，可选。
- `[host[:port]]` — 主机（默认 `localhost`）和端口（默认 `9200`），可选。
- `[prefix]` — 前缀（默认空），通常在 Elasticsearch 托管于某个路径下时使用，可选。
- `[option=value]` — JDBC 驱动的属性，默认为空，可选。

驱动识别以下属性：

### 基本属性

- `timezone`（默认 JVM 时区）— 驱动按连接使用的时区，用其 ID 表示。强烈建议设置（例如 `UTC`），因为 JVM 时区可能变化、对整个 JVM 全局且在安全管理器下不易更改。

### 网络属性

- `connect.timeout`（默认 `30000`）— 连接超时，单位毫秒，即等待与服务器建立连接的最长时间。
- `network.timeout`（默认 `60000`）— 网络超时，单位毫秒，即等待网络的最长时间。
- `page.size`（默认 `1000`）— 页大小，按条目数计，即服务器每页返回的结果数。
- `page.timeout`（默认 `45000`）— 页面超时，单位毫秒，即服务器上滚动游标的最短保留期。需要在服务端使用有状态滚动游标的查询可能在此超时后失败。因此在滚动遍历大型结果集时，处理 `page.size` 条记录的时间不应超过 `page.timeout` 毫秒。
- `query.timeout`（默认 `90000`）— 查询超时，单位毫秒，即等待查询返回的最长时间。

### 基本认证

- `user` — 基本认证用户名。
- `password` — 基本认证密码。

### SSL

- `ssl`（默认 `false`）— 启用 SSL。
- `ssl.keystore.location` — keystore（如果使用）的位置。
- `ssl.keystore.pass` — keystore 密码。
- `ssl.keystore.type`（默认 `JKS`）— keystore 类型，`PKCS12` 是常见的替代格式。
- `ssl.truststore.location` — truststore 的位置。
- `ssl.truststore.pass` — truststore 密码。
- `ssl.truststore.type`（默认 `JKS`）— truststore 类型，`PKCS12` 是常见的替代格式。
- `ssl.protocol`（默认 `TLS`）— 要使用的 SSL 协议。

### 代理

- `proxy.http` — HTTP 代理主机名。
- `proxy.socks` — SOCKS 代理主机名。

### 映射

- `field.multi.value.leniency`（默认 `true`）— 对多值字段是宽松处理并返回第一个值（`true`，不保证返回哪个值，通常是自然升序的第一个），还是抛出异常。

### 索引

- `index.include.frozen`（默认 `false`）— 查询执行时是否包含冻结索引。

### 集群

- `catalog` — 查询使用的默认 catalog（集群）。如果未指定，查询只对本地集群中的数据执行。

> [preview] 此功能处于技术预览阶段，可能在未来版本中更改或移除。Elastic 会尽力修复问题，但技术预览功能不受正式 GA 功能的支持 SLA 约束。参见跨集群搜索。

### 错误处理

- `allow.partial.search.results`（默认 `false`）— 分片失败时是返回部分结果，还是抛出底层异常使查询失败（默认行为）。

### 故障排查

- `debug`（默认 `false`）— 设为 `true` 会启用调试日志。
- `debug.output`（默认 `err`）— 调试日志的输出目标。默认发送到标准错误；值 `out` 会将日志重定向到标准输出；也可以指定文件路径。

### 其他

- `validate.properties`（默认 `true`）— 禁用时会忽略拼写错误或无法识别的属性；启用时，如果提供的属性无法识别则抛出异常。

把以上内容组合起来，下面的 URL：

```text
jdbc:es://http://server:3456/?timezone=UTC&page.size=250
```

会打开一个到 `server` 端口 `3456` 的 Elasticsearch SQL 连接，将 JDBC 连接时区设为 `UTC`，页大小设为 `250` 条记录。

## 子页面

- [API 使用](./sql_jdbc_api_usage)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-jdbc.html)
