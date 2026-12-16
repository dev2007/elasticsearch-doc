# Elastic Microsoft SQL 连接器参考（Elastic Microsoft SQL connector reference）

Elastic Microsoft SQL 连接器是 Microsoft SQL 数据库的连接器。此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（此数据源使用 `generic_database.py` 连接器源码，MSSQL 特有代码见 `mssql.py`）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.8.0** 起可用作托管连接器。要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 创建 Microsoft SQL 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-mssql-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Microsoft SQL",
  "service_type": "mssql",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 使用

用户需要 `sysadmin` SQL Server 角色。注意必须使用 SQL Server 认证，不支持 Windows 认证。

### 兼容性

以下版本与 Elastic 连接器框架兼容：

- Microsoft SQL Server 版本 2017、2019
- Azure SQL
- Amazon RDS for SQL Server

### 配置

设置连接器需要以下配置字段：

- **Host** — 托管 Microsoft SQL Server 的服务器主机地址。默认 `127.0.0.1`。示例：`192.158.1.38`、`demo.instance.demo-region.demo.service.com`
- **Port** — Microsoft SQL Server 的端口。默认 `1433`。
- **Username** — Microsoft SQL Server 账户的用户名（仅限 SQL Server 认证）。
- **Password** — Microsoft SQL Server 账户的密码（仅限 SQL Server 认证）。
- **Database** — Microsoft SQL Server 数据库名称。示例：`employee_database`、`customer_database`
- **Comma-separated list of tables** — 表列表，逗号分隔。值为 `*` 时从配置的数据库中所有表获取数据。默认 `*`。示例：`table_1, table_2`；`*`。此字段可被高级同步规则绕过。
- **Schema** — Microsoft SQL Server schema 名称。默认 `dbo`。示例：`dbo`、`custom_schema`
- **Enable SSL** — 启用 SSL 验证的开关。默认 `False`。
- **SSL certificate** — SSL 证书内容。禁用 SSL 时忽略。
- **Validate host** — 启用主机验证的开关。默认 `False`。

### 文档与同步

- 未定义主键的表会被跳过。
- 如果特定表和数据库的 `sys.dm_db_index_usage_stats` 表的 `last_user_update` 不可用，则该表的所有数据都会同步。
- 大于 10 MB 的文件不会被提取。
- 不同步权限。**所有**索引到 Elastic 部署的文档对该部署的**所有有访问权限的用户**可见。

### 同步规则

**基本同步规则**对所有连接器相同，默认可用。

高级同步规则支持远程过滤，需要**完整同步**才能生效，通过源特定的 DSL JSON 片段定义。示例数据：

`employee` 表：

| emp_id | name | age |
|---|---|---|
| 3 | John | 28 |
| 10 | Jane | 35 |
| 14 | Alex | 22 |

`customer` 表：

| c_id | name | age |
|---|---|---|
| 2 | Elm | 24 |
| 6 | Pine | 30 |
| 9 | Oak | 34 |

**两个查询**——从 `employee` 与 `customer` 表获取所有记录，数据分别同步到 Elasticsearch：

```json
[
  {"tables": ["employee"], "query": "SELECT * FROM employee"},
  {"tables": ["customer"], "query": "SELECT * FROM customer"}
]
```

**一个 WHERE 查询**——只获取 `emp_id` 大于 5 的记录：

```json
[
  {"tables": ["employee"], "query": "SELECT * FROM employee WHERE emp_id > 5"}
]
```

**一个 JOIN 查询**——按 `employee.emp_id` 与 `customer.c_id` 匹配执行 INNER JOIN：

```json
[
  {"tables": ["employee", "customer"], "query": "SELECT * FROM employee INNER JOIN customer ON employee.emp_id = customer.c_id"}
]
```

使用高级规则时，查询可以绕过配置字段 `tables`——查询指定的表未出现在配置中，或配置为 `*` 而高级同步规则只请求部分表时都会发生。

### 已知问题 / 故障排查 / 安全

此连接器无已知问题。参见「故障排查」与「安全」。

## 自管理连接器参考

可用性、创建流程与兼容性与托管连接器相同。

### 使用

用户需要 `sysadmin` 服务器角色，必须使用 SQL Server 认证，不支持 Windows 认证。

### 配置

此数据源使用 `generic_database.py` 连接器源码。自管理连接器配置字段（snake_case）：

- `host` — 服务器主机地址。默认 `127.0.0.1`。
- `port` — 端口。文档默认值为 `9090`（托管连接器默认 1433）。
- `username` / `password` — SQL Server 认证的用户名与密码。
- `database` — 数据库名称。
- `tables` — 表逗号分隔列表，`*` 表示全部。可被高级同步规则绕过。
- `fetch_size` — 每次请求获取的行数。
- `retry_count` — 每次失败请求的重试次数。
- `schema` — schema 名称。默认 `dbo`。
- `ssl_enabled` — SSL 验证开关。默认 `False`。
- `ssl_ca` — SSL 证书内容。禁用 SSL 时忽略。
- `validate_host` — 主机验证开关。默认 `False`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: mssql`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步规则

与托管连接器部分相同（相同示例数据与 JSON 片段）。

### 端到端测试

```sh
make ftest NAME=mssql
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-ms-sql.html)（正文取自 8.17 版补全）
