# elasticsearch-reset-password

## 语法

```text
bin/elasticsearch-reset-password
[-a, --auto] [-b, --batch] [-E <KeyValuePair>]
[-f, --force] [-h, --help] [-i, --interactive]
[-s, --silent] [-u, --username] [--url] [-v, --verbose]
```

## 描述

使用此命令重置 native realm 中任意用户或任意内置用户的密码。默认会为你生成一个强密码。要显式设置密码，用 `-i` 以交互模式运行该工具。命令会生成（随后移除）file realm 中的一个临时用户来运行更改用户密码的请求。

如果 `elasticsearch.yml` 文件中禁用了 file realm，则无法使用此工具。

该命令使用 HTTP 连接连接集群并运行用户管理请求。命令自动尝试使用 `elasticsearch.yml` 文件中的 `xpack.security.http.ssl` 设置通过 HTTPS 建立连接。如果未使用默认配置目录位置，运行该命令前确保 `ES_PATH_CONF` 环境变量返回正确路径。可以用 `-E` 命令选项覆盖 `elasticsearch.yml` 文件中的设置。调试连接失败的信息参见「Setup-passwords 命令因连接失败而报错」。

## 参数

| 参数 | 描述 |
|---|---|
| `-a, --auto` | 把指定用户的密码重置为自动生成的强密码。（默认） |
| `-b, --batch` | 运行重置密码过程时不提示用户确认。 |
| `-E <KeyValuePair>` | 配置标准 Elasticsearch 或 X-Pack 设置。 |
| `-f, --force` | 强制该命令对不健康的集群运行。 |
| `-h, --help` | 返回所有命令参数。 |
| `-i, --interactive` | 提示输入指定用户的密码。使用此选项显式设置密码。 |
| `-s, --silent` | 控制台显示最少输出。 |
| `-u, --username` | native realm 用户或内置用户的用户名。 |
| `--url` | 指定工具向 Elasticsearch 提交 API 请求所用的基础 URL（本地节点的主机名和端口）。默认值由 `elasticsearch.yml` 文件中的设置决定。如果 `xpack.security.http.ssl.enabled` 设为 `true`，必须指定 HTTPS URL。 |
| `-v, --verbose` | 控制台显示详细输出。 |

## 示例

以下示例把 `elastic` 用户的密码重置为自动生成的值，并在控制台打印新密码：

```bash
bin/elasticsearch-reset-password -u elastic
```

以下示例在终端提示输入期望密码后，重置用户名为 `user1` 的 native 用户密码：

```bash
bin/elasticsearch-reset-password --username user1 -i
```

以下示例把用户名为 `user2` 的 native 用户密码重置为自动生成的值，并在控制台打印新密码。指定的 URL 指示该工具尝试访问本地 Elasticsearch 节点的位置：

```bash
bin/elasticsearch-reset-password --url "https://172.0.0.3:9200" --username user2 -i
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/reset-password.html)
