# Elastic S3 连接器参考（Elastic S3 connector reference）

Elastic S3 连接器是 Amazon S3 数据源的连接器。

## Elastic 托管连接器参考

### 可用性与前提条件

此连接器自版本 **8.12.0** 起在 Elastic Cloud 中原生可用。使用此连接器需满足所有托管连接器要求。

### 创建 Amazon S3 连接器

#### 使用 UI / 使用 API

与标准流程一致：

```http
PUT _connector/my-s3-connector
{
  "index_name": "my-elasticsearch-index",
  "name": "Content synced from Amazon S3",
  "service_type": "s3",
  "is_native": true
}
```

API 密钥三步流程与其他连接器相同。用户需要 `manage_api_key`、`manage_connector` 和 `write_connector_secrets` 集群权限。

### 使用

S3 用户还需要创建 IAM 身份。

### 创建 IAM 身份

IAM 身份关联的策略必须具有以下 AWS 权限：

- `ListAllMyBuckets`
- `ListBucket`
- `GetBucketLocation`
- `GetObject`

### 兼容性

目前连接器不支持 S3 兼容供应商。

### 配置

设置连接器需要以下配置字段：

- **AWS Buckets** — S3 存储桶名称列表。`*` 表示从所有存储桶获取数据。示例：`testbucket, prodbucket`；`testbucket`；`*`。使用高级同步规则时忽略此字段。
- **AWS Access Key ID** — 用于存储桶访问的 AWS 身份的 Access Key ID。
- **AWS Secret Key** — 用于存储桶访问的 AWS 身份的 Secret Access Key。

### 文档与同步

- 大于 10 MB 的文件内容不会被提取。（自管理连接器可以使用自管理本地提取服务处理更大的二进制文件。）
- 不同步权限。所有索引到 Elastic 部署的文档对该部署的所有有访问权限的用户可见。

### 同步规则

基本同步规则对所有连接器相同，默认可用。

高级同步规则需要完整同步才能生效，通过源特定的 DSL JSON 片段定义，用于过滤从 Amazon S3 存储桶获取的数据。参数：

1. `bucket`：规则适用的 S3 存储桶。
2. `extension`（可选）：要同步的文件类型列表。默认同步所有类型。
3. `prefix`（可选）：前缀字符串。连接器将获取匹配该字符串的文件和文件夹数据。默认 `""`（同步所有存储桶对象）。

**高级同步规则示例**

按前缀递归获取文件和文件夹——获取 folder1/docs 中的文件/文件夹：

```json
[
  {
    "bucket": "bucket1",
    "prefix": "folder1/docs"
  }
]
```

获取以 folder1 开头的文件/文件夹：

```json
[
  {
    "bucket": "bucket2",
    "prefix": "folder1"
  }
]
```

按扩展名获取文件和文件夹——获取以 abc 开头并按文件扩展名过滤的所有对象：

```json
[
  {
    "bucket": "bucket2",
    "prefix": "abc",
    "extension": [".txt", ".png"]
  }
]
```

### 内容提取 / 已知问题 / 故障排查 / 安全

参见「内容提取」。此连接器无已知问题。参见「故障排查」与「安全」。此连接器使用 Elastic 连接器框架构建，源代码（8.18 分支）在 GitHub 仓库中提供。

## 自管理连接器参考

### 可用性与前提条件

此连接器可用作自管理连接器，兼容 Elastic 版本 **8.6.0+**。

### 创建 IAM 身份

与托管连接器相同（ListAllMyBuckets、ListBucket、GetBucketLocation、GetObject 权限）。

### 配置

自管理连接器配置字段（snake_case）：

- **buckets** — S3 存储桶名称列表，`*` 表示全部。使用高级同步规则时忽略。
- **aws_access_key_id** — AWS 身份的 Access Key ID。
- **aws_secret_access_key** — AWS 身份的 Secret Access Key。
- **read_timeout** — Amazon S3 的 read_timeout。默认 `90`。
- **connect_timeout** — 爬取 S3 的连接超时。默认 `90`。
- **max_attempts** — 最大重试次数。默认 `5`。
- **page_size** — 迭代 Amazon S3 存储桶对象的页大小。默认 `100`。

### 使用 Docker 部署

与标准三步流程一致（下载配置 → 更新 config.yml 的 `elasticsearch.host`/`elasticsearch.api_key`/`connectors`（`service_type: s3`）→ 运行 `docker.elastic.co/enterprise-search/elastic-connectors:8.18.8` 镜像）。推荐使用 `elasticsearch.api_key` 认证。

### 文档与同步 / 同步规则

与托管连接器部分相同。

### 端到端测试

```bash
make ftest NAME=s3
```

默认使用中型数据集，更快测试可加 `DATA_SIZE=small` 参数。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-s3.html)
