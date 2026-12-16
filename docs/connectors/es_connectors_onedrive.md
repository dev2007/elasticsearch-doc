# Elastic OneDrive 连接器参考（Elastic OneDrive connector reference）

OneDrive 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.11.0** 起可用作托管连接器。

### 创建 OneDrive 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-onedrive-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from OneDrive",
  "service_type": "onedrive",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 连接 OneDrive

需要创建一个能访问资源的 Azure Active Directory 应用和服务主体：

1. 登录 Azure 门户，进入 Azure Active Directory 服务。
2. 从左侧菜单选择 App registrations。
3. 点击 New registration 注册新应用，提供名称并可选受支持的账户类型（单租户/多租户）。
4. 注册完成后会重定向到应用概览页，记下 Application (client) ID 值。
5. 滚动到 API permissions 部分点击 Add a permission，在 Request API permissions 面板选择 Microsoft Graph。
6. 选择应用程序权限并在 Application 标签下选择：`User.Read.All`、`File.Read.All`。
7. 点击 Add permissions 添加权限，然后点击 Grant admin consent 授予所需权限。此步骤需要管理员权限——非管理员需请求管理员在其 Azure 门户中授予同意。
8. 点击 Certificates & Secrets 标签，进入 Client Secrets，生成新的客户端密钥并记下 Value 列中的字符串。

### 配置

设置连接器需要以下配置字段：

- **Azure application Client ID** — Azure 应用的唯一标识符，在应用概览页。示例：`ab123453-12a2-100a-1123-93fd09d67394`
- **Azure application Client Secret** — 应用请求令牌时用于证明身份的字符串值，在 Azure 应用菜单的 Certificates & Secrets 标签下。示例：`eyav1~12aBadIg6SL-STDfg102eBfCGkbKBq_Ddyu`
- **Azure application Tenant ID** — Azure Active Directory 实例的唯一标识符。示例：`123a1b23-12a3-45b6-7c8d-fc931cfb448d`
- **Enable document level security** — 启用文档级安全的开关。启用后：完整同步获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。启用 DLS 会导致显著的性能下降（API 调用受速率限制）。

### 文档与同步

连接器同步以下对象和实体：

- **文件**（文件名、路径、大小、内容等元数据）
- **文件夹**

- 大于 10 MB 的文件内容不会被提取。
- 默认不同步权限。必须先启用 DLS。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 文档级安全

DLS 支持基于用户权限限制文档访问，此功能对 OneDrive 连接器默认可用。如何启用参见配置部分。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则支持远程过滤，需要完整同步才能生效。示例：

**示例 1** — 跳过索引 .xlsx 和 .docx 扩展名的文件，索引其余所有文件和文件夹：

```json
[
  { "skipFilesWithExtensions": [".xlsx", ".docx"] }
]
```

**示例 2** — 只索引 user1-domain@onmicrosoft.com 与 user2-domain@onmicrosoft.com 拥有的文件和文件夹，排除 .py 文件：

```json
[
  {
    "owners": ["user1-domain@onmicrosoft.com", "user2-domain@onmicrosoft.com"],
    "skipFilesWithExtensions": [".py"]
  }
]
```

**示例 3** — 只索引根文件夹内的文件和文件夹，排除 .md 文件：

```json
[
  {
    "skipFilesWithExtensions": [".md"],
    "parentPathPattern": "/drive/root:"
  }
]
```

**示例 4** — 索引 root 下 hello 目录中任意文件夹的子文件夹 abc 内直接所属的、由 user1 与 user3 拥有的文件和文件夹，排除 .pdf 与 .py：

```json
[
  {
    "owners": ["user1-domain@onmicrosoft.com", "user3-domain@onmicrosoft.com"],
    "skipFilesWithExtensions": [".pdf", ".py"],
    "parentPathPattern": "/drive/root:/hello/**/abc"
  }
]
```

**示例 5** — 两条规则：第一条索引 user1 与 user2 拥有的所有文件和文件夹；第二条为所有其他用户索引文件但跳过 .py。

**示例 6** — 两条规则：第一条索引 user1 与 user2 拥有的所有文件（排除 .md）；第二条递归索引 abc 文件夹内的文件和文件夹（`parentPathPattern: "/drive/root:/abc/**"`）。

### 已知问题

- **启用文档级安全影响性能**（API 调用受速率限制）。

## 自管理连接器参考

可用性（兼容 Elastic 8.10.0+）、连接 OneDrive 步骤与托管连接器相同。

### 配置

自管理连接器配置字段（snake_case）：

- **client_id** — Azure 应用 Client ID。
- **client_secret** — Azure 应用 Client Secret。
- **tenant_id** — Azure AD 租户 ID。
- **retry_count** — 对 OneDrive 请求失败后的重试次数。默认 `3`。
- **use_document_level_security** — DLS 开关（含性能警告）。
- **use_text_extraction_service** — 需要单独部署 Elastic 文本提取服务；要求摄取管道设置禁用文本提取。默认 `False`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: onedrive`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 文档级安全 / 同步规则 / 已知问题

与托管连接器部分相同。

### 端到端测试

```sh
$ make ftest NAME=onedrive
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-onedrive.html)
