# Elastic Outlook 连接器参考（Elastic Outlook connector reference）

Elastic Outlook 连接器是 Outlook 数据源的连接器。

此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器在 Elastic Cloud 中可用作托管连接器（托管服务），兼容 Elastic 版本 **8.13.0+**。

使用此连接器需满足所有托管连接器要求。

### 创建 Outlook 连接器

#### 使用 UI

1. 在 Kibana UI 中进入 **Search → Connectors** 页面。
2. 选择 **New Native Connector** 按钮。
3. 选择 **Outlook** 连接器。

#### 使用 API

用 Create connector API 创建新的原生 Outlook 连接器：

```http
PUT _connector/my-outlook-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Outlook",
  "service_type": "outlook",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同（`POST /_security/api_key` → `POST _connector/_secret` → `PUT /_connector/<connector_id>/_api_key_id`）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 连接 Outlook

Outlook 连接器同时支持云端（Office365 Outlook）与本地（Exchange Server）平台。

**连接 Exchange Server**：连接器借助 `ldap3` Python 库获取 Active Directory 用户。

**连接 Office365 Outlook（Outlook 云端）**：用 Azure 集成，按以下步骤创建并配置 Azure 应用：

1. 进入 Azure Portal 登录。
2. 点击 App registrations 注册新应用。
3. 进入 Overview 标签，记下 Client ID 与 Tenant ID。
4. 点击 Certificates & secrets 标签创建新的客户端密钥并保存。
5. 进入 API permissions 标签：
   - 点击 Add permissions。
   - 选择 APIs my organization uses。
   - 搜索并选择 **Office 365 Exchange Online**，添加 `full_access_as_app` 应用权限。
   - 搜索并选择 **Microsoft Graph**，添加 `User.Read.All` 应用权限。

之后即可用记录的 Client ID、Tenant ID 与 Client Secret 配置 Outlook 连接器。

### 配置

| 字段 | 描述 |
|---|---|
| Outlook data source（必需） | 确定 Outlook 平台类型的下拉框：`outlook_cloud` 或 `outlook_server`。默认 `outlook_cloud`。 |
| Tenant ID | 数据源为 `outlook_cloud` 时必需。托管 Outlook 实例的 Azure 账户的 Tenant ID。 |
| Client ID | 数据源为 `outlook_cloud` 时必需。用于认证 Outlook 实例的 Client ID。 |
| Client Secret Value | 数据源为 `outlook_cloud` 时必需。用于认证 Outlook 实例的 Client Secret 值。 |
| Exchange Server | 数据源为 `outlook_server` 时必需。连接 Exchange 服务器的 IP。示例：`127.0.0.1` |
| Active Directory Server | 数据源为 `outlook_server` 时必需。从 Exchange Active Directory 获取用户的 IP。示例：`127.0.0.1` |
| Exchange server username | 数据源为 `outlook_server` 时必需。认证 Exchange 服务器的用户名。 |
| Exchange server password | 数据源为 `outlook_server` 时必需。认证 Exchange 服务器的密码。 |
| Exchange server domain name | 数据源为 `outlook_server` 时必需。Exchange 服务器用户的域名，如 `gmail.com` 或 `exchange.local`。 |
| Enable SSL | 是否启用 SSL 验证。默认 `False`。注意：仅适用于 Outlook Server。 |
| SSL certificate | 启用 SSL 时必需。SSL 证书内容。仅适用于 Outlook Server。 |
| Document level security | 启用文档级安全（DLS）的开关。启用后：完整同步获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。 |

### 内容提取

参见「内容提取」。

### 文档与同步

连接器同步以下对象和实体：

- **邮件**（收件箱邮件、已发送邮件、归档邮件、垃圾邮件）
- **联系人**
- **日历事件**
- **任务**
- **附件**（邮件附件、任务附件、日历附件）

- 大于 10 MB 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 文档级安全

DLS 支持基于用户权限限制文档访问。如何启用参见本页配置部分；构建搜索应用时的摄取方法参见「搜索应用中的 DLS」。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。

### 端到端测试 / 已知问题

注意：当前版本的连接器不支持端到端测试。

此连接器目前无已知问题。参见「已知问题」。

## 自管理连接器参考

可用性与创建流程与托管连接器相同（API 示例不带 `is_native: true`）。配置字段（snake_case）：`data_source`、`tenant_id`、`client_id`、`client_secret`、`exchange_server`、`active_directory_server`、`username`、`password`、`domain`、`ssl_enabled`、`ssl_ca`、`use_text_extraction_service`（默认 `False`）、`document_level_security`（仅适用于 Outlook Server）。文档与同步、同步类型与托管连接器相同；端到端测试当前版本不可用。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: outlook`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-outlook.html)
