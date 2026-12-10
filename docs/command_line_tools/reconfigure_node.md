# elasticsearch-reconfigure-node

## 语法

```bash
bin/elasticsearch-reconfigure-node
[--enrollment-token] [-h, --help] [-E <KeyValuePair>]
[-s, --silent] [-v, --verbose]
```

## 描述

`elasticsearch-reconfigure-node` 工具重新配置通过 RPM 或 DEB 包安装的 Elasticsearch 节点，使其加入已启用安全功能的现有集群。

用 DEB 或 RPM 包安装 Elasticsearch 时，当前节点默认被视为集群的第一个节点。Elasticsearch 会在该节点上启用并配置安全功能，为 `elastic` 超级用户生成密码，并为 HTTP 层和传输层配置 TLS。

与其形成单节点集群，不如把节点加入已启用并配置安全功能的现有集群。在启动新节点前，在现有集群的任意节点上运行 `elasticsearch-create-enrollment-token` 工具（带 `-s node` 选项）生成注册令牌。然后在新节点上运行 `elasticsearch-reconfigure-node` 工具，把注册令牌作为参数传入。

此工具仅用于 DEB 或 RPM 发行版的 Elasticsearch。

必须用 `sudo` 运行此工具，以便编辑 Elasticsearch 安装配置目录中属于 `root:elasticsearch` 的必要文件。

## 参数

| 参数 | 描述 |
|---|---|
| `--enrollment-token` | 注册令牌，可在现有的已受保护集群的任意节点上生成。 |
| `-E <KeyValuePair>` | 配置标准 Elasticsearch 或 X-Pack 设置。 |
| `-h, --help` | 显示帮助信息。 |
| `-s, --silent` | 显示最少输出。 |
| `-v, --verbose` | 显示详细输出。 |

## JVM 选项

CLI 工具以 64MB 堆运行。大多数工具下该值足够，必要时可通过 `CLI_JAVA_OPTS` 环境变量覆盖。例如把该工具的堆增大到 1GB：

```bash
export CLI_JAVA_OPTS="-Xmx1g"
bin/elasticsearch-reconfigure-node ...
```

## 示例

以下示例重新配置一个已安装的 Elasticsearch 节点，使其首次启动时即可加入现有集群：

```bash
sudo /usr/share/elasticsearch/elasticsearch-reconfigure-node --enrollment-token eyJ2ZXIiOiI4LjAuMCIsImFkciI6WyIxOTIuMTY4LjEuMTY6OTIwMCJdLCJmZ3IiOiI4NGVhYzkyMzAyMWQ1MjcyMmQxNTFhMTQwZmM2ODI5NmE5OWNiNmU0OGVhZjYwYWMxYzljM2I3ZDJjOTg2YTk3Iiwia2V5IjoiUy0yUjFINEJrNlFTMkNEY1dVV1g6QS0wSmJxM3hTRy1haWxoQTdPWVduZyJ9
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/reconfigure-node.html)
