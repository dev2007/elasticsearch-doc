# Elastic Dropbox 连接器参考（Elastic Dropbox connector reference）

Elastic Dropbox 连接器是 Dropbox 的连接器。此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.10.0** 起可用作托管连接器。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 创建 Dropbox 连接器

#### 使用 UI

1. 在 Kibana UI 中，从主菜单进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的原生 Dropbox 连接器。

更多操作参见「Kibana 中的连接器 UI」。

#### 使用 API

用 Create connector API 创建新的原生 Dropbox 连接器：

```http
PUT _connector/my-dropbox-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Dropbox",
  "service_type": "dropbox",
  "is_native": true
}
```

还需要为连接器创建 API 密钥。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

创建 API 密钥：

1. 运行以下命令（替换相应值），记下响应中的 `id` 和 `encoded` 返回值：

```http
POST /_security/api_key
{
  "name": "my-connector-api-key",
  "role_descriptors": {
    "my-connector-connector-role": {
      "cluster": [
        "monitor",
        "manage_connector"
      ],
      "indices": [
        {
          "names": [
            "my-index_name",
            ".search-acl-filter-my-index_name",
            ".elastic-connectors*"
          ],
          "privileges": ["all"],
          "allow_restricted_indices": false
        }
      ]
    }
  }
}
```

2. 用 `encoded` 值存储连接器密钥，并记下响应中的 `id`：

```http
POST _connector/_secret
{
  "value": "encoded_api_key"
}
```

3. 用 API 密钥 `id` 与连接器密钥 `id` 更新连接器：

```http
PUT /_connector/<connector_id>/_api_key_id
{
  "api_key_id": "API key_id",
  "api_key_secret_id": "secret_id"
}
```

### 使用

配置连接器前需要：

- 创建 Dropbox OAuth 应用
- 生成刷新令牌

#### Dropbox API 授权

**创建 Dropbox OAuth 应用**

1. 在 Dropbox App Console 注册新应用。选择 **Full Dropbox** API 应用并选择以下必需权限：
   - `files.content.read`
   - `sharing.read`
   - 使用文档级安全还需要：`team_info.read`、`team_data.member`、`team_data.content.read`、`members.read`
2. 应用创建后，记下 app key 和 app secret 值，配置 Dropbox 连接器时需要。

**生成刷新令牌**

1. 访问以下 URL，把 `<APP_KEY>` 替换为之前保存的 app key：`https://www.dropbox.com/oauth2/authorize?client_id=<APP_KEY>&response_type=code&token_access_type=offline`。响应应包含用于生成刷新令牌的授权码。授权码只能使用一次。
2. 在终端运行以下 curl 命令，替换相应值：
   `curl -X POST "https://api.dropboxapi.com/oauth2/token?code=<AUTHORIZATION_CODE>&grant_type=authorization_code" -u "<APP_KEY>:<APP_SECRET>"`
   
   保存响应中的刷新令牌用于连接器配置。确保响应包含以下 scopes 列表：`account_info.read`、`files.content.read`、`files.metadata.read`、`sharing.read`，以及使用文档级安全时的 `team_info.read`、`team_data.member`、`team_data.content.read`、`members.read`。

### 配置

设置连接器需要以下配置字段：

- **Path to fetch files/folders** — 从 Dropbox 获取文件/文件夹的文件夹路径。默认 `/`。此字段可被高级同步规则绕过。
- **App key** — 用于认证 Dropbox 应用的 App Key。
- **App secret** — 用于认证 Dropbox 应用的 App Secret。
- **Refresh token** — 用于认证 Dropbox 应用的刷新令牌。
- **Enable document level security** — 启用文档级安全（DLS）的开关。启用后，完整同步会获取每个文档的访问控制列表并存入 `_allow_access_control` 字段；访问控制同步会把用户的访问控制列表存入单独索引。
- **Include groups and inherited users** — 启用文档级安全后出现。索引权限时包含组和继承的用户。

> 启用「包含组和继承的用户」会导致显著的性能下降。

### 文档与同步

连接器同步以下对象和实体：

- **文件**（包含文件名、路径、大小、内容等元数据）
- **文件夹**

由于 Dropbox 的问题，Dropbox Paper 文件的元数据更新不会立即反映在 Dropbox UI 中，这会延迟连接器获得更新结果。一旦元数据变更在 Dropbox UI 中可见，更新即可用。

- 大于 10 MB 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 目前连接器不检索共享 Team 文件夹中的文件。
- 默认不同步权限。如果未启用文档级安全，所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效。

Dropbox 的高级同步规则允许基于匹配文件名中字符串的查询同步 Dropbox 文件。可以选择按 `file_extensions` 或 `file_categories` 过滤查询结果；两者同时提供时优先 `file_categories`。示例：

**仅查询**

```json
[
  { "query": "confidential" },
  { "query": "dropbox" }
]
```

**带文件扩展名过滤的查询**

```json
[
  {
    "query": "dropbox",
    "options": {
      "file_extensions": ["txt", "pdf"]
    }
  }
]
```

**带文件类别过滤的查询**

```json
[
  {
    "query": "test",
    "options": {
      "file_categories": [
        { ".tag": "paper" },
        { ".tag": "png" }
      ]
    }
  }
]
```

**限制**：启用高级同步规则时，Dropbox Paper 文件不支持内容提取。

### 已知问题 / 故障排查 / 安全 / 内容提取

参见各通用页：已知问题、故障排查、安全、内容提取。

## 自管理连接器

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.9.0+**。

### 创建与授权

创建与 OAuth 授权流程与托管连接器相同。自管理连接器额外配置字段：

- **path** — 从 Dropbox 获取文件/文件夹的文件夹路径。默认 `/`。
- **app_key**（必需）/ **app_secret**（必需）/ **refresh_token**（必需）
- **use_document_level_security** — 启用文档级安全的开关。
- **retry_count** — 对 Dropbox 请求失败后的重试次数。默认 `3`。
- **concurrent_downloads** — 获取附件内容的并发下载数。默认 `100`。
- **use_text_extraction_service** — 需要单独部署 Elastic 文本提取服务；要求管道设置禁用文本提取。默认 `False`。
- **include_inherited_users_and_groups** — 依赖文档级安全。索引权限时包含组和继承的用户。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: dropbox`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则

与托管连接器部分相同。

### 端到端测试

```sh
$ make ftest NAME=dropbox
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-dropbox.html)
