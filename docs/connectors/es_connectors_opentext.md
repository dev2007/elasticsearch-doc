# Elastic OpenText Documentum 连接器参考（Elastic OpenText Documentum connector reference）

此连接器是**示例连接器**，作为自定义构建的基础，可能会发生变化。其源码目前在特性分支上，尚未并入 Elastic Connectors 主代码库。其设计和代码不如受支持功能成熟，按「原样」提供，不附带任何保证。此连接器不受受支持功能的支持 SLA 约束。

Elastic OpenText Documentum 连接器使用 Elastic 连接器框架以 Python 编写。

查看该示例连接器的源代码。

## 可用性与前提条件

此示例连接器在 Elastic 8.14.0 中引入，可用作特性分支上的自管理连接器，仅供测试与开发。

使用此连接器需满足所有自管理连接器前提条件。重要的是，必须在自有基础设施上部署连接器服务。两种部署选项：

- **从源码运行连接器服务**——熟悉 Python 并希望在本地快速迭代时使用。
- **在 Docker 中运行连接器服务**——部署到服务器或使用容器编排平台时使用。

## 使用

在 UI 中设置此连接器：在 **Search → Connectors** 下创建新连接器时选择 **OpenText Documentum** 磁贴。

## 连接 OpenText Documentum

使用基本认证连接 OpenText Documentum。

## 配置

注意以下配置字段：

- **OpenText Documentum host url**（必需）— 托管 OpenText Documentum 的域名。示例：`https://192.158.1.38:2099/`
- **Username**（必需）— 连接 OpenText Documentum 的账户用户名。
- **Password**（必需）— 连接 OpenText Documentum 的账户密码。
- **Repositories**（可选）— 从 OpenText Documentum 获取数据的存储库逗号分隔列表。值为 `*` 时连接器获取配置用户账户中所有存储库的数据。默认 `*`。示例：`elastic, kibana`；`*`
- **Enable SSL**（可选）— 为 OpenText Documentum 实例启用 SSL。
- **SSL Certificate**（启用 SSL 时必需）— OpenText Documentum 实例的 SSL 证书。

## 内容提取

参见「内容提取」。

## 文档与同步

连接器同步以下对象和实体：

- 存储库
- 柜（Cabinets）
- 文件与文件夹

**内容提取限制**：大于 10 MB 的文件不会被提取。

**权限**：不同步权限。所有索引到 Elastic 部署的文档对目标 Elasticsearch 索引的所有有访问权限的用户可见。

## 同步类型

- 所有连接器默认支持**完整同步**。
- **当前版本此连接器不支持增量同步**。

## 同步规则

- **基本同步规则**对所有连接器相同，默认可用。
- **当前版本此连接器不支持高级同步规则**。

## 端到端测试

使用 Docker Compose 对真实数据源运行功能测试，无需运行中的 Elasticsearch 实例或 OpenText Documentum 源：

```sh
$ make ftest NAME=opentext_documentum
```

更快测试可加 `DATA_SIZE=small` 标志（默认 `DATA_SIZE=MEDIUM`）：

```sh
make ftest NAME=opentext_documentum DATA_SIZE=small
```

## 已知问题 / 故障排查 / 安全

此连接器无已知问题。参见「故障排查」与「安全」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors-opentext.html)
