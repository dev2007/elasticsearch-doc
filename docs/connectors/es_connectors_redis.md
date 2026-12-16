# Redis 连接器参考（Redis connector reference）

Redis 连接器使用 Elastic 连接器 Python 框架构建，可用作自管理连接器。

查看该连接器的源代码（8.18 分支，兼容 Elastic 8.18）。

## 可用性与前提条件

- 此连接器在 Elastic 8.13.0 中引入，可用作自管理连接器。
- 使用此连接器需满足所有自管理连接器前提条件。重要的是，必须在自有基础设施上部署连接器服务。两种部署选项：
  - **从源码运行连接器服务**——熟悉 Python 并希望在本地快速迭代时使用。
  - **在 Docker 中运行连接器服务**——部署到服务器或使用容器编排平台时使用。
- 此连接器处于**技术预览**阶段，可能会发生变化。其设计和代码不如正式 GA 功能成熟，按「原样」提供，不附带任何保证。技术预览功能不受官方 GA 功能的支持 SLA 约束。

## 使用

在 UI 中设置此连接器：在 **Search → Connectors** 下创建新连接器时选择 **Redis** 磁贴。

更多操作参见「Kibana 中的连接器 UI」。

## 配置

| 字段 | 必需性 | 详情/示例 |
|---|---|---|
| `host` | 必需 | Redis 服务器/云的 IP。示例：`127.0.0.1`、`redis-12345.us-east-1.ec2.cloud.redislabs.com` |
| `port` | 必需 | Redis 服务器/云实例的端口。示例：`6379` |
| `username` | 可选 | Redis 服务器/云的用户名。示例：`default` |
| `password` | 可选 | Redis 服务器/云实例的密码。示例：`changeme` |
| `database` | 必需 | Redis 服务器/云的数据库索引列表。`*` 表示从所有数据库获取数据。示例：`0,1,2` 或 `*`。使用高级同步规则时忽略此字段。 |
| `ssl_enabled` | 开关 | 使用 SSL/TLS 的开关。默认禁用。 |
| `mutual_tls_enabled` | 开关 | 使用双向 SSL/TLS 的开关。确保 Redis 部署支持双向 SSL/TLS 连接。默认禁用。依赖 `ssl_enabled`。 |
| `tls_certfile` | — | 指定 CA 的证书，用于验证 Redis 实例提供的证书。依赖 `mutual_tls_enabled`。 |
| `tls_keyfile` | — | 指定客户端私钥，用于在 Redis 实例中验证连接。依赖 `mutual_tls_enabled`。 |

## 文档与同步

连接器同步以下对象和实体：

- 每个数据库索引的键和值
- **不同步权限。** 所有索引到 Elastic 部署的文档对相关 Elasticsearch 索引的所有有访问权限的用户可见。

## 同步规则

**基本同步规则**对所有连接器相同，默认可用。

**高级同步规则**通过源特定的 DSL JSON 片段定义。用于在 Redis 源过滤数据，无需把所有数据索引到 Elasticsearch。

参数：

1. `database`：以整数值指定 Redis 数据库索引。
2. `key_pattern`：在 Redis 中查找键的模式。
3. `type`：Redis 键类型。支持值：`HASH`、`LIST`、`SET`、`STREAM`、`STRING`、`ZSET`。

至少提供以下之一：`key_pattern` 或 `type`，或两者。

### 高级同步规则示例

**示例 1** — 获取键以 alpha 开头的数据库记录：

```json
[
  {
    "database": 0,
    "key_pattern": "alpha*"
  }
]
```

**示例 2** — 通过指定完整键名精确匹配获取数据库记录：

```json
[
  {
    "database": 0,
    "key_pattern": "alpha"
  }
]
```

**示例 3** — 获取键以 test1、test2 或 test3 开头的数据库记录：

```json
[
  {
    "database": 0,
    "key_pattern": "test[123]"
  }
]
```

**示例 4** — 排除键以 test1、test2 或 test3 开头的数据库记录：

```json
[
  {
    "database": 0,
    "key_pattern": "test[^123]"
  }
]
```

**示例 5** — 获取所有数据库记录：

```json
[
  {
    "database": 0,
    "key_pattern": "*"
  }
]
```

**示例 6** — 获取类型为 SET 的所有数据库记录：

```json
[
  {
    "database": 0,
    "key_pattern": "*",
    "type": "SET"
  }
]
```

**示例 7** — 获取类型为 SET 的数据库记录：

```json
[
  {
    "database": 0,
    "type": "SET"
  }
]
```

## 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: redis`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

## 端到端测试

使用 Docker Compose 对真实数据源运行功能测试，无需运行中的 Elasticsearch 实例或 Redis 源：

```sh
$ make ftest NAME=redis
```

更快测试可加 `DATA_SIZE=small` 标志（默认 `DATA_SIZE=MEDIUM`）。

## 已知问题

- 从 Redis 数据库获取键/值时无法获取最后修改时间。因此每次执行高级同步规则查询时都会索引所有对象。

参见「已知问题」了解所有连接器的已知问题列表。

## 故障排查 / 安全

参见「故障排查」与「安全」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-redis.html)
