# Elastic Google Drive 连接器参考（Elastic Google Drive connector reference）

Google Drive 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.11.0** 起可用作托管连接器。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 连接器认证前提条件

在从 Google Drive 同步任何数据之前，需要创建一个对 Google Drive API 有适当访问权限的服务账户。

登录 Google Cloud Platform 并进入控制台：

1. **创建 Google Cloud 项目。** 给项目命名，修改项目 ID，点击 Create。
2. **启用 Google API。** 需要启用 Drive API。
3. **创建服务账户。** 在 APIs & Services 部分点击 Credentials → Create credentials 创建服务账户。服务账户至少需要以下 scope：
   - `https://www.googleapis.com/auth/drive.readonly`
4. **创建密钥文件。** 在 IAM and Admin > Service accounts 页面点击服务账户邮箱 → Keys 标签 → Add key → Create new key，选择 JSON 并创建。会下载包含服务账户凭据的 JSON 文件。
5. **[可选] 共享 Google Drive 文件夹。** 如果使用全域委派同步数据可跳过此步。在 Google Drive 中右键文件夹或共享盘，选择 Share，把第 3 步创建的服务账户邮箱添加为查看者。

授予服务账户访问特定文件夹或共享盘时，权限会扩展到该文件夹/共享盘内的所有子项。

## 全域委派的额外认证前提条件

启用「使用全域委派同步数据」或「启用文档级安全」配置选项时需要此步骤。

1. **启用 Google API**：需要启用 Admin SDK API 和 Drive API。
2. **Google Workspace 全域委派授权**：服务账户需要由域的超级管理员授权。需要授予以下 OAuth Scopes：
   - `https://www.googleapis.com/auth/admin.directory.group.readonly`
   - `https://www.googleapis.com/auth/admin.directory.user.readonly`
   - `https://www.googleapis.com/auth/drive.readonly`
   - `https://www.googleapis.com/auth/drive.metadata.readonly`

   此步骤允许连接器访问 Google Workspace 组织中的用户数据及其组成员关系，以及访问 Google Workspace 成员关联的共享盘中的 Google Drive 数据。

### 配置

设置连接器需要以下配置字段：

- **Google Drive service account JSON** — 从 GCP 生成的服务账户凭据（JSON 字符串）。
- **Enable document level security** — 启用文档级安全（DLS）的开关。Google Drive 连接器支持 DLS。启用后：完整同步获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。
- **Google Workspace admin email** — Workspace 管理员邮箱。启用 DLS 或全域委派数据同步必需。

### 文档与同步

连接器会获取服务账户有权限访问的所有文件和文件夹，并尝试提取 Google Suite 文档（Google Docs、Sheets、Slides）和常规文件的内容。

- 大于 10 MB 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 默认不同步权限。必须先启用 DLS。

### 同步类型 / 同步规则

所有连接器默认支持完整同步，此连接器还支持增量同步。基本同步规则默认可用；**当前版本此连接器不支持高级同步规则**（过滤由摄取管道控制）。

### 文档级安全

DLS 支持基于用户权限限制文档访问。如何启用参见本页配置；构建搜索应用时的摄取方法参见「搜索应用中的 DLS」。

### 已知问题 / 故障排查 / 安全 / 内容提取

此连接器目前无已知问题。参见通用页「故障排查」「安全」「内容提取」。

## 自管理连接器参考

可用性与认证前提与托管连接器相同。自管理连接器额外配置字段：

- **service_account_credentials** — 服务账户凭据（JSON 字符串）。
- **use_domain_wide_delegation_for_sync** — 使用全域委派自动同步 Workspace 中所有共享盘和个人盘的内容，无需手动与共享服务账户，但可能增加同步时间。禁用时只同步手动共享给服务账户的条目与文件夹。
- **google_workspace_admin_email_for_data_sync** — 启用全域委派数据同步时必需。用于共享盘的发现与同步，只同步该用户有权限访问的共享盘。
- **google_workspace_email_for_shared_drives_sync** — 启用全域委派数据同步时必需。提供用于共享盘发现与同步的 Workspace 用户邮箱。
- **use_document_level_security** — DLS 开关。
- **google_workspace_admin_email** — Workspace 管理员邮箱（DLS 或全域委派必需）。
- **max_concurrency** — 对 Google Drive API 的最大并发 HTTP 请求数。增大可提高数据获取速度，但可能对系统资源和网络带宽提出更高要求。
- **use_text_extraction_service** — 需要单独部署 Elastic 文本提取服务；要求管道设置禁用文本提取。默认 `False`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: google_drive`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则 / 文档级安全

与托管连接器部分相同。

### 端到端测试

```sh
make ftest NAME=google_drive
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-google-drive.html)
