# Elastic Confluence 连接器参考（Elastic Confluence connector reference）

Confluence 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 **8.9.1** 起可用作 Elastic Cloud 上的**托管连接器**。

Confluence Data Center 支持在 **8.13.0** 中以**技术预览**形式添加，可能会发生变化。其设计和代码不如正式 GA 功能成熟，按「原样」提供，不附带任何保证。技术预览功能不受官方 GA 功能的支持 SLA 约束。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 创建 Confluence 连接器

#### 使用 UI

1. 在 Kibana UI 中，从主菜单进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的**原生** Confluence 连接器。

更多操作参见「Kibana 中的连接器 UI」。

#### 使用 API

用 Create connector API 创建新的原生 Confluence 连接器：

```http
PUT _connector/my-confluence-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Confluence",
  "service_type": "confluence",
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

### 兼容性

- Confluence Cloud 或 Confluence Server/Data Center 版本 **7** 或更高。

### 配置

设置连接器需要以下配置字段：

- **Confluence data source** — 确定 Confluence 平台类型的下拉框：Confluence Cloud、Confluence Server 或 Confluence Data Center。默认 `Confluence Server`。
- **Confluence Data Center username** — Confluence Data Center 账户的用户名。
- **Confluence Data Center password** — 用于 Confluence Data Center 的账户密码。
- **Confluence Server username** — Confluence Server 账户的用户名。
- **Confluence Server password** — 用于 Confluence Server 的账户密码。
- **Confluence Cloud account email** — Confluence Cloud 的账户邮箱。
- **Confluence Cloud API token** — 用于对 Confluence Cloud 认证的 API 令牌。
- **Confluence URL** — 托管 Confluence 的域名。示例：
  - `https://192.158.1.38:8080/`
  - `https://test_user.atlassian.net/`
- **Confluence space keys** — 用于从 Confluence Server 或 Cloud 获取数据的 Space Key 逗号分隔列表。值为 `*` 时连接器获取配置的所有空间的数据。默认 `*`。示例：
  - `EC, TP`
  - `*`
- **Enable indexing labels** — 启用同步页面标签的开关。注意：这会增加对源的网络调用次数，可能降低性能。
- **Enable SSL** — 是否启用 SSL 验证。默认 `False`。
- **SSL certificate** — SSL 证书内容。注意：如果 `ssl_enabled` 为 `False`，此字段的值会被忽略。证书示例：

  ```text
  -----BEGIN CERTIFICATE-----
  MIID+jCCAuKgAwIBAgIGAJJMzlxLMA0GCSqGSIb3DQEBCwUAMHoxCzAJBgNVBAYT
  ...
  7RhLQyWn2u00L7/9Omw=
  -----END CERTIFICATE-----
  ```

- **Enable document level security** — 启用文档级安全（DLS）的开关。启用后，完整同步会获取每个文档的访问控制列表并存入 `_allow_access_control` 字段；访问控制同步会把用户的访问控制列表存入单独索引。

  要在 Jira Administration 中访问用户数据，创建的账户必须被授予 Jira Administration 的产品访问权限。此访问需要管理员从 Atlassian Admin 授予，且授予的访问级别应为 Product Admin。

### 文档与同步

连接器同步以下 Confluence 对象类型：

- **页面**
- **空间**
- **博文**
- **附件**

- 大于 **10 MB** 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 默认不同步权限。必须先启用文档级安全；否则，所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步类型

所有连接器默认支持完整同步。此连接器还支持增量同步。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

此连接器支持用于远程过滤的高级同步规则。这些规则覆盖无法用基本同步规则表达的复杂查询与过滤场景。高级同步规则通过源特定的 DSL JSON 片段定义。

#### 高级同步规则示例

**示例 1**：查询索引特定空间（key 为 **DEV**）中的数据。

```text
[
  {
    "query": "space = DEV"
  }
]
```

**示例 2**：基于创建时间和最后修改时间查询要索引的数据。

```text
[
  {
    "query": "created >= now('-5w')"
  },
  {
    "query": "lastmodified < startOfYear()"
  }
]
```

**示例 3**：只查询索引空间 **SD** 中给定类型的数据。

```text
[
  {
    "query": "type in ('page', 'attachment') AND space.key = 'SD'"
  }
]
```

使用高级同步规则时，Confluence 中最近创建/更新的条目同步可能延迟，因为 CQL 查询使用的搜索端点返回的结果是陈旧的。更多细节参见 Confluence 文档中的相关 issue。

### 内容提取

参见「内容提取」。

### 已知问题

此连接器目前无已知问题。所有连接器的已知问题列表参见「已知问题」。

### 故障排查 / 安全

参见「故障排查」与「安全」。

## 自管理连接器

### 使用 Docker 部署

可以使用 Docker 把 Confluence 连接器部署为自管理连接器：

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
    service_type: confluence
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

自管理连接器额外配置字段：`retry_count`、`concurrent_downloads`、`use_document_level_security`、`use_text_extraction_service`。

### 端到端测试

对 Confluence 连接器执行 E2E 测试：

```sh
$ make ftest NAME=confluence
```

更快测试可加 `DATA_SIZE=small` 标志：

```sh
make ftest NAME=confluence DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-confluence.html)
