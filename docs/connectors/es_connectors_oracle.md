# Elastic Oracle 连接器参考（Elastic Oracle connector reference）

Oracle 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 **8.12.0** 起在 Elastic Cloud 中原生可用。使用此连接器需满足所有托管连接器要求。

### 创建 Oracle 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-oracle-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Oracle",
  "service_type": "oracle",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 使用

数据库用户需要 `CONNECT` 和 `DBA` 权限，且必须是要索引的表的所有者。

### 安全连接

要建立安全连接，需要在连接器运行的系统上安装 Oracle 服务：

1. 把 `oracle_home` 参数设置为 Oracle 主目录。如果配置文件不在默认位置，设置 `wallet_configuration_path` 参数。
2. 创建存储 wallet 的目录：`mkdir $ORACLE_HOME/ssl_wallet`
3. 在 `$ORACLE_HOME/network/admin` 创建名为 `sqlnet.ora` 的文件并添加内容：

   ```text
   WALLET_LOCATION = (SOURCE = (METHOD = FILE) (METHOD_DATA = (DIRECTORY = $ORACLE_HOME/ssl_wallet)))
   SSL_CLIENT_AUTHENTICATION = FALSE
   SSL_VERSION = 1.0
   SSL_CIPHER_SUITES = (SSL_RSA_WITH_AES_256_CBC_SHA)
   SSL_SERVER_DN_MATCH = ON
   ```

4. 运行以下命令创建 wallet 并附加 SSL 证书（替换文件名）：

   ```shell
   $ orapki wallet create -wallet path-to-oracle-home/ssl_wallet -auto_login_only
   $ orapki wallet add -wallet path-to-oracle-home/ssl_wallet -trusted_cert -cert path-to-oracle-home/ssl_wallet/root_ca.pem -auto_login_only
   ```

更多信息参见 Amazon RDS 关于 Oracle SSL 的文档与 Oracle 官方文档。

### 兼容性

兼容 Oracle Database 版本 18c、19c 与 21c。

### 配置

| 字段 | 描述 |
|---|---|
| Connection source | 确定 Oracle 源连接方式的下拉框：Service Name 或 SID。默认 `SID`。连接可插拔数据库时选 Service Name。 |
| SID | 数据库的 SID。 |
| Service name | 数据库的服务名。 |
| Host | Oracle 数据库服务器的 IP 地址或主机名。默认 `127.0.0.1`。 |
| Port | Oracle 数据库服务器的端口号。 |
| Username | 连接 Oracle 数据库服务器使用的用户名。 |
| Password | 连接 Oracle 数据库服务器使用的密码。 |
| Comma-separated list of tables | 要监视变更的表逗号分隔列表。默认 `*`。示例：`TABLE_1, TABLE_2` 或 `*` |

### 文档与同步

- 未定义主键的表会被跳过。
- 如果表的系统变更号（SCN）值不在 SMON_SCN_TIME 表的 min(SCN) 与 max(SCN) 值之间，连接器将无法获取最近更新时间，数据会在每次同步时索引。更多细节参见相关讨论帖。
- 不支持 `sys` 用户（包含 1000+ 系统表）。如需使用 sys 用户，请改用 `sysdba` 或 `sysoper` 并将其配置为用户名。
- 大于 10 MB 的文件不会被提取。
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。目前过滤由摄取管道控制。

### 已知问题

此连接器无已知问题。

## 自管理连接器参考

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.6.0+**。

### 配置

此数据源使用 `generic_database.py` 连接器源码，Oracle 特有代码参见 `oracle.py`。自管理连接器配置字段：

| 字段 | 描述 |
|---|---|
| `connection_source` | Oracle 源：Service Name 或 SID。默认 `SID`。 |
| `sid` | 数据库的 SID。 |
| `service_name` | 数据库的服务名。 |
| `host` | Oracle 数据库服务器的 IP 地址或主机名。默认 `127.0.0.1`。 |
| `port` | 端口号。 |
| `username` / `password` | 连接用的用户名与密码。 |
| `tables` | 要监视变更的表逗号分隔列表。默认 `*`。 |
| `oracle_protocol` | 建立连接使用的协议。默认 TCP。安全连接使用 TCPS。 |
| `oracle_home` | Oracle 主目录路径，用于以 thick 模式运行连接器以建立安全连接。非安全连接留空。 |
| `wallet_configuration_path` | SSL Wallet 配置文件的路径。 |
| `fetch_size` | 每次请求获取的行数。默认 `50`。 |
| `retry_count` | 对 Oracle 数据库请求失败后的重试次数。默认 `3`。 |

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: oracle`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步规则

与托管连接器部分相同。

### 端到端测试

```shell
make ftest NAME=oracle
```

默认使用中型数据集，更快测试可加 `DATA_SIZE=small` 参数：

```shell
make ftest NAME=oracle DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-oracle.html)
