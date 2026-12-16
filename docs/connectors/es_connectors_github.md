# Elastic GitHub 连接器参考（Elastic GitHub connector reference）

Elastic GitHub 连接器是 GitHub 的连接器。此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.11.0** 起可用作托管连接器。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 创建 GitHub 连接器

#### 使用 UI

1. 在 Kibana UI 中，从主菜单进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的原生 GitHub 连接器。

#### 使用 API

用 Create connector API 创建新的原生 GitHub 连接器：

```http
PUT _connector/my-github-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from GitHub",
  "service_type": "github",
  "is_native": true
}
```

还需要为连接器创建 API 密钥（三步流程：`POST /_security/api_key` 记下 `id` 与 `encoded` → `POST _connector/_secret` 存储 `encoded` 值 → `PUT _connector/<connector_id>/_api_key_id` 更新连接器）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 使用

**GitHub 个人访问令牌**：到 GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)，选择 Generate new token，添加备注并选择以下 scopes：`repo`、`user`、`read:org`，然后生成并复制令牌。

**GitHub App**：到 GitHub Settings → Developer settings → GitHub Apps，选择 New GitHub App；添加名称与 Homepage URL，取消 Webhook 下的 `Active`；在 Permissions 中为 Repository permissions 的 `Commit statuses`、`Contents`、`Issues`、`Metadata`、`Pull requests` 以及 Organization permissions 的 `Members` 选择 Read-only；`Where can this GitHub App be installed?` 选 Any account；点击 Create GitHub App；滚动到 Private keys 部分点击 Generate a private key；左上角点击 Install App，选择要安装的组织/个人账户并安装（可全部或选定仓库）。保存 App ID、私钥等信息。

### 兼容性

支持 GitHub 与 GitHub Enterprise。

### 配置

设置连接器需要以下配置字段：

- **Data source** — 在 GitHub Cloud 与 GitHub Server 之间切换。
- **Server URL** — GitHub Server 实例的 URL。（仅 GitHub Server）
- **Authentication method** — 认证 GitHub 实例的方式。在 `Personal access token` 与 `GitHub App` 之间切换。
- **Token** — 用于认证 GitHub 实例的 GitHub 个人访问令牌。仅 `Personal access token` 方式可用。
- **Repository Type** — 在 `Organization` 与 `Other` 之间切换。注意文档级安全（DLS）仅对 `Organization` 仓库可用。
- **Organization Name** — 要获取数据的组织名称。仅在认证方式为 `Personal access token` 且仓库类型为 `Organization` 时可用。
- **App ID** — GitHub App 的 App ID。仅 `GitHub App` 方式可用。
- **App private key** — 为 GitHub App 生成的私钥。仅 `GitHub App` 方式可用。
- **List of repositories** — 从 GitHub 实例获取数据的仓库逗号分隔列表。值为 `*` 时连接器获取配置用户账户中所有仓库的数据。默认 `*`。示例：`elasticsearch`,`elastic/kibana`；`*`。

  **仓库归属**：如果省略「OWNER/REPO」中的「OWNER/」部分，默认为认证用户的名称。示例中同步的 `elasticsearch` 仓库将是 `<OWNER>/elasticsearch`，`kibana` 是 Elastic 名下的仓库。选择 `GitHub App` 作为认证方式时必须提供「OWNER/」部分。此字段可被高级同步规则绕过。
- **Enable SSL** — 为 GitHub 实例启用 SSL。
- **SSL certificate** — GitHub 实例的 SSL 证书内容。
- **Enable document level security** — 启用文档级安全（DLS）的开关。启用后，完整同步会获取每个文档的访问控制列表并存入 `_allow_access_control` 字段。DLS 仅在仓库类型为 `Organization` 时可用。

### 文档与同步

连接器同步以下对象和实体：

- **仓库**
- **Pull Requests**
- **Issues**
- **文件与文件夹**

只摄取以下文件扩展名：`.markdown`、`.md`、`.rst`。

- 大于 10 MB 的文件内容不会被提取。
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效，通过源特定的 DSL JSON 片段定义：

**基于 branch key 配置的分支名索引文档与文件**

```json
[{"repository": "repo_name", "filter": {"branch": "sync-rules-feature"}}]
```

**基于 issue 查询索引 bug 相关文档**

```json
[{"repository": "repo_name", "filter": {"issue": "is:bug"}}]
```

**基于 PR 查询索引开启的 PR**

```json
[{"repository": "repo_name", "filter": {"pr": "is:open"}}]
```

**基于查询与分支名索引文档与文件**

```json
[{"repository": "repo_name", "filter": {"issue": "is:bug", "pr": "is:open", "branch": "sync-rules-feature"}}]
```

给定规则拉取的所有文档都会被索引，无论该文档是否已被先前规则索引。这可能导致文档重复，但日志中显示的已索引文档数会不同。请检查 Elasticsearch 索引获取实际文档数。

**重叠规则的高级示例**

```json
[
  {
    "filter": { "pr": "is:pr is:merged label:auto-backport merged:>=2023-07-20" },
    "repository": "repo_name"
  },
  {
    "filter": { "pr": "is:pr is:merged label:auto-backport merged:>=2023-07-15" },
    "repository": "repo_name"
  }
]
```

选择 `GitHub App` 认证方式时，「OWNER/REPO」参数必须提供「OWNER/」部分。

### 已知问题 / 内容提取

此连接器目前无已知问题。参见内容提取。

## 自管理连接器

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.10.0+**。

### 配置

自管理连接器额外配置字段（snake_case）：

- `data_source` — GitHub Cloud 或 GitHub Server。
- `host` — GitHub Server 实例 URL。（仅 GitHub Server）
- `auth_method` — 认证方式。
- `token` — GitHub 个人访问令牌。
- `repo_type` — `Organization` 或 `Other`。
- `org_name` — 组织名称。
- `app_id` — GitHub App 的 App ID。
- `private_key` — 为 GitHub App 生成的私钥。
- `repositories` — 仓库逗号分隔列表，`*` 表示全部。
- `ssl_enabled` — 是否启用 SSL 验证。默认 `False`。
- `ssl_ca` — SSL 证书内容。
- `use_document_level_security` — 启用文档级安全的开关。
- `retry_count` — 对 GitHub 请求失败后的重试次数。默认 `3`。
- `use_text_extraction_service` — 需要单独部署 Elastic 文本提取服务；要求管道设置禁用文本提取。默认 `False`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: github`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则

与托管连接器部分相同。

### 端到端测试

```sh
$ make ftest NAME=github
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-github.html)
