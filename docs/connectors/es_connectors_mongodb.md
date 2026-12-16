# Elastic MongoDB 连接器参考（Elastic MongoDB connector reference）

Elastic MongoDB 连接器是 MongoDB 数据源的连接器。此连接器使用 Elastic 连接器框架以 Python 编写。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自 Elastic 版本 **8.5.0** 起可用作托管连接器。

要在 Elastic Cloud 中原生使用此连接器，需满足所有托管连接器要求。

### 兼容性

兼容 MongoDB Atlas 与 MongoDB 3.6 及更高版本。

数据源与你的 Elastic 部署必须能通过网络互相通信。

### 配置

每次创建由该连接器管理的索引时，都会创建新的连接器配置。你需要数据源的以下部分或全部信息：

- **Server hostname** — MongoDB 主机的 URI。示例：
  - `mongodb+srv://my_username:my_password@cluster0.mongodb.net/mydb?w=majority`
  - `mongodb://127.0.0.1:27017`
- **Username** — 连接器使用的 MongoDB 用户名。用户必须能访问配置的数据库和集合。建议为每个连接器创建专用的只读用户。
- **Password** — 连接器使用的 MongoDB 密码。
- **Database** — 要同步的 MongoDB 数据库。必须能用配置的用户名密码访问。
- **Collection** — 要同步的 MongoDB 集合。必须存在于配置的数据库中，且能被访问。
- **Direct connection** — MongoDB 客户端的直接连接选项开关。默认禁用。
- **SSL/TLS Connection** — 用 SSL/TLS 加密与 MongoDB 服务器建立安全连接的开关。确保 MongoDB 部署支持 SSL/TLS 连接。集群使用 DNS SRV 记录（即 MongoDB Atlas 用户）时启用。默认禁用。
- **Certificate Authority (.pem)** — 指定 CA 的根证书，用于验证 MongoDB 实例提供的证书。Atlas 用户可留空（Atlas 使用广泛信任的根 CA）。
- **Skip certificate verification** — 跳过各种证书验证（若启用 SSL）。默认禁用。强烈建议生产环境保持禁用。

### 创建 MongoDB 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-mongodb-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from MongoDB",
  "service_type": "mongodb",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同（`POST /_security/api_key` → `POST _connector/_secret` → `PUT _connector/<connector_id>/_api_key_id`）。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 示例

此连接器提供了示例，参见「托管连接器教程（MongoDB）」。

### 已知问题

#### MongoDB Atlas 必须启用 SSL

8.12.0 引入的缺陷导致除非启用 SSL/TLS，连接器无法同步 Mongo Atlas 地址（`mongo+srv`）。

#### 聚合管道中的表达式与变量

聚合管道内不能使用 `new Date()` 之类的表达式。这些表达式不会被底层 MongoDB 客户端求值，而是作为字符串传递给 MongoDB 实例。可能的变通方法是使用聚合变量。

错误（`new Date()` 会被当作字符串）：

```json
{
    "aggregate": {
        "pipeline": [
            {
                "$match": {
                  "expiresAt": {
                    "$gte": "new Date()"
                  }
                }
            }
        ]
    }
}
```

正确（使用 `$$NOW`）：

```json
{
  "aggregate": {
    "pipeline": [
      {
        "$addFields": {
          "current_date": {
            "$toDate": "$$NOW"
          }
        }
      },
      {
        "$match": {
          "$expr": {
            "$gte": [
              "$expiresAt",
              "$current_date"
            ]
          }
        }
      }
    ]
  }
}
```

#### 使用自签名或自定义 CA TLS 证书连接

目前 MongoDB 连接器不支持在连接自管理 MongoDB 主机时使用自签名或自定义 CA 证书。以下变通方法不应在生产环境使用：开发环境可以在配置的主机上附加查询参数。例如主机为 `mongodb+srv://my.mongo.host.com` 时，追加 `?tls=true&tlsAllowInvalidCertificates=true` 可禁用 TLS 证书验证：

```text
mongodb+srv://my.mongo.host.com/?tls=true&tlsAllowInvalidCertificates=true
```

#### UUID 未正确反序列化，导致摄取文档到 Elasticsearch 时出问题

MongoDB 对 UUID 类型有特殊处理：存在遗留与现代两种方式（详见 pymongo 官方文档）。

连接器框架 8.18.3 起改进了标准 UUID 的处理，现在 MongoDB 连接器可以把 UUID 正确反序列化为合法的 Elasticsearch 值。但对于遗留 UUID 或旧版连接器，可能需要调整连接字符串指定 UUID 表示方式。

例如使用现代 UUID 表示时，在主机可配置字段中给 MongoDB 连接 URI 追加 `uuidRepresentation=standard` 查询参数即可：`mongodb+srv://my_username:my_password@cluster0.mongodb.net/mydb?w=majority&uuidRepresentation=standard`

使用遗留 UUID 表示时应相应调整连接 URI，例如：

- C#：`uuidRepresentation=csharpLegacy`
- Java：`uuidRepresentation=javaLegacy`
- Python：`uuidRepresentation=pythonLegacy`

### 文档与同步

配置的 MongoDB 数据库和集合中的所有文档都会被提取并转换为 Elasticsearch 索引中的文档：

- 配置的数据库和集合中每个 MongoDB 文档对应创建一个 Elasticsearch 文档。
- 每个文档的每个 MongoDB 字段都被转换为 Elasticsearch 字段。
- 每个字段的数据类型由 Elasticsearch 动态确定。

每次同步都是「完整」同步。对发现的每个 MongoDB 文档：

- 不存在时在 Elasticsearch 中创建。
- 已存在时替换 Elasticsearch 文档并递增版本。
- 已存在的 Elasticsearch 文档在 MongoDB 集合中不再存在时，从 Elasticsearch 删除。
- 嵌入文档作为父文档中的对象字段存储。这是递归的（嵌入文档可以再包含嵌入文档）。

- 大于 10 MB 的文件不会被提取。
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

MongoDB 的高级规则可以表达 find 查询或聚合管道，还可以调整发出这些查询/管道时的可用选项。

#### Find 查询

必须在 MongoDB 集合上创建文本索引才能执行文本搜索。

find 查询的 JSON DSL 结构：

```json
{
	"find":{
		"filter": {
			// find 查询放这里
		},
		"options":{
			// 查询选项放这里
		}
	}
}
```

例如：

```json
{
	"find": {
		"filter": {
			"$text": {
				"$search": "garden",
				"$caseSensitive": false
			}
		},
		"skip": 10,
		"limit": 1000
	}
}
```

find 查询还支持其他选项，例如 projection 对象：

```json
{
  "find": {
    "filter": {
      "languages": [
        "English"
      ],
      "runtime": {
        "$gt":90
      }
    },
    "projection":{
      "tomatoes": 1
    }
  }
}
```

可用选项：

- `allow_disk_use` (true, false) — 设为 true 时服务器可在执行 find 操作期间把临时数据写入磁盘。仅 MongoDB 4.4+ 可用。
- `allow_partial_results` (true, false) — 部分分片不可用时允许查询返回部分结果。
- `batch_size` (整数) — MongoDB 每批结果返回的文档数。
- `filter` (对象) — 查询的过滤条件。
- `limit` (整数) — 查询返回的最大文档数。
- `max_time_ms` (整数) — 允许查询运行的最长时间（毫秒）。
- `no_cursor_timeout` (true, false) — 服务器通常在不活动一段时间（10 分钟）后超时空闲游标以防止内存过度占用。设此选项可阻止该行为。
- `projection` (数组, 对象) — 结果集中每个文档要包含或排除的字段。数组形式至少要有一项。
- `return_key` (true, false) — 返回索引键而非文档。
- `show_record_id` (true, false) — 返回结果集中每个文档的 `$recordId`。
- `skip` (整数) — 返回结果前跳过的文档数。

#### 聚合管道

聚合管道的 JSON DSL 结构：

```json
{
	"aggregate":{
		"pipeline": [
			// 管道元素放这里
		],
		"options": {
            // 管道选项放这里
		}
    }
}
```

可用选项：

- `allowDiskUse` (true, false) — 聚合期间允许使用磁盘时设为 true。
- `batchSize` (整数) — 每批返回的文档数。
- `bypassDocumentValidation` (true, false) — 是否跳过文档级验证。
- `collation` (对象) — 使用的排序规则。
- `comment` (字符串) — 附加到此命令的用户注释。
- `hint` (字符串) — 聚合使用的索引。
- `let` (对象) — 管道中使用的变量映射。
- `maxTimeMs` (整数) — 允许聚合运行的最长时间（毫秒）。

## 自管理连接器参考

### 可用性与前提条件

此连接器也可用作自管理连接器。兼容 MongoDB Atlas 与 MongoDB 3.6+。

### 配置

自管理连接器配置字段（snake_case）：

- **host** — MongoDB 主机 URI。
- **user** — MongoDB 用户名。
- **password** — MongoDB 密码。仅测试用途支持匿名认证，不应在生产使用。省略用户名密码可使用默认值。
- **database** — 要同步的 MongoDB 数据库。
- **collection** — 要同步的 MongoDB 集合。
- **direct_connection** — 是否使用直接连接选项。默认 `False`。
- **ssl_enabled** — 是否建立 SSL/TLS 安全连接。默认 `False`。
- **ssl_ca** — 指定 CA 的根证书。
- **tls_insecure** — 跳过各种证书验证（若启用 SSL）。默认 `False`。强烈建议生产环境保持禁用。

### 已知问题（自管理附加）

- **8.12.0 与 8.12.1 版本的 Docker 镜像报错**：8.12.0 引入的缺陷导致以 MongoDB 为源的连接器 Docker 镜像报错 `cannot import name 'coroutine' from 'asyncio'`。已在 8.12.2 与 8.13.0 修复。此缺陷不影响 Elastic 托管连接器。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: mongodb`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步规则

与托管连接器部分相同。

### 从 Ruby 连接器框架迁移

作为 8.8.0 发布的一部分，MongoDB 连接器从 Ruby 连接器框架迁移到了 Elastic 连接器框架。此变更对从 MongoDB 摄取的数据引入了少量格式修改：

1. 嵌套对象的 id 字段名从 `_id` 改为 `id`。例如 `customer._id` 现在命名为 `customer.id`。
2. 日期格式从 `YYYY-MM-DD'T'HH:mm:ss.fff'Z'` 改为 `YYYY-MM-DD'T'HH:mm:ss`。

如果你的 MongoDB 连接器在从 8.7.x 迁移到 8.8.x 后停止工作，请阅读已知问题中列出的变通方法。如果仍不行，建议删除附加到该连接器的搜索索引并从头重建 MongoDB 连接器。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-mongodb.html)
