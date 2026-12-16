# Elastic Azure Blob Storage 连接器参考（Elastic Azure Blob Storage connector reference）

Elastic Azure Blob Storage 连接器是 Azure Blob Storage 的连接器。

此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## 选择连接器参考

你使用的是 Elastic Cloud 上的托管连接器还是自管理连接器？根据部署方法展开相应文档。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 **8.9.1** 起可用作 Elastic Cloud 上的**托管连接器**。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 兼容性

此连接器未针对 Azure Government 测试，因此无法保证其与 Azure Government 端点配合使用。Azure Government 与全球 Azure 的对比参见微软官方文档。

### 创建 Azure Blob Storage 连接器

#### 使用 UI

1. 在 Kibana UI 中，从主菜单进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的**原生** Azure Blob Storage 连接器。

更多操作参见「Kibana 中的连接器 UI」。

#### 使用 API

用 Create connector API 创建新的原生 Azure Blob Storage 连接器：

```http
PUT _connector/my-azure_blob_storage-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Azure Blob Storage",
  "service_type": "azure_blob_storage",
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

所有可用 Connector API 的详情参见 Elasticsearch API 文档。

### 配置

设置连接器需要以下配置字段：

- **Account name（账户名）** — Azure Blob Storage 账户名。
- **Account key（账户密钥）** — Azure Blob Storage 账户的账户密钥。
- **Blob endpoint（Blob 端点）** — Blob 服务的端点。
- **Containers（容器）** — 要索引的容器列表。`*` 表示索引所有容器。

### 文档与同步

连接器会获取容器中的所有可用数据。

- 大于 **10 MB** 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持**增量同步**。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。目前过滤通过摄取管道控制。

### 内容提取

参见「内容提取」。

### 已知问题

此连接器存在以下已知问题：

- **lease 数据与 tier 字段未在 Elasticsearch 索引中更新**

  原因是 blob 时间戳未更新。参见 GitHub issue。

### 故障排查 / 安全

参见「故障排查」与「安全」。

## 自管理连接器

### 可用性与前提条件

此连接器可用作**自管理连接器**，兼容 Elastic 版本 **8.6.0+**。

使用此连接器需满足所有自管理连接器要求。

### 兼容性

同上：未针对 Azure Government 测试，不保证与 Azure Government 端点配合使用。

### 创建 Azure Blob Storage 连接器

使用 UI/API 创建自管理连接器的流程与托管连接器相同（Create connector API 不带 `is_native: true`），API 密钥创建流程一致，但更新 `config.yml` 文件时使用 API 密钥的 `encoded` 值。

### 配置

使用自管理连接器工作流时，初始字段使用连接器源码中 `get_default_configuration` 函数定义的默认配置。这些字段会在 Kibana UI 中以各自标签渲染，连接后可在 Kibana 中更新。

设置连接器需要以下配置字段：

- **account_name** — Azure Blob Storage 账户名。
- **account_key** — Azure Blob Storage 账户的账户密钥。
- **blob_endpoint** — Blob 服务的端点。
- **containers** — 要索引的容器列表。`*` 表示索引所有容器。
- **retry_count** — 调用失败后的重试次数。默认 `3`。
- **concurrent_downloads** — 获取内容的并发下载数。默认 `100`。
- **use_text_extraction_service** — 需要单独部署 Elastic 文本提取服务；要求摄取管道设置禁用文本提取。默认 `False`。

### 使用 Docker 部署

**第 1 步：下载示例配置文件**

```sh
curl https://raw.githubusercontent.com/elastic/connectors/main/config.yml.example --output ~/connectors-config/config.yml
```

**第 2 步：更新自管理连接器的配置文件**

更新以下设置以匹配环境：`elasticsearch.host`、`elasticsearch.api_key`、`connectors`。

对接 Docker 化的 Elasticsearch 和 Kibana 时，配置文件如下：

```yaml
# 连接云部署时应编辑 host 值
elasticsearch.host: http://host.docker.internal:9200
elasticsearch.api_key: <ELASTICSEARCH_API_KEY>

connectors:
  -
    connector_id: <CONNECTOR_ID_FROM_KIBANA>
    service_type: azure_blob_storage
    api_key: <CONNECTOR_API_KEY_FROM_KIBANA> # 可选。未提供时连接器使用 elasticsearch.api_key
```

推荐使用 `elasticsearch.api_key` 认证；也可以用 `elasticsearch.username` 和 `elasticsearch.password`。

**第 3 步：运行 Docker 镜像**

```sh
docker run \
-v ~/connectors-config:/config \
--network "elastic" \
--tty \
--rm \
docker.elastic.co/enterprise-search/elastic-connectors:8.18.8 \
/app/bin/elastic-ingest \
-c /config/config.yml
```

更多详情参见 elastic/connectors 仓库中的 `DOCKER.md`。还有使用 Docker Compose 的自管理快速入门选项。

### 文档与同步 / 同步类型 / 同步规则 / 内容提取

与托管连接器部分相同：同步容器中所有可用数据；大于 10 MB 的文件默认不提取（可用本地提取服务处理）；不同步权限；支持完整同步与增量同步；基本同步规则默认可用，不支持高级同步规则。

### 端到端测试

对 Azure Blob Storage 连接器执行 E2E 测试：

```sh
$ make ftest NAME=azure_blob_storage
```

更快测试可加 `DATA_SIZE=small` 标志：

```sh
make ftest NAME=azure_blob_storage DATA_SIZE=small
```

### 已知问题

同托管连接器部分：lease 数据与 tier 字段未在 Elasticsearch 索引中更新（blob 时间戳未更新所致）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-azure-blob.html)
