# Elastic Jira 连接器参考（Elastic Jira connector reference）

Jira 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 **8.9.1** 起可用作 Elastic Cloud 上的托管连接器。

Jira Data Center 支持在 **8.13.0** 中以技术预览形式添加，可能会发生变化。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 创建 Jira 连接器

#### 使用 UI / 使用 API

与标准流程一致：UI 中进入 **Search → Content → Connectors** 创建原生 Jira 连接器；API 方式：

```http
PUT _connector/my-jira-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Jira",
  "service_type": "jira",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同（`POST /_security/api_key` → `POST _connector/_secret` → `PUT _connector/<connector_id>/_api_key_id`）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 兼容性

- Jira Cloud、Jira Server 与 Jira Data Center 版本 7 或更高。

### 配置

设置连接器需要以下配置字段：

- **Jira data source** — 确定 Jira 平台类型的下拉框：Jira Cloud、Jira Server 或 Jira Data Center。默认 `Jira Cloud`。
- **Jira Data Center username / password** — Jira Data Center 账户的用户名与密码。
- **Jira Cloud service account id** — 用于认证 Jira Cloud 的邮箱。示例：`jane.doe@example.com`
- **Jira Cloud API token** — 用于认证 Jira Cloud 的 API 令牌。
- **Jira Server username / password** — Jira Server 账户的用户名与密码。
- **Jira host url** — 托管 Jira 的域名。示例：`https://192.158.1.38:8080/`、`https://test_user.atlassian.net/`
- **Jira project keys** — 用于从 Jira Server 或 Cloud 获取数据的 Project Key 逗号分隔列表。值为 `*` 时获取所有项目的数据。默认 `*`。示例：`EC, TP`；`*`
- **Enable SSL** — 是否启用 SSL 验证。默认 `False`。
- **SSL certificate** — SSL 证书内容。`ssl_enabled` 为 `False` 时忽略。
- **Enable document level security** — 启用文档级安全（DLS）的开关。启用后，完整同步获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。

  要在 Jira Administration 中访问用户数据，创建的账户必须被授予 Jira Administration 的产品访问权限，由 Atlassian Admin 管理员授予，访问级别应为 Product Admin。

### 文档与同步

连接器同步以下对象和实体：

- **项目**（含描述、项目 key、项目类型、负责人等元数据）
- **Issues**（所有类型：Task、Bug、Sub-task、Enhancement、Story 等；含 issue 类型、父 issue 详情、修复版本、影响版本、解决结果、附件、评论、子任务详情、优先级、自定义字段等元数据）
- **附件**

注意：已归档的项目和 issue 不会被索引。

- 大于 10 MB 的文件内容不会被提取。
- 默认不同步权限。必须先启用 DLS。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

此连接器支持用于远程过滤的高级同步规则，通过源特定的 DSL JSON 片段定义。

**示例 1**：按 Jira issue 状态索引内容。

```json
[
  {
    "query": "project = Collaboration AND status = 'In Progress'"
  },
  {
    "query": "status IN ('To Do', 'In Progress', 'Closed')"
  }
]
```

**示例 2**：按给定项目 issue 的优先级索引数据。

```json
[
  {
    "query": "priority in (Blocker, Critical) AND project in (ProjA, ProjB, ProjC)"
  }
]
```

**示例 3**：按负责人和创建时间索引数据。

```json
[
  {
    "query": "assignee is EMPTY and created < -1d"
  }
]
```

### 文档级安全

启用 DLS 会导致显著的性能下降，因为该功能所需的对数据源的 API 调用受到速率限制，影响内容获取速度。

当 `data_source` 设为 Confluence Data Center 或 Server 时，由于所用 API 的限制，访问控制同步只会获取 1000 个用户。

### 已知问题

- **启用文档级安全影响性能**（同上）。

参见「已知问题」了解所有连接器的已知问题列表。

## 自管理连接器

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.7.0+**。Jira Data Center 支持自 8.13.0 起为技术预览。

### 配置

自管理连接器配置字段（snake_case）：

- **data_source** — Jira 平台类型：Jira Cloud、Jira Server 或 Jira Data Center。默认 `Jira Cloud`。
- **data_center_username / data_center_password** — Jira Data Center 账户的用户名与密码。
- **username / password** — Jira Server 账户的用户名与密码。
- **account_email** — 用于认证 Jira Cloud 的邮箱。
- **api_token** — 用于认证 Jira Cloud 的 API 令牌。
- **jira_url** — 托管 Jira 的域名。
- **projects** — Project Key 逗号分隔列表，`*` 表示全部。此字段可被高级同步规则绕过。
- **ssl_enabled** / **ssl_ca** — SSL 验证开关与证书内容。
- **retry_count** — 对 Jira 请求失败后的重试次数。默认 `3`。
- **concurrent_downloads** — 获取附件内容的并发下载数。默认 `100`。
- **use_document_level_security** — DLS 开关。
- **use_text_extraction_service** — 需要单独部署 Elastic 文本提取服务；要求摄取管道设置禁用文本提取。默认 `False`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: jira`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则 / 文档级安全 / 已知问题

与托管连接器部分相同。

### 端到端测试

```bash
$ make ftest NAME=jira
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-jira.html)
