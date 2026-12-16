# Elastic SharePoint Online 连接器参考（Elastic SharePoint Online connector reference）

OneDrive 风格的 SharePoint Online 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.9.0** 起可用作托管连接器。此连接器需要订阅。

### SharePoint 前提条件

#### 创建 SharePoint OAuth 应用

配置连接器前必须在 SharePoint Online 平台创建 OAuth 应用。连接器将以注册的 OAuth 应用/客户端身份对 SharePoint 认证，过程中收集的 client ID、tenant ID 与 client secret 将用于 Kibana 配置步骤：

- 登录 https://portal.azure.com/ 点击 Azure Active Directory。
- 找到 App registrations，点击 New Registration。
- 给应用命名（如 "Search"），暂时留空 Redirect URIs，注册应用。
- 记下 Application (client) ID 与 Directory (tenant) ID。
- 创建证书和私钥，例如运行 `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout azure_app.key -out azure_app.crt`，妥善保存。
- 在 Client credentials: Certificates & Secrets 中找到 Certificates，选择 Upload certificate，上传 azure_app.crt。
- 设置 OAuth 应用将向 Azure 门户服务账户请求的权限（API Permissions → Add Permission），添加应用程序权限直到列表如下：
  - **Graph API**：Sites.Selected、Files.Read.All、Group.Read.All、User.Read.All
  - **Sharepoint**：Sites.Selected

  如果「站点逗号分隔列表」配置为 `*` 或启用了 Enumerate all sites 开关，连接器需要 Sites.Read.All 权限。
- 用权限页面的 Grant Admin Consent 链接授予管理员同意。
- 保存 Azure 平台的租户名（即域名）。

连接器需要应用程序权限，不支持委派权限（scopes）。

连接器尽可能使用 Graph API（稳定 v1.0 API）从 SharePoint Online 获取数据；当实体无法通过 Graph API 获取时，回退到 SharePoint REST API。

#### SharePoint 权限

微软正在停用 Azure Access Control Service（ACS），影响权限配置：

- 2024 年 11 月 1 日之后创建的租户：需要证书认证。
- 2024 年 11 月 1 日之前创建的租户：基于密钥的认证必须在 2026 年 4 月 2 日前迁移到证书认证。

**证书认证**：除创建并上传证书到 OAuth 应用外无需额外设置。

**密钥认证**：仅适用于 2024 年 11 月 1 日之前创建的租户，2026 年 4 月 2 日起完全停用。

相关设置参考：

- 把 DisableCustomAppAuthentication 设为 false：用 PowerShell 连接 SharePoint 运行 `set-spotenant -DisableCustomAppAuthentication $false`
- 为 SharePoint Online 中的租户分配完全权限：浏览器访问 `https://<office_365_admin_tenant_URL>/_layouts/15/appinv.aspx`，在 App ID 框输入应用 ID 并点击 Lookup；App Domain 框输入 `<tenant_name>.onmicrosoft.com`；在 App's Permission Request XML 框输入：

```xml
<AppPermissionRequests AllowAppOnlyPolicy="true">
<AppPermissionRequest Scope="http://sharepoint/content/tenant" Right="FullControl" />
<AppPermissionRequest Scope="http://sharepoint/social/tenant" Right="Read" />
</AppPermissionRequests>
```

#### 授予 Sites.Selected 权限

在 Azure Active Directory 门户配置 Sites.Selected 权限，实现对特定 SharePoint 站点的精确访问控制：

1. 登录 Azure Active Directory 门户。
2. 进入 App registrations，找到为连接器创建的应用。
3. 在 API permissions 下点击 Add permission。
4. 选择 Microsoft Graph > Application permissions，添加 Sites.Selected。
5. 点击 Grant admin consent 批准权限。

使用 Sites.Selected 为特定 SharePoint 站点分配访问权限：

1. 用 Microsoft Graph Explorer 或 PowerShell 授予访问。
2. 用以下 Graph API 查询获取站点 ID：`GET https://graph.microsoft.com/v1.0/sites?select=webUrl,Title,Id&$search="<站点名>*"`
3. 用站点 ID 分配读或写权限：

```
POST https://graph.microsoft.com/v1.0/sites/<siteId>/permissions
{
    "roles": ["read"], // 或 "write"
    "grantedToIdentities": [
        {
            "application": {
                "id": "<App_Client_ID>",
                "displayName": "<App_Display_Name>"
            }
        }
    ]
}
```

使用「站点逗号分隔列表」时，指定的站点必须与在 SharePoint 中授予 Sites.Selected 权限的站点一致。该字段为 `*` 或启用 Enumerate all sites 开关时，连接器将尝试访问所有站点，需要更广泛的权限（Sites.Selected 不支持）。

**Graph API 权限说明**：微软建议所有 SharePoint Online 操作使用 Graph API（文档完善、数据获取更高效、避免限流）。各权限用途：Sites.Selected 获取站点及元数据；Files.Read.All 获取站点驱动器及其中文件；Groups.Read.All 获取文档级权限所需的组；User.Read.All 获取文档级权限所需的用户信息。由于 Graph API 的设计，这些权限是「全有或全无」的。

### 兼容性

兼容 SharePoint Online。

### 配置

- **Tenant ID** — 托管 SharePoint Online 实例的 Azure 账户租户 ID。
- **Tenant Name** — 托管 SharePoint Online 实例的 Azure 账户租户名。
- **Client ID** — 用于认证 SharePoint Online 的 client id。
- **Authentication Method** — 连接 SharePoint Online 与 REST API 的认证方式。`secret` 已弃用，推荐 `certificate`。
- **Secret value** — 选择 secret 认证方式时的密钥值。
- **Content of certificate file** / **Content of private key file** — 选择 certificate 认证方式时的证书与私钥文件内容。
- **Comma-separated list of sites** — 要从 SharePoint 获取的站点集合名称或路径列表。枚举所有站点时为站点名称；`*` 表示所有可用站点。不枚举所有站点时为站点路径（URL 中 `/sites/` 之后的部分）。示例：`collection1`；`collection1,sub-collection`；`*`
- **Enumerate all sites?** — 启用时从 API 批量获取所有站点的完整列表并按配置的站点名过滤；禁用时逐个从 API 获取配置列表中的每个站点路径。禁用时 `*` 不是有效配置。同步大量站点（超过总数/200）时启用最有利；少量站点时禁用可提升性能。
- **Fetch sub-sites of configured sites?** — 是否自动获取配置站点的子站点。仅在不枚举所有站点时可用。
- **Enable document level security** — 启用文档级安全（DLS）的开关。启用后完整与增量同步会获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。

  启用后提供以下细粒度权限开关：Fetch drive item permissions（获取驱动器项权限）、Fetch unique page permissions（获取页面唯一权限，禁用时页面继承父站点权限）、Fetch unique list permissions（列表同理）、Fetch unique list item permissions（列表项同理）。留空时这些开关默认 `true`。注意这些设置可能增加同步时间。

### 文档与同步

连接器同步以下 SharePoint 对象类型：

- 站点（及子站点）
- 列表
- 列表项及附件内容
- 文档库及附件内容（含网页）

- 大于 10 MB 的文件内容不会被提取。
- 默认不同步权限。启用文档级安全（DLS）以同步权限。

**使 SharePoint 站点页面的 Web Part 内容可搜索**：如果站点页面使用 Web Parts 并希望内容可搜索，建议把所有需要搜索的 Web Parts 的 isHtmlString 设为 True（参见官方文档）。

### 限制

- 连接器目前不同步 Teams 关联站点的内容。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效，通过源特定的 DSL JSON 片段定义，可以避免提取和同步可能已不再与搜索相关的旧数据。

示例：

```json
{
	"skipExtractingDriveItemsOlderThan": 60
}
```

此规则不提取 60 天及以上未修改的任何驱动器项（文档库中的文件）的内容。

**增量同步下同步规则的限制**：在已索引 SharePoint Online 内容之后更改同步规则，使用增量同步时可能带来意外结果。增量同步确保来自第三方系统的更新，但不会修改索引中的现有文档。为避免这些问题，更改同步规则（基本或高级）后运行完整同步。

原文给出三个示例场景：完整同步后添加限制性基本同步规则（增量同步不会删除被规则排除的文件，需完整同步才能更新索引）；完整同步后移除限制性规则（增量同步不会包含先前被规则忽略的条目，需完整同步）；高级同步规则的边界情况（文档随时间老化跨越规则阈值后不会被增量同步修正，需要手动清理索引——可用 update_by_query 把 180 天前的 drive_item 文档 body 清空的示例，见原文）。

### 已知问题

- **因 SharePoint 文件和文件夹限制导致文档同步失败**：
  - **同步大量文件**：连接器无法从包含超过 5000 个文件的文件夹下载文件（List View Threshold 默认 5000）。变通方法：减小批处理大小。
  - **同步大文件**：SharePoint 有文件大小限制但可配置。变通方法：提高文件大小限制。
  - **增量同步期间已删除文档计数器不更新**：启用 Enumerate All Sites? 配置时增量同步可能不符合预期，增量同步之间删除的驱动器项文档可能不会被检测为已删除。变通方法：禁用 Enumerate All Sites? 并为所有所需站点配置完整站点路径。

## 自管理连接器参考

配置字段（snake_case）：`tenant_id`、`tenant_name`、`client_id`、`auth_method`（secret 已弃用推荐 certificate）、`secret_value`、`certificate`、`private_key`、`site_collections`、`enumerate_all_sites`、`fetch_subsites`、`use_text_extraction_service`（默认 False）、`use_document_level_security`（含四个细粒度权限开关，默认 true）。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: sharepoint_online`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 端到端测试

```sh
$ make ftest NAME=sharepoint_online
```

更快测试可加 `DATA_SIZE=small` 标志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-sharepoint-online.html)
