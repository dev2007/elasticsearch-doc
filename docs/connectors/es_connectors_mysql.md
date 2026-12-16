# Elastic MySQL 连接器参考（Elastic MySQL connector reference）

Elastic MySQL 连接器是 MySQL 数据源的连接器。此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.5.0** 起可用作托管连接器。除共同要求外无其他前提条件。

### 兼容性

兼容 MySQL 5.6 及更高版本，以及与之兼容的 MariaDB 数据库。数据源与 Elastic 部署必须能通过网络互相通信。

### 创建 MySQL 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-mysql-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from MySQL",
  "service_type": "mysql",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 配置

每次创建由该连接器管理的索引时，都会创建新的连接器配置。需要数据源的以下部分或全部信息：

- **Host** — MySQL 主机的 IP 地址或域名（不含端口）。示例：`192.158.1.38`、`localhost`
- **Port** — MySQL 主机的端口。示例：`3306`、`3307`
- **Username** — 连接器使用的 MySQL 用户名。用户必须能访问配置的数据库。建议为每个连接器创建专用的只读用户。
- **Password** — 连接器使用的 MySQL 密码。
- **Database** — 要同步的 MySQL 数据库。示例：`products`、`orders`
- **Comma-separated list of tables** — 配置的数据库中要同步的表，一个或多个表名以逗号分隔。示例：`furniture, food, toys`；`laptops`。使用高级同步规则时此字段可被绕过。
- **Enable SSL** — 是否启用 SSL 验证。默认 `True`。
- **SSL Certificate** — SSL 证书内容。禁用 SSL 时忽略。

### 文档与同步

连接器配置中包含的 MySQL 数据库中的所有记录都会被提取并转换为 Elasticsearch 索引中的文档。

- MySQL 表的每一行对应创建一个 Elasticsearch 文档。
- 每一列转换为 Elasticsearch 字段。
- Elasticsearch 动态映射 MySQL 数据类型到 Elasticsearch 数据类型。
- 未定义主键的表会被跳过。
- 表示其他记录的字段值会被替换为该记录的主键（复合主键用 `_` 连接）。

Elasticsearch 映射在第一个文档创建时生成。每次同步都是「完整」同步。对发现的每个 MySQL 行：不存在时创建；已存在时替换并递增版本；Elasticsearch 中已存在但 MySQL 表中不再存在的行会从 Elasticsearch 删除。

- 大于 10 MB 的文件不会被提取。
- 默认不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

MySQL 的高级规则可用于向 MySQL 实例传递任意 SQL 语句。需要在「tables」字段中指定自定义查询用到的表：

```json
[
    {
        "tables": ["table1", "table2"],
        "query": "SELECT ... FROM ..."
    }
]
```

使用高级规则时，查询可以绕过配置字段 `tables`——查询指定的表未出现在配置中，或配置为 `*` 而高级同步规则只请求部分表时都会发生。

### 已知问题

- **从技术预览连接器（8.7 或更早）升级到 8.8 会导致 MySQL 连接器配置无效。** 8.8 之前的连接器可能缺少运行所需的配置字段。可通过 update 请求为 `.elastic-connectors` 索引中的连接器文档补全 `tables`（list，`*`）、`ssl_enabled`（bool，false）、`ssl_ca`（str，空）、`fetch_size`（int，50）、`retry_count`（int，3）等缺失字段。
- **升级到 8.8 不会迁移 MySQL 同步规则。** 升级后必须重新创建同步规则。

## 自管理连接器参考

可用性、兼容性与配置与托管连接器相同。配置字段为 snake_case：`host`、`port`、`username`、`password`、`database`、`tables`、`ssl_enabled`、`ssl_ca`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: mysql`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步规则

与托管连接器部分相同。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-mysql.html)
