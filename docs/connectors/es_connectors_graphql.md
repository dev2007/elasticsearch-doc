# Elastic GraphQL 连接器参考（Elastic GraphQL connector reference）

Elastic GraphQL 连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码。

## 可用性与前提条件

此连接器在 Elastic 8.14.0 中引入，可用作自管理连接器。

使用此连接器需满足所有自管理连接器前提条件。重要的是，必须在自有基础设施上部署连接器服务。两种部署选项：

- **从源码运行连接器服务**——熟悉 Python 并希望在本地快速迭代时使用。
- **在 Docker 中运行连接器服务**——部署到服务器或使用容器编排平台时使用。

此连接器处于**技术预览**阶段，可能会发生变化。其设计和代码不如正式 GA 功能成熟，按「原样」提供，不附带任何保证。技术预览功能不受官方 GA 功能的支持 SLA 约束。

## 使用

在 UI 中设置此连接器：在 Search → Connectors 下创建新连接器时选择 **GraphQL** 磁贴。

更多操作参见「Kibana 中的连接器 UI」。

## 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: graphql`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

## 配置

注意以下配置字段：

- **http_endpoint**（必需）— GraphQL 端点的基础 URL。示例：`https://api.xyz.com/graphql`
- **http_method**（必需）— GET 或 POST。
- **authentication_method**（必需）— 从 No Auth、Basic Auth 与 Bearer Token 中选择。
- **username** / **password** — 使用 Basic 认证时必需。
- **token** — 使用 Bearer Token 认证时必需。
- **graphql_query**（必需）— 用于从源获取数据的查询。可包含 `graphql_variables` 字段提供的变量。连接器会把查询中的变量替换为 `graphql_variables` 的值并发起 GraphQL 查询。示例：

  ```text
  query getUser($id: ID!) {
      user(id: $id) {
          name
          email
      }
  }
  ```

- **graphql_variables** — 包含 GraphQL 查询所用变量的键值对 JSON 对象。例如查询为 `query getUser($id: ID!) { user(id: $id) { name } }` 时，`graphql_variables` 为 `{"id": "123"}`，连接器将执行 `getUser { user(id: "123") { name } }` 从源获取数据。
- **graphql_object_to_id_map**（必需）— 要索引的 GraphQL 响应对象与其 ID 字段之间的 JSON 映射。连接器会为映射中每个对象（JSON 键）获取数据，并用提供的 ID 字段（JSON 值）把对象索引到 Elasticsearch。每个指定对象的所有字段都会被索引。用点（.）表示法指定从 GraphQL 响应根到目标对象的完整路径。示例：查询 `query getUser { organization { users { user_id name email } } }` 获取所有可用用户，要把每个用户索引为单独文档，此字段应配置为：

  ```json
  {
      "organization.users": "user_id"
  }
  ```

  此处 `user_id` 在每个用户文档中唯一，故设为 `organization.users` 的值。此字段提供的路径只能包含 JSON 对象，不能包含列表。
- **headers** — 包含随每个 GraphQL 请求发送的自定义头的 JSON 对象，如 `{"content-type": "Application/json"}`。
- **pagination_model**（必需）— 指定连接器使用的分页模型。支持无分页与基于游标的分页。基于游标的分页需要在查询的目标节点（分页键）处添加 `pageInfo {endCursor hasNextPage}` 和 `after` 参数变量，用 `after` 查询参数配合变量遍历分页。默认无分页。基于游标的分页查询示例：

  ```text
  query getUsers($cursor: String!) {
      sampleData {
          users(after: $cursor) {
              pageInfo {
                  endCursor
                  hasNextPage
              }
              nodes {
                  first_name
                  last_name
                  address
              }
          }
      }
  }
  ```

  此时 `pagination_key` 为 `sampleData.users`，查询必须包含 `pageInfo {endCursor hasNextPage}` 与带变量的 `after` 参数。
- **pagination_key**（必需）— 指定用于分页的 GraphQL 对象，用 `.` 提供从响应根开始的完整路径。示例：`organization.users`。
- **connection_timeout** — 等待 GraphQL 源响应的最长时间（秒）。默认 30 秒。

## 文档与同步

连接器基于 GraphQL Query 与 GraphQL Object List 同步对象和实体。

### 同步类型

所有连接器默认支持完整同步。此连接器目前**不支持增量同步**。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

**当前版本此连接器不支持高级同步规则**。

## 端到端测试

使用 Docker Compose 对真实数据源运行功能测试，无需运行中的 Elasticsearch 实例或 GraphQL 源：

```sh
$ make ftest NAME=graphql
```

更快测试可加 `DATA_SIZE=small` 标志（默认 `DATA_SIZE=MEDIUM`）。

## 已知问题

- 每次同步都会更新所有文档。
- 如果不同对象间存在同名但类型不同的字段，连接器可能抛出映射解析器异常。

参见「已知问题」了解所有连接器的已知问题列表。

## 故障排查 / 安全

参见「故障排查」与「安全」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-graphql.html)
