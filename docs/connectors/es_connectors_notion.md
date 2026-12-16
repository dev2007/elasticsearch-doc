# Elastic Notion 连接器参考（Elastic Notion connector reference）

Notion 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此托管连接器在 Elastic 8.14.0 中作为 Elastic Cloud 上的托管服务引入。此连接器处于 **beta** 阶段，可能会发生变化。

### 创建 Notion 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-notion-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Notion",
  "service_type": "notion",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 连接 Notion

用户需要为 Notion 工作区创建内部集成（internal integration），使用 Internal Integration Secret Token 访问资源。配置集成时：

1. 用户必须在 Capabilities 标签页为该集成授予 content、comment 和 user 功能的 READ 权限。
2. 用户必须手动把该集成作为连接添加到工作区的顶层页面。子页面会自动继承父页面的连接。

### 配置

注意以下配置字段：

- **Notion Secret Key**（必需）— 分配给你在特定工作区的集成的密钥令牌。示例：`zyx-123453-12a2-100a-1123-93fd09d67394`
- **Databases**（必需）— 连接器要获取的数据库名称逗号分隔列表。值为 `*` 时获取工作区中所有可用的数据库。示例：`database1, database2`；`*`
- **Pages**（必需）— 连接器要获取的页面名称逗号分隔列表。值为 `*` 时获取工作区中所有可用的页面。示例：`*`；`Page1, Page2`
- **Index Comments** — 获取并索引配置的页面、数据库及对应子块的评论的开关。默认 `False`。启用评论索引会因网络调用增加影响连接器性能。

### 内容提取

参见「内容提取」。

### 文档与同步

连接器同步以下对象和实体：

- **页面**（页面名、id、最后更新时间等元数据）
- **块**（标题、类型、id、内容——文件块时等元数据）
- **数据库**（名称、id、记录数、大小等元数据）
- **用户**（名称、id、邮箱等元数据）
- **评论**（内容与 id、最后更新时间、创建者等元数据。注意：评论默认排除）

- 大于 10 MB 的文件不会被提取。
- 不同步权限。所有索引到 Elastic 部署的文档对所有有访问权限的用户可见。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

### 高级同步规则

高级同步规则需要完整同步才能生效，用于在索引到 Elasticsearch 之前过滤 Notion 中的数据。通过源特定的 DSL JSON 片段定义，参数包括：

1. `searches`：Notion 的按标题搜索过滤器。
2. `query`：Notion 的数据库查询过滤器，用于获取特定数据库。

#### 示例

**示例 1** — 索引标题包含 Demo Page 的每个页面：

```json
{
  "searches": [
    {
      "filter": { "value": "page" },
      "query": "Demo Page"
    }
  ]
}
```

**示例 2** — 索引标题包含 Demo Database 的每个数据库：

```json
{
  "searches": [
    {
      "filter": { "value": "database" },
      "query": "Demo Database"
    }
  ]
}
```

**示例 3** — 同时索引标题包含 Demo Database 的数据库与标题包含 Demo Page 的页面：

```json
{
  "searches": [
    {
      "filter": { "value": "database" },
      "query": "Demo Database"
    },
    {
      "filter": { "value": "page" },
      "query": "Demo Page"
    }
  ]
}
```

**示例 4** — 索引工作区中的所有页面：

```json
{
  "searches": [
    {
      "filter": { "value": "page" },
      "query": ""
    }
  ]
}
```

**示例 5** — 索引连接到工作区的所有页面和数据库：

```json
{
  "searches": [
    {
      "query": ""
    }
  ]
}
```

**示例 6** — 索引数据库中 Task completed 列（checkbox 类型）为 true 的所有行：

```json
{
  "database_query_filters": [
    {
      "filter": {
        "property": "Task completed",
        "checkbox": {
          "equals": true
        }
      },
      "database_id": "database_id"
    }
  ]
}
```

**示例 7** — 索引特定数据库的所有行：

```json
{
  "database_query_filters": [
    {
      "database_id": "database_id"
    }
  ]
}
```

**示例 8** — 索引 `searches` 与 `database_query_filters` 定义的所有块：

```json
{
  "searches": [
    {
      "query": "External tasks",
      "filter": { "value": "database" }
    },
    {
      "query": "External tasks",
      "filter": { "value": "page" }
    }
  ],
  "database_query_filters": [
    {
      "database_id": "notion_database_id1",
      "filter": {
        "property": "Task completed",
        "checkbox": {
          "equals": true
        }
      }
    }
  ]
}
```

`database_query_filters` 的 filter 对象语法遵循 Notion 文档定义。

### 已知问题

- **新页面的更新可能不会立即反映在 Notion API 中**——添加页面后立即同步可能导致这些页面未被索引。为确保所有页面都被索引，请在添加页面几分钟后发起同步。
- **Notion 公共 API 不支持关联数据库（linked databases）**——要获取关联数据库中的信息，需要定位原始源数据库。
- **文档的 properties 对象在 `details` 字段下序列化为字符串**——Notion 的属性 schema 不一致，以对象形式索引到 Elasticsearch 可能导致 `document_parsing_exceptions`。因此 properties 对象被序列化为 JSON 字符串存入 `details` 字段。如果需要搜索 properties 中的子对象，可能需要在摄取管道中对 `details` 字段做后处理。

## 自管理连接器参考

此连接器在 Elastic 8.13.0 中引入，可用作自管理连接器。部署选项：从源码运行连接器服务或在 Docker 中运行。此连接器处于 beta 阶段。

### 连接 Notion / 配置

连接与配置与托管连接器相同。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: notion`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步规则 / 已知问题

与托管连接器部分相同。

### 端到端测试

使用 Docker Compose 对真实数据源运行功能测试，无需运行中的 Elasticsearch 实例或 Notion 源：

```sh
$ make ftest NAME=notion
```

更快测试可加 `DATA_SIZE=small` 标志（默认 `DATA_SIZE=MEDIUM`）。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-notion.html)
