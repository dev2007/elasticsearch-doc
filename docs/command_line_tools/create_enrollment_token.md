# elasticsearch-create-enrollment-token

## 语法

```bash
bin/elasticsearch-create-enrollment-token
[-f, --force] [-h, --help] [-E <KeyValuePair>] [-s, --scope] [--url]
```

## 描述

`elasticsearch-create-enrollment-token` 只能用于已自动配置安全功能的 Elasticsearch 集群。

使用此命令创建注册令牌（enrollment token），用于把新的 Elasticsearch 节点注册到现有集群，或配置 Kibana 实例与启用了安全功能的现有 Elasticsearch 集群通信。该命令会生成（随后移除）file realm 中的一个临时用户来运行创建注册令牌的请求。

如果 `elasticsearch.yml` 文件中禁用了 file realm，则无法使用此工具。

该命令使用 HTTP 连接连接集群并运行用户管理请求。命令自动尝试使用 `elasticsearch.yml` 文件中的 `xpack.security.http.ssl` 设置通过 HTTPS 建立连接。如果未使用默认配置目录，运行该命令前确保 `ES_PATH_CONF` 环境变量返回正确路径。可以用 `-E` 命令选项覆盖 `elasticsearch.yml` 文件中的设置。调试连接失败的信息参见「Setup-passwords 命令因连接失败而报错」。

## 参数

| 参数 | 描述 |
|---|---|
| `-E <KeyValuePair>` | 配置标准 Elasticsearch 或 X-Pack 设置。 |
| `-f`, `--force` | 强制该命令对不健康的集群运行。 |
| `-h`, `--help` | 返回所有命令参数。 |
| `-s`, `--scope` | 指定生成令牌的作用域。支持值 `node` 和 `kibana`。 |
| `--url` | 指定工具向 Elasticsearch 提交 API 请求所用的基础 URL（本地节点的主机名和端口）。默认值由 `elasticsearch.yml` 文件中的设置决定。如果 `xpack.security.http.ssl.enabled` 设为 `true`，必须指定 HTTPS URL。 |

## 示例

以下命令创建用于把 Elasticsearch 节点注册到集群的注册令牌：

```bash
bin/elasticsearch-create-enrollment-token -s node
```

以下命令创建用于把 Kibana 实例注册到集群的注册令牌。指定的 URL 指示该工具尝试访问本地 Elasticsearch 节点的位置：

```bash
bin/elasticsearch-create-enrollment-token -s kibana --url "https://172.0.0.3:9200"
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/create-enrollment-token.html)
