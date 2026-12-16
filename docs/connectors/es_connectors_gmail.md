# Elastic Gmail 连接器参考（Elastic Gmail connector reference）

Elastic Gmail 连接器是 GMail 的连接器。

此连接器使用 Elastic 连接器框架以 Python 编写。查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器在 Elastic Cloud 中可用作托管连接器（托管服务），兼容 Elastic 版本 **8.13.0+**。

使用此连接器需满足所有托管连接器要求。

### 创建 Gmail 连接器

#### 使用 UI

1. 在 Kibana UI 中进入 **Search → Connectors** 页面。
2. 选择 **New Native Connector** 按钮。
3. 选择 **Gmail** 连接器。

#### 使用 API

用 Create connector API 创建新的原生 Gmail 连接器：

```http
PUT _connector/my-gmail-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Gmail",
  "service_type": "gmail",
  "is_native": true
}
```

还需要为连接器创建 API 密钥（三步流程：`POST /_security/api_key` 记下 `id` 与 `encoded` → `POST _connector/_secret` 存储 `encoded` 值 → `PUT _connector/<connector_id>/_api_key_id` 更新连接器）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 连接器认证前提条件

在从 GMail 同步任何数据之前，需要创建一个服务账户，并对 GMail 与 Google Directory API（Google Admin SDK API 的一部分）有适当访问权限。还需要启用全域委派以模拟你要获取消息的用户。

登录 Google Cloud Platform 并进入控制台：

1. **创建 Google Cloud 项目。** 给项目命名，修改项目 ID，点击 **Create**。
2. **启用 Google API。** 从左侧菜单选择 APIs & Services，点击 Enable APIs and Services。需要启用 `GMail API` 和 `Google Admin SDK API`。
3. **创建服务账户。** 在 APIs & Services 部分点击 Credentials，点击 Create credentials 创建服务账户。为服务账户命名并指定服务账户 ID（类似邮箱地址，用于标识服务账户）。点击 **Done** 完成创建。

   服务账户至少需要以下 scope 的访问权限：
   - `https://www.googleapis.com/auth/gmail.readonly`

4. **创建密钥文件。**
   - 在 Cloud Console 中进入 `IAM and Admin` > `Service accounts` 页面。
   - 点击要为其创建密钥的服务账户邮箱地址。
   - 点击 **Keys** 标签，点击 **Add key** 下拉菜单，选择 **Create new key**。
   - 选择 **JSON** 作为密钥类型并点击 **Create**。会下载包含服务账户凭据的 JSON 文件。

5. **Google Workspace 全域委派授权。**

   要访问 Google Workspace 域上的用户数据（如消息），创建的服务账户需要由域的超级管理员授予权限。可按官方文档执行 Google Workspace 全域委派授权。

   需要授予服务账户以下 OAuth Scopes：
   - `https://www.googleapis.com/auth/admin.directory.user.readonly`

   此步骤允许连接器访问 Google Workspace 组织中的用户数据及其组成员关系。

### 配置

设置连接器需要以下配置字段：

- **GMail service account JSON** — 从 Google Cloud Platform 生成的服务账户凭据（JSON 字符串）。
- **Google Workspace admin email** — Google Workspace 管理员邮箱。启用文档级安全（DLS）必需。具有委派权限的服务账户可以模拟有权限访问 Google Workspace 用户数据及其组成员关系的管理员用户。
- **Google customer ID** — Google 客户 ID。获取消息与启用文档级安全（DLS）必需。到 Google Workspace Admin Console → Account，复制 Customer Id 下的值。
- **Include spam and trash emails** — 获取垃圾邮件和回收站邮件的开关。同样适用于文档级安全（DLS）。
- **Enable document level security** — 启用文档级安全（DLS）的开关。GMail 连接器支持 DLS。启用后：
  - 完整同步会获取每个文档的访问控制列表并存入 `_allow_access_control` 字段。
  - 访问控制同步会把用户的访问控制列表存入单独索引。

### 文档与同步

连接器会获取服务账户有权限访问的所有用户的全部消息。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

此连接器支持高级同步规则。连接器在 `messages` 字段下支持 GMail 高级搜索语法。

例如：

```json
{
  "messages": [
    "before:2021/10/10",
    "from:amy"
  ]
}
```

### 文档级安全

文档级安全（DLS）支持基于用户权限限制对文档的访问。如何为此连接器启用 DLS 参见本页配置部分。

构建搜索应用时如何从启用了 DLS 的连接器摄取数据，参见「搜索应用中的 DLS」。

### 已知问题

此连接器目前无已知问题。

### 故障排查 / 安全

参见「故障排查」与「安全」。

## 自管理连接器参考

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.10.0+**。

创建连接器（UI/API）与认证前提条件与托管连接器相同（API 调用不带 `is_native: true`）。

### 配置

自管理连接器配置字段与托管连接器相同：

- **GMail service account JSON** — 服务账户凭据（JSON 字符串）。
- **Google Workspace admin email** — 管理员邮箱（DLS 必需）。
- **Google customer id** — Google 客户 ID（获取消息与 DLS 必需）。
- **Include spam and trash emails** — 垃圾邮件与回收站邮件开关。
- **Enable document level security** — DLS 开关。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: gmail`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则 / DLS / 已知问题

与托管连接器部分相同（完整同步 + 增量同步；`messages` 字段下的 GMail 高级搜索语法高级同步规则；无已知问题）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-gmail.html)
