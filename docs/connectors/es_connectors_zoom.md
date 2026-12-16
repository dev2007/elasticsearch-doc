# Elastic Zoom 连接器参考（Elastic Zoom connector reference）

Zoom 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic **8.14.0** 起可用作 Elastic Cloud 上的托管连接器（托管服务）。此连接器处于**技术预览**阶段，可能会发生变化。

### 创建 Zoom 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-zoom-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Zoom",
  "service_type": "zoom",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 连接 Zoom

需要创建一个能访问资源的 Server-to-Server OAuth 应用：

1. 进入 Zoom App Marketplace 并用 Zoom 账户登录。
2. 进入 Develop 服务。
3. 从下拉菜单选择 Build App。
4. 点击 Server-to-Server OAuth 按钮注册新应用。
5. 提供应用名称，点击 Create 完成注册。
6. 注册完成后跳转到应用概览页，记下 App Credentials 值。
7. 进入 Scopes 部分，点击 Add Scopes 按钮，添加以下细粒度 scopes：

```text
user:read:list_users:admin
meeting:read:list_meetings:admin
meeting:read:list_past_participants:admin
cloud_recording:read:list_user_recordings:admin
team_chat:read:list_user_channels:admin
team_chat:read:list_user_messages:admin
```

连接器向 Elasticsearch 摄取数据至少需要 `user:read:list_users:admin` scope。

8. 点击 Done 添加所选 scopes。
9. 进入 Activation 部分输入必要信息激活应用。

完成后用以下配置参数配置连接器。

### 配置

以下配置字段为必需：

- **Zoom application Account ID**（必需）— Zoom 平台中与特定 Zoom 账户关联的唯一标识符，在应用概览页。示例：`KVx-aQssTOutOAGrDfgMaA`
- **Zoom application Client ID**（必需）— 与 Zoom 平台集成的应用关联的唯一标识符。示例：`49Z69_rnRiaF4JYyfHusw`
- **Zoom application Client Secret**（必需）— 开发者在 Zoom 开发者门户注册应用时生成的机密信息。示例：`eieiUJRsiH543P5NbYadavczjkqgdRTw`
- **Recording Age Limit (Months)**（必需）— 从 Zoom 请求录制的时间范围，早于该限制的录制不会被索引（单位：月）。
- **Fetch past meeting details** — 获取过往会议的更多信息（详情与参与者）。默认 `False`。启用会增加同步时间。

### 内容提取

参见「内容提取」。

### 文档与同步

连接器同步以下对象和实体：

- 用户、进行中的会议、即将召开的会议、过往会议、录制、频道、聊天消息、聊天文件

- 大于 10 MB 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。

### 已知问题

- **会议**：用户只能索引不到一个月的会议。
- **聊天消息与文件**：用户只能索引不到 6 个月的聊天和文件。

参见「已知问题」了解所有连接器的已知问题列表。

### 故障排查 / 安全

参见「故障排查」与「安全」。

## 自管理连接器参考

可用性（技术预览）、连接 Zoom 与配置字段与托管连接器相同。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: zoom`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则 / 已知问题

与托管连接器部分相同。

### 端到端测试

```console
$ make ftest NAME=zoom
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-zoom.html)
