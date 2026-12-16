# Elastic Slack 连接器参考（Elastic Slack connector reference）

Elastic Slack 连接器是 Slack 数据源的连接器。

此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic **8.14.0** 起可用作 Elastic Cloud 上的托管连接器（托管服务）。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

此连接器处于**技术预览**阶段，可能会发生变化。其设计和代码不如正式 GA 功能成熟，按「原样」提供，不附带任何保证。技术预览功能不受官方 GA 功能的支持 SLA 约束。

### 创建 Slack 连接器

#### 使用 UI

1. 在 Kibana UI 中进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的原生 **Slack** 连接器。

#### 使用 API

用 Create connector API 创建新的原生 Slack 连接器：

```http
PUT _connector/my-slack-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Slack",
  "service_type": "slack",
  "is_native": true
}
```

还需要为连接器创建 API 密钥（三步流程：`POST /_security/api_key` 记下 `id` 与 `encoded` → `POST _connector/_secret` 存储 `encoded` 值 → `PUT /_connector/<connector_id>/_api_key_id` 更新连接器）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 使用

需要在 Kibana 的 Search → Connectors 页面选择 Slack 磁贴创建连接器。

**创建 Slack 应用**

创建后将获得连接器用于认证的凭据，同时会创建一个新的 Bot 用户。连接器只会同步 Bot 用户是其成员的频道中的消息。创建步骤：

1. 访问 https://api.slack.com/apps 并点击 **Create New App**。
2. 选择 **From Scratch**。
3. 命名应用并选择要同步的工作区。视工作区设置可能提示需要管理员批准，稍后处理。
4. 在侧边栏进入 **OAuth & Permissions**。
5. 滚动到 **Scopes** 部分添加以下 scopes：`channels:history`、`channels:read`、`users:read`。可选：如希望 App Bot 自动加入公共频道，还可添加 `channels:join`。
6. 滚动到 **OAuth Tokens for Your Workspace** 安装应用。工作区可能要求管理员批准，如需批准请先请求并待批准后继续。
7. 复制并保存新的 **Bot User OAuth Token**，配置连接器时使用。

### 配置

以下配置字段为必需：

- **`token`**（必需）— 创建并安装 Slack App 生成的 Bot User OAuth Token。
- **`fetch_last_n_days`**（必需）— 从 Slack 获取历史消息的天数。必须为正数以获取该天数内的数据子集；设为 0 则获取工作区开始以来的全部数据。默认 180 天。
- **`auto_join_channels`**（必需）— 连接器是否让 App 的 Bot 用户自动加入所有公共频道。连接器只同步 Bot 用户是其成员的频道中的消息。默认 Bot 不自动加入任何频道，须手动邀请到要同步的每个频道。启用此设置时 App 必须有 `channels.join` scope。
- **`sync_users`**（必需）— 连接器是否为每个 Slack 用户索引一个文档。默认只创建频道和消息文档。但无论此设置如何，App 都需要 `users.read` scope 并会请求枚举工作区所有用户（以便消息中附上可读的用户名而非不可读的 User UID）。因此禁用此设置不会提升速度，只是减少 Elasticsearch 中的总存储量。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。

### 内容提取

此连接器目前不支持处理 Slack 附件或其他二进制文件。

### 文档与同步

连接器同步以下对象和实体：

- 频道
- 消息
- 用户（可配置）

注意：

- 只同步公共频道及来自公共频道的消息。
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 已知问题 / 故障排查 / 安全

此连接器目前无已知问题。参见「故障排查」与「安全」。

## 自管理连接器参考

可用性与前提条件同托管连接器（技术预览）。配置字段与托管连接器相同（snake_case：`token`、`fetch_last_n_days`、`auto_join_channels`、`sync_users`）。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: slack`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 端到端测试

```console
$ make ftest NAME=slack
```

更快测试可加 `DATA_SIZE=small` 标志：

```console
make ftest NAME=slack DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-slack.html)
