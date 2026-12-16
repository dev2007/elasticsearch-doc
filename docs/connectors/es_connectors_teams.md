# Elastic Microsoft Teams 连接器参考（Elastic Microsoft Teams connector reference）

Elastic Microsoft Teams 连接器是 Microsoft Teams 数据源的连接器。

此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic **8.14.0** 起可用作 Elastic Cloud 上的托管连接器（托管服务）。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

此连接器处于**技术预览**阶段，可能会发生变化。其设计和代码不如正式 GA 功能成熟，按「原样」提供，不附带任何保证。技术预览功能不受官方 GA 功能的支持 SLA 约束。

### 创建 Microsoft Teams 连接器

#### 使用 UI

1. 在 Kibana UI 中进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的原生 **Microsoft Teams** 连接器。

#### 使用 API

用 Create connector API 创建新的原生 Microsoft Teams 连接器：

```http
PUT _connector/my-microsoft_teams-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Microsoft Teams",
  "service_type": "microsoft_teams",
  "is_native": true
}
```

还需要为连接器创建 API 密钥（三步流程：`POST /_security/api_key` 记下 `id` 与 `encoded` → `POST _connector/_secret` 存储 `encoded` 值 → `PUT /_connector/<connector_id>/_api_key_id` 更新连接器）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 连接 Microsoft Teams

需要创建一个能访问资源的 Azure Active Directory 应用和服务主体：

1. 进入 Azure 门户并用 Azure 账户登录。
2. 进入 Azure Active Directory 服务。
3. 从左侧菜单选择 App registrations。
4. 点击 New registration 注册新应用。
5. 提供应用名称并可选受支持的账户类型（单租户/多租户）。
6. 点击 Register 完成注册，随后跳转到应用概览页，记下 Application (client) ID。
7. 滚动到 API permissions 部分点击 Add a permission，选择 Microsoft Graph。
8. 选择以下权限：
   - TeamMember.Read.All（Delegated）
   - Team.ReadBasic.All（Delegated）
   - TeamsTab.Read.All（Delegated）
   - Group.Read.All（Delegated）
   - ChannelMessage.Read.All（Delegated）
   - Chat.Read（Delegated）与 Chat.Read.All（Application）
   - Chat.ReadBasic（Delegated）与 Chat.ReadBasic.All（Application）
   - Files.Read.All（Delegated 与 Application）
   - Calendars.Read（Delegated 与 Application）
9. 点击 Add permissions 添加权限。
10. 点击 Grant admin consent 授予所需权限。此步骤需要管理员权限，非管理员需请求管理员在 Azure 门户中授予同意。
11. 在 Certificates & Secrets 标签下进入 Client Secrets，生成新的客户端密钥并保存 Value 列的字符串。

完成后用以下配置参数配置连接器。

### 配置

以下配置字段为必需：

- **client_id**（必需）— Azure 应用的唯一标识符，在应用概览页。示例：`ab123453-12a2-100a-1123-93fd09d67394`
- **secret_value**（必需）— 应用请求令牌时用于证明身份的字符串值，在 Azure 应用菜单的 Certificates & Secrets 标签下。示例：`eyav1~12aBadIg6SL-STDfg102eBfCGkbKBq_Ddyu`
- **tenant_id**（必需）— Azure Active Directory 实例的唯一标识符。示例：`123a1b23-12a3-45b6-7c8d-fc931cfb448d`
- **username**（必需）— Azure 应用的用户名。示例：`dummy@3hmr2@onmicrosoft.com`
- **password**（必需）— Azure 应用的密码。示例：`changeme`

### 内容提取

参见「内容提取」。

### 文档与同步

连接器同步以下对象和实体：

- USER_CHATS_MESSAGE
- USER_CHAT_TABS
- USER_CHAT_ATTACHMENT
- USER_CHAT_MEETING_RECORDING
- USER_MEETING
- TEAMS
- TEAM_CHANNEL
- CHANNEL_TAB
- CHANNEL_MESSAGE
- CHANNEL_MEETING
- CHANNEL_ATTACHMENT
- CALENDAR_EVENTS

注意：

- 大于 10 MB 的文件不会被提取。
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。

### 已知问题

- **Chat with Self 用户的一对一聊天消息无法通过 Graph API 获取**，因此这些消息不会索引到 Elasticsearch。

参见「已知问题」了解所有连接器的已知问题列表。

### 故障排查 / 安全

参见「故障排查」与「安全」。

## 自管理连接器参考

配置字段与托管连接器相同（snake_case：`client_id`、`secret_value`、`tenant_id`、`username`、`password`）。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: microsoft_teams`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 端到端测试

```bash
$ make ftest NAME=microsoft_teams
```

更快测试可加 `DATA_SIZE=small` 标志：

```bash
make ftest NAME=microsoft_teams DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-teams.html)
