# Elastic PostgreSQL 连接器参考（Elastic PostgreSQL connector reference）

PostgreSQL 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.8.0** 起可用作 Elastic 托管连接器。

### 创建 PostgreSQL 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-postgresql-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from PostgreSQL",
  "service_type": "postgresql",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 使用

用户必须把 `track_commit_timestamp` 设为 `on`——在 PostgreSQL 服务器中运行 `ALTER SYSTEM SET track_commit_timestamp = on;`。

### 兼容性

PostgreSQL 版本 11 至 15 与 Elastic 连接器兼容。

### 配置

设置以下配置字段：

- **Host** — 托管 PostgreSQL 实例的服务器主机地址。示例：`192.158.1.38`、`demo.instance.demo-region.demo.service.com`
- **Port** — 托管 PostgreSQL 实例的端口。示例：`5432`（默认）
- **Username** — PostgreSQL 账户的用户名。
- **Password** — PostgreSQL 账户的密码。
- **Database** — PostgreSQL 数据库名称。示例：`employee_database`、`customer_database`
- **Schema** — PostgreSQL 数据库的 schema。
- **Comma-separated List of Tables** — 表列表，逗号分隔。值为 `*` 时连接器从配置的数据库中的所有表获取数据。默认 `*`。示例：`table_1, table_2`；`*`。使用高级同步规则时此字段可被绕过。
- **Enable SSL** — 启用 SSL 验证的开关。默认禁用。
- **SSL Certificate** — SSL 证书内容。禁用 SSL 时忽略 `ssl_ca` 值。

### 文档与同步

- 表必须由 PostgreSQL 用户拥有。
- 未定义主键的表会被跳过。
- 要在 PostgreSQL 中获取最后更新时间，必须把 `track_commit_timestamp` 设为 `on`；否则所有数据会在每次同步时索引。
- 大于 10 MB 的文件不会被提取。
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效，通过源特定的 DSL JSON 片段定义。

#### 示例数据

以下示例使用如下数据。

**employee 表**

| emp_id | name | age |
|--------|------|-----|
| 3 | John | 28 |
| 10 | Jane | 35 |
| 14 | Alex | 22 |

**customer 表**

| c_id | name | age |
|------|------|-----|
| 2 | Elm | 24 |
| 6 | Pine | 30 |
| 9 | Oak | 34 |

#### 高级同步规则示例

**多表查询**

```json
[
  {
    "tables": ["employee"],
    "query": "SELECT * FROM employee"
  },
  {
    "tables": ["customer"],
    "query": "SELECT * FROM customer"
  }
]
```

**带 id_columns 的多表查询**

8.15.0 中为 PostgreSQL 连接器的高级同步规则新增了可选的 `id_columns` 字段。使用 `id_columns` 字段可以摄取没有主键的表——包含唯一字段的名称，连接器会用它们为文档生成唯一 ID。

```json
[
  {
    "tables": ["employee"],
    "query": "SELECT * FROM employee",
    "id_columns": ["emp_id"]
  },
  {
    "tables": ["customer"],
    "query": "SELECT * FROM customer",
    "id_columns": ["c_id"]
  }
]
```

**用 WHERE 子句过滤数据**

```json
[
  {
    "tables": ["employee"],
    "query": "SELECT * FROM employee WHERE emp_id > 5"
  }
]
```

**JOIN 操作**

```json
[
  {
    "tables": ["employee", "customer"],
    "query": "SELECT * FROM employee INNER JOIN customer ON employee.emp_id = customer.c_id"
  }
]
```

使用高级规则时，查询可以绕过配置字段 `tables`——查询指定的表未出现在配置中，或配置为 `*` 而高级同步规则只请求部分表时都会发生。

### 已知问题

此连接器无已知问题。

## 自管理连接器参考

### 配置

自管理连接器配置字段（snake_case）：

- **host** — PostgreSQL 实例的服务器主机地址。
- **port** — 端口。示例：`5432`、`9090`
- **username** / **password** — PostgreSQL 账户的用户名与密码。
- **database** — PostgreSQL 数据库名称。
- **schema** — PostgreSQL 数据库的 schema。
- **tables** — 表列表，逗号分隔，`*` 表示全部。可被高级同步规则绕过。
- **ssl_enabled** — 是否启用 SSL 验证。默认 `True`。
- **ssl_ca** — SSL 证书内容（启用 SSL 时）。禁用 SSL 时忽略。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: postgresql`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 端到端测试

```bash
$ make ftest NAME=postgresql
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-postgresql.html)
