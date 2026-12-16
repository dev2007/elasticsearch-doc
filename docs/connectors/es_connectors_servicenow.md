# Elastic ServiceNow 连接器参考（Elastic ServiceNow connector reference）

ServiceNow 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

ServiceNow 连接器自 8.10.0 起在 Elastic Cloud 中原生可用。

### 创建 ServiceNow 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-servicenow-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from ServiceNow",
  "service_type": "servicenow",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 兼容性

兼容以下 ServiceNow 版本：Tokyo、San Diego、Rome、Utah、Vancouver、Washington、Xanadu。

### 配置

设置连接器需要以下配置字段：

- **ServiceNow URL** — ServiceNow 实例的主机 URL。
- **Username** — ServiceNow 账户的用户名。
- **Password** — ServiceNow 账户的密码。
- **Comma-separated list of services** — 从 ServiceNow 获取数据的服务逗号分隔列表。值为 `*` 时连接器从 ServiceNow 提供的基本服务列表获取数据：
  - User
  - Incident
  - Requested Item
  - Knowledge
  - Change request

  > 如果配置了自定义服务，`*` 值默认不会从上述基本服务获取数据。此时需要显式写出这些服务名。

  默认 `*`。示例：`User, Incident, Requested Item, Knowledge, Change request`；`*`
- **Enable document level security** — 基于用户权限限制文档访问。详情参见「文档级安全」。

### 文档与同步

用户有权限访问的所有服务和记录将按提供的配置索引。连接器同步以下 ServiceNow 对象类型：

- 记录
- 附件

> 大于 10 MB 的文件内容不会被提取。默认不同步权限——参见文档级安全。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 文档级安全

文档级安全（DLS）确保 ServiceNow 中设置的身份和权限在 Elasticsearch 中得到维护，支持基于用户权限限制和个性化文档的读访问。访问控制同步确保此元数据在 Elasticsearch 文档中保持最新。

ServiceNow 连接器支持基于角色的 ACL 来启用文档级安全。对默认服务，连接器使用以下角色查找有权限访问文档的用户：

| 服务 | 角色 |
|---|---|
| User | admin |
| Incident | admin, sn_incident_read, ml_report_user, ml_admin, itil |
| Requested Item | admin, sn_request_read, asset, atf_test_designer, atf_test_admin |
| Knowledge | admin, knowledge, knowledge_manager, knowledge_admin |
| Change request | admin, sn_change_read, itil |

对默认服务之外的服务，连接器遍历带读操作的访问控制，找到这些服务对应的角色。

ServiceNow 连接器在服务（表）级别应用访问控制：同一 ServiceNow 表中的文档共享相同的访问控制设置；对表有权限的用户可以访问 Elasticsearch 中该表的所有文档。

ServiceNow 连接器不支持脚本化与条件权限。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效，通过源特定的 DSL JSON 片段定义：

**基于 Incident 服务的 incident 号索引文档**：

```json
[
  {
    "service": "Incident",
    "query": "numberSTARTSWITHINC001"
  }
]
```

**基于 User 服务的用户活动状态索引文档**：

```json
[
  {
    "service": "User",
    "query": "active=False"
  }
]
```

**基于 Knowledge 服务的作者名索引文档**：

```json
[
  {
    "service": "Knowledge",
    "query": "author.nameSTARTSWITHSystem Administrator"
  }
]
```

### 已知问题 / 故障排查 / 安全 / 内容提取

此连接器无已知问题。参见「故障排查」「安全」「内容提取」。

## 自管理连接器参考

### 配置

自管理连接器配置字段（snake_case）：

- **url** — ServiceNow 实例的主机 URL。
- **username** / **password** — ServiceNow 账户的用户名与密码。
- **services** — 服务逗号分隔列表，`*` 表示基本服务（注意自定义服务时需显式列出）。
- **retry_count** — 对 ServiceNow 请求失败后的重试次数。默认 `3`。
- **concurrent_downloads** — 获取附件内容的并发下载数。默认 `10`。
- **use_text_extraction_service** — 需要单独部署 Elastic 文本提取服务；要求摄取管道设置禁用文本提取。默认 `False`。
- **use_document_level_security** — 基于用户权限限制文档访问。

### 文档与同步 / 同步类型 / 文档级安全 / 同步规则

与托管连接器部分相同。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: servicenow`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 端到端测试

```bash
$ make ftest NAME=servicenow
```

使用 `PERF8=yes` 标志生成性能报告；用 `DATA_SIZE=` 参数在 `SMALL`、`MEDIUM`、`LARGE` 间切换测试数据集大小（默认 `MEDIUM`）。运行此测试不需要运行中的 Elasticsearch 实例或 ServiceNow 源——Docker Compose 管理开发环境的完整搭建。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-servicenow.html)
