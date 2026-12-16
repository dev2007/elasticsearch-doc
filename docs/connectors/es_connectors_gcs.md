# Elastic Google Cloud Storage 连接器参考（Elastic Google Cloud Storage connector reference）

Elastic Google Cloud Storage 连接器是 Google Cloud Storage 数据源的连接器。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 **8.12.0** 起在 Elastic Cloud 中原生可用。要在 Elastic Cloud 中使用此连接器，需满足所有托管连接器要求。

### 使用

Google Cloud Storage 服务账户必须具有（至少）以下 scopes 和角色：

- `resourcemanager.projects.get`
- `serviceusage.services.use`
- `storage.buckets.list`
- `storage.objects.list`
- `storage.objects.get`

Google Cloud Storage 服务账户凭据存储在 JSON 文件中。

### 配置

设置连接器需要以下配置字段：

- **Buckets** — 要索引的存储桶列表。`*` 表示索引所有存储桶。
- **Google Cloud service account JSON** — 从 Google Cloud Storage 生成的服务账户凭据（JSON 字符串）。

### 文档与同步

连接器会获取服务账户有权限访问的所有存储桶和路径。

Owner 字段不会被获取，因为 read_only scope 不允许连接器获取 IAM 信息。

- 大于 10 MB 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。目前过滤由摄取管道控制。

### 内容提取

参见「内容提取」。

### 已知问题

此连接器目前无已知问题。

### 故障排查 / 安全 / 框架与源码

参见「故障排查」与「安全」。此连接器使用 Elastic 连接器框架构建，源代码（8.18 分支）在 GitHub 仓库中提供。

## 自管理连接器参考

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.6.0+**。

### 使用

服务账户的 scopes 与角色要求与托管连接器相同（见上）。

### 配置

自管理连接器配置字段：

- **buckets** — 要索引的存储桶列表。`*` 表示索引所有存储桶。
- **service_account_credentials** — 从 Google Cloud Storage 生成的服务账户凭据（JSON 字符串）。
- **retry_count** — 对 Google Cloud Storage 调用失败后的重试次数。默认 `3`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: google_cloud_storage`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步类型 / 同步规则 / 内容提取 / 已知问题

与托管连接器部分相同。

### 端到端测试

```sh
$ make ftest NAME=google_cloud_storage
```

更快测试可加 `DATA_SIZE=small` 标志：

```sh
make ftest NAME=google_cloud_storage DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-google-cloud.html)
