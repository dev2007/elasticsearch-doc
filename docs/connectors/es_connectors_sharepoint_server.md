# Elastic SharePoint Server 连接器参考（Elastic SharePoint Server connector reference）

Elastic SharePoint Server 连接器是 Microsoft SharePoint Server 的连接器。此连接器使用开源 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

> 寻找 SharePoint Online 连接器？参见「SharePoint Online 参考」。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic **8.15.0** 起可用作托管服务。使用此连接器需满足所有托管连接器要求。

此连接器处于 **beta** 阶段，可能会发生变化。Beta 功能不受正式发布（GA）功能的支持 SLA 约束。Elastic 计划在未来版本中把该功能提升为 GA。

### 创建 SharePoint Server 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-sharepoint_server-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from SharePoint Server",
  "service_type": "sharepoint_server",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同（`POST /_security/api_key` → `POST _connector/_secret` → `PUT /_connector/<connector_id>/_api_key_id`）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 兼容性

以下 SharePoint Server 版本兼容：

- SharePoint 2013
- SharePoint 2016
- SharePoint 2019

### 配置

设置连接器需要以下配置字段：

- **authentication** — 认证模式，`Basic` 或 `NTLM`。
- **username** — SharePoint Server 实例账户的用户名。
- **password** — 账户密码。
- **host_url** — 托管 SharePoint Server 实例的服务器主机 URL。示例：`https://192.158.1.38:8080`、`https://<tenant_name>.sharepoint.com`
- **site_collections** — 要从 SharePoint Server 获取的站点集合逗号分隔列表。示例：`collection1`；`collection1, collection2`
- **ssl_enabled** — 是否启用 SSL 验证。默认 `False`。
- **ssl_ca** — SharePoint Server 所需的 SSL 证书内容。`ssl_enabled` 为 `False` 时留空。
- **retry_count** — 对 SharePoint Server 实例请求失败后的重试次数。默认 `3`。
- **use_document_level_security** — 启用文档级安全（DLS）的开关。启用后，完整同步会获取每个文档的 ACL 存入 `_allow_access_control` 字段；访问控制同步把用户的 ACL 存入单独索引。

  启用后提供以下细粒度权限开关：
  - **Fetch unique list permissions**（获取列表唯一权限）：禁用时列表继承父站点权限。
  - **Fetch unique list item permissions**（获取列表项唯一权限）：禁用时列表项继承父站点权限。

  留空时这些开关默认 `true`。注意这些设置可能增加同步时间。

### 文档与同步

连接器同步以下 SharePoint 对象类型：

- 站点与子站点
- 列表
- 列表项及附件内容
- 文档库及附件内容（含网页）

注意：

- 大于 10 MB 的文件内容默认不会被提取。使用自管理本地提取服务处理更大的二进制文件。
- 默认不同步权限。启用文档级安全（DLS）以同步权限。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 文档级安全

DLS 支持基于用户权限限制文档访问。如何启用参见本页配置；构建搜索应用时的摄取方法参见「搜索应用中的 DLS」。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。目前过滤由摄取管道控制。

### 内容提取 / 已知问题 / 故障排查 / 安全

参见「内容提取」。此连接器目前无已知问题。参见「故障排查」与「安全」。

## 自管理连接器参考

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.9.0+**。此连接器处于 beta 阶段。

### 配置

自管理连接器配置字段与托管连接器相同（snake_case）：`authentication`、`username`、`password`、`host_url`、`site_collections`、`ssl_enabled`、`ssl_ca`、`retry_count`、`use_document_level_security`（含两个细粒度权限开关）。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: sharepoint_server`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 文档级安全 / 同步规则 / 内容提取

与托管连接器部分相同。注意：自管理连接器支持增量同步，但该功能当前默认禁用——启用方法参见相关文档。

### 端到端测试

```shell
$ make ftest NAME=sharepoint_server
```

更快测试可加 `DATA_SIZE=small` 标志：

```shell
make ftest NAME=sharepoint_server DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-sharepoint.html)
