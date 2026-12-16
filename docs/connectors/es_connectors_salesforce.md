# Elastic Salesforce 连接器参考（Elastic Salesforce connector reference）

Elastic Salesforce 连接器是 Salesforce 数据源的连接器。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 8.12.0 起在 Elastic Cloud 中可用作托管连接器。使用此连接器需满足所有自管理连接器要求。

### 兼容性

兼容 Salesforce 与 Salesforce Sandbox。

### 创建 Salesforce 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-salesforce-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Salesforce",
  "service_type": "salesforce",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 创建 Salesforce 连接的应用（Connected App）

Salesforce 连接器通过连接的应用对 Salesforce 认证。按 Salesforce 官方文档「Configuring a Connected App for the OAuth 2.0 Client Credentials Flow」操作。

创建连接的应用时，在 **API (Enable OAuth Settings)** 部分确保启用以下设置：

- **Enable OAuth Settings**
- **Enable for Device Flow**（Callback URL 应为 Salesforce 占位回调 URL：`https://test.salesforce.com/services/oauth2/success`）
- **Require Secret for Web Server Flow**
- **Require Secret for Refresh Token Flow**
- **Enable Client Credentials Flow**

其他选项应禁用。在 **Selected OAuth Scopes** 部分包含以下 OAuth scopes：

- Manage user data via APIs (api)
- Perform requests at any time (refresh_token, offline_access)

### Salesforce 管理要求

默认情况下，Salesforce 连接器需要全局管理员权限访问 Salesforce 数据。可以创建最小权限的自定义用户来移除系统管理员角色要求：

1. 从 Salesforce Setup 菜单进入 Administration ⇒ Users ⇒ Profiles。
2. 创建新 profile。
3. 在 Existing Profile 下拉框选择 Read Only 或 Standard User，命名并保存。
4. 编辑新建的 profile。在 Object Permissions 下，为要摄取到 Elasticsearch 的标准对象和自定义对象分配至少 Read 访问权限。
5. 确保新 profile 至少对以下标准对象有 Read 权限：Account、Campaign、Case、Contact、EmailMessage、Lead、Opportunity、User。使用高级同步规则时需在 profile 中为该特定对象分配 Read 权限。
6. 进入 Users ⇒ Profiles，把新建 profile 分配给用户。
7. 进入 Connected apps，选择你的应用并选择 Edit policies，把客户端凭据流分配给具有自定义 profile 的用户。

### 查找 Client ID 与 Client Secret

创建连接的应用后不会自动显示。查找步骤：Setup → Platform Tools > Apps > App Manager → 点击应用旁三角选择 View → 页面加载后点击 Manage Consumer Details，Client ID 与 Client Secret 即显示在页面顶部。

### 配置

设置此连接器需要以下配置：

- **Domain**（必需）— Salesforce 账户的域，即 Salesforce URL 中的子域。例如 URL 为 `foo.my.salesforce.com` 时域为 `foo`；使用 Sandbox 时 URL 类似 `foo.sandbox.my.salesforce.com`，域为 `foo.sandbox`。
- **Client ID**（必需）— 连接的应用生成的 Client ID（Salesforce 文档也称 Consumer Key）。
- **Client Secret**（必需）— 连接的应用生成的 Client Secret（也称 Consumer Secret）。
- **Enable document level security** — 启用文档级安全（DLS）的开关。可选，默认禁用。

启用后：完整同步获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。

### 文档级安全（DLS）

DLS 支持基于用户权限限制文档访问。此功能对 Salesforce 连接器默认可用，支持标准与自定义对象。

Salesforce 通过 Profiles、Permission sets、Permission set Groups 设置权限。要摄取任何标准或自定义对象，必须确保至少授予该对象 Read 权限（可用上述任一方式）。设置好权限后，把 Profiles、Permission Set 或 Permission Set Groups 分配给用户。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效，用于在索引到 Elasticsearch 之前过滤 Salesforce 数据。参数：

1. `query`：过滤文档的 Salesforce 查询。
2. `language`：Salesforce 查询语言。允许值为 SOQL 与 SOSL。

**按指定查询与语言获取文档**：

SOQL 查询示例：

```json
[
  {
    "query": "SELECT Id, Name FROM Account",
    "language": "SOQL"
  }
]
```

SOSL 查询示例：

```json
[
  {
    "query": "FIND {Salesforce} IN ALL FIELDS",
    "language": "SOSL"
  }
]
```

**用 SOQL 和 SOSL 查询获取标准与自定义对象**（标准对象示例与自定义对象 `Connector__c` 示例）、**获取标准与自定义字段**（`SELECT FIELDS(ALL)`、`FIELDS(CUSTOM)`、`FIELDS(STANDARD)` 示例）详见原文。

### 文档与同步

连接器同步以下 Salesforce 对象：

- Accounts、Campaigns、Cases、Contacts、Content Documents（上传到 Salesforce 的文件）、Leads、Opportunities

连接器不会摄取任何无查询权限的对象。

- 大于 10 MB 的文件内容不会被提取。
- 默认不同步权限。必须启用文档级安全。

**同步类型**：所有连接器默认支持完整同步；此连接器还支持增量同步。

### 内容提取

连接器会检索满足以下条件的 Content Documents：附加到一个或多个被同步的对象上；文件类型可提取。未附加到受支持对象的 Content Documents 不会被摄取。单个 Content Document 附加到多个受支持对象时只会创建一个 Elastic 文档，其 `related_ids` 字段保留到每个关联对象的链接。

### 已知问题

- **DLS 功能是「类型级」而非「文档级」**：8.13.0 加入的 Salesforce DLS 不支持对特定 Salesforce 对象的特定访问控制。如果某用户/组可以访问某类型的任意对象（Case、Lead、Opportunity 等），该用户/组会出现在该类型所有对象的 `_allow_access_control` 列表中。详见 GitHub issue 3028。
- **只摄取前 500 个嵌套实体**：部分实体是嵌套的（通过 JOIN 查询与父对象一起摄取），如 EmailMessages、CaseComments、FeedComments。连接器限制每个父对象只取前 500 个实体。目前唯一的变通方法是 fork Connectors 仓库并修改 Salesforce 连接器代码提高限制。

## 自管理连接器参考

兼容 Elastic 版本 **8.10.0+**。可用性、连接的应用创建、管理要求、配置（snake_case：`domain`、`client_id`、`client_secret`、`use_document_level_security`）、查找 Client ID/Secret、DLS、同步规则、文档与同步、内容提取、已知问题与托管连接器相同。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: salesforce`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-salesforce.html)
