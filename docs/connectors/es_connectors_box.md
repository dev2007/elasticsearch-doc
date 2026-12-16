# Elastic Box 连接器参考（Elastic Box connector reference）

Box 连接器使用 [Elastic 连接器框架](https://github.com/elastic/connectors/tree/8.18) 以 Python 编写。

查看该连接器的[源代码](https://github.com/elastic/connectors/tree/8.18/connectors/sources/box.py)（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic **8.14.0** 起可用作**托管连接器**。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

此连接器处于**技术预览**阶段，可能会发生变化。其设计和代码不如正式 GA 功能成熟，按「原样」提供，不附带任何保证。技术预览功能不受官方 GA 功能的支持 SLA 约束。

### 创建 Box 连接器

#### 使用 UI

创建新的 Box 连接器：

1. 在 Kibana UI 中，从主菜单进入 **Search → Content → Connectors** 页面，或使用全局搜索字段。
2. 按说明创建新的原生 **Box** 连接器。

更多操作参见「Kibana 中的连接器 UI」。

#### 使用 API

可以用 Elasticsearch 的 Create connector API 创建新的原生 Box 连接器：

```http
PUT _connector/my-box-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Box",
  "service_type": "box",
  "is_native": true
}
```

还需要为连接器**创建 API 密钥**。

用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限才能以编程方式生成 API 密钥。

为连接器创建 API 密钥：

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
PUT _connector/<connector_id>/_api_key_id
{
  "api_key_id": "API key_id",
  "api_key_secret_id": "secret_id"
}
```

所有可用 Connector API 的详情参见 Elasticsearch API 文档。

## Box API 授权

### Box 免费账户

**创建 Box 用户认证（OAuth 2.0）自定义应用**

需要在 Box 开发者控制台创建 OAuth 应用：

1. 在 Box 开发者控制台注册新应用，选择「自定义应用」和「用户认证（OAuth 2.0）」。
2. 在 **Redirect URIs** 中添加你可访问的网页 URL。
3. 在 Application Scopes 中勾选「Write all files and folders stored in Box」。
4. 应用创建后，配置页可获取 **Client ID** 与 **Client secret**，妥善保存。

**生成刷新令牌**

1. 访问以下 URL，把 `<CLIENT_ID>` 替换为之前保存的 Client ID：
   `https://account.box.com/api/oauth2/authorize?response_type=code&client_id=<CLIENT_ID>`
2. 为应用授权。
3. 页面会重定向到 **Redirect URIs** 中配置的网页，HTTP 响应中包含用于生成刷新令牌的**授权码**。注意：生成刷新令牌的授权码只能使用一次且有效期 30 秒。
4. 在终端运行以下 curl 命令，替换相应值：

```bash
curl -i -X POST "https://api.box.com/oauth2/token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "client_id=<CLIENT_ID>" \
     -d "client_secret=<CLIENT_SECRET>" \
     -d "code=<AUTHORIZATION_CODE>" \
     -d "grant_type=authorization_code"
```

保存响应中的刷新令牌，连接器配置需要它。

### Box 企业账户

**创建 Box 服务端认证（客户端凭据授权）自定义应用**

1. 在 Box 开发者控制台注册新应用，选择「自定义应用」和「服务端认证（客户端凭据授权）」。
2. 勾选以下权限：
   - Application Scopes 中的「Write all files and folders stored in Box」
   - Advanced Features 中的「Make API calls using the as-user header」
3. 在 App Access Level 中选择 `App + Enterprise Access`。
4. 从管理控制台授权你的应用；如无权限可能需提交应用授权申请。保存 **Client Credentials** 与 **Enterprise ID**，连接器配置需要它们。

## 配置

| 字段 | 必需性 | 描述 |
|---|---|---|
| `Box Account` | 必需 | 确定 Box 账户类型的下拉框：`Box Free Account` 或 `Box Enterprise Account`。默认 `Box Free Account`。 |
| `Client ID` | 必需 | 用于对 Box 实例认证的 Client ID。 |
| `Client Secret` | 必需 | 用于对 Box 实例认证的 Client Secret。 |
| `Refresh Token` | Box 账户为免费账户时必需 | 用于生成访问令牌的刷新令牌。**注意**：进程终止后需要生成新的刷新令牌。 |
| `Enterprise ID` | Box 账户为企业账户时必需 | 用于对 Box 实例认证的 Enterprise ID。 |

## 内容提取

参见「内容提取」。

## 文档与同步

连接器同步以下对象和实体：

- **文件**
- **文件夹**

注意：

- 大于 10 MB 的文件不会被提取。
- 不同步权限。**所有**索引到 Elastic 部署的文档对该部署的**所有有访问权限的用户**可见。

### 同步类型

所有连接器默认支持[完整同步](/connectors/es_connectors)。

此连接器还支持增量同步。

## 同步规则

基本同步规则对所有连接器相同，默认可用。

## 高级同步规则

当前版本此连接器不支持高级同步规则。

## 已知问题

此连接器无已知问题。所有连接器的已知问题列表参见「已知问题」。

## 故障排查

参见「故障排查」。

## 安全

参见「安全」。

## 自管理连接器参考

### 可用性与前提条件

此连接器可用作**自管理连接器**。使用此连接器需满足所有自管理连接器前提条件。

此连接器处于**技术预览**阶段。

### 创建 Box 连接器

#### 使用 UI

1. 在 Kibana UI 中进入 **Search → Content → Connectors** 页面。
2. 按说明创建新的 **Box** 自管理连接器。

#### 使用 API

用 Create connector API 创建新的自管理 Box 连接器（不带 `is_native: true`）：

```http
PUT _connector/my-box-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Box",
  "service_type": "box"
}
```

创建 API 密钥的流程与托管连接器相同（见上），但更新 `config.yml` 文件时使用 API 密钥的 `encoded` 值。

### 使用 Docker 部署

可以使用 Docker 把 Box 连接器部署为自管理连接器：

**第 1 步：下载示例配置文件**

```bash
curl https://raw.githubusercontent.com/elastic/connectors/main/config.yml.example \
  --output ~/connectors-config/config.yml
```

**第 2 步：更新自管理连接器的配置文件**

更新以下设置以匹配环境：

- `elasticsearch.host`
- `elasticsearch.api_key`
- `connectors`

如果连接器服务对接 Docker 化的 Elasticsearch 和 Kibana，配置文件如下：

```yaml
# 连接云部署时应编辑 host 值
elasticsearch.host: http://host.docker.internal:9200
elasticsearch.api_key: <ELASTICSEARCH_API_KEY>

connectors:
  -
    connector_id: <CONNECTOR_ID_FROM_KIBANA>
    service_type: box
    api_key: <CONNECTOR_API_KEY_FROM_KIBANA>  # 可选。未提供时连接器使用 elasticsearch.api_key
```

推荐使用 `elasticsearch.api_key` 认证；也可以用 `elasticsearch.username` 和 `elasticsearch.password`。

**第 3 步：运行 Docker 镜像**

```bash
docker run \
  -v ~/connectors-config:/config \
  --network "elastic" \
  --tty \
  --rm \
  docker.elastic.co/enterprise-search/elastic-connectors:8.18.8 \
  /app/bin/elastic-ingest \
  -c /config/config.yml
```

更多详情参见 elastic/connectors 仓库中的 `DOCKER.md`。所有可用 Docker 镜像见官方镜像仓库。还有使用 Docker Compose 的自管理快速入门选项，可一次性启动 Elasticsearch、Kibana 与连接器服务。

### 端到端测试

连接器框架支持运维人员对真实数据源运行功能测试。对 Box 连接器执行 E2E 测试：

```bash
$ make ftest NAME=box
```

更快测试可加 `DATA_SIZE=small` 标志：

```bash
make ftest NAME=box DATA_SIZE=small
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-box.html)
