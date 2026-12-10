# elasticsearch-setup-passwords

> **已弃用（8.0 起）**
>
> `elasticsearch-setup-passwords` 工具已弃用，将在未来版本移除。要手动重置内置用户（包括 `elastic` 用户）的密码，使用 `elasticsearch-reset-password` 工具、Elasticsearch change password API 或 Kibana 的用户管理功能。

`elasticsearch-setup-passwords` 命令设置内置用户的密码。

## 语法

```text
bin/elasticsearch-setup-passwords auto|interactive
[-b, --batch] [-h, --help] [-E <KeyValuePair>]
[-s, --silent] [-u, --url "<URL>"] [-v, --verbose]
```

## 描述

此命令**仅**用于 Elasticsearch 安全功能的初始配置。它使用 `elastic` 引导密码运行用户管理 API 请求。如果 Elasticsearch keystore 有密码保护，在设置内置用户密码前必须输入 keystore 密码。为 `elastic` 用户设置密码后，引导密码不再有效，无法再使用此命令。之后可以通过 Kibana 的 **Management > Users** UI 或 **Change Password API** 更改密码。

该命令使用 HTTP 连接连接集群并运行用户管理请求。如果集群在 HTTP 层使用 TLS/SSL，命令自动尝试用 HTTPS 协议建立连接。它使用 `elasticsearch.yml` 文件中的 `xpack.security.http.ssl` 设置配置连接。如果未使用默认 `config` 目录位置，运行该命令前确保 `ES_PATH_CONF` 环境变量返回正确路径。可以用 `-E` 命令选项覆盖 `elasticsearch.yml` 文件中的设置。调试连接失败的信息参见「Setup-passwords 命令因连接失败而报错」。

## 参数

| 参数 | 描述 |
|---|---|
| `auto` | 把随机生成的密码输出到控制台。 |
| `-b`, `--batch` | 启用时运行更改密码过程且不提示用户。 |
| `-E <KeyValuePair>` | 配置标准 Elasticsearch 或 X-Pack 设置。 |
| `-h`, `--help` | 显示帮助信息。 |
| `interactive` | 提示手动输入密码。 |
| `-s`, `--silent` | 显示最少输出。 |
| `-u`, `--url "<URL>"` | 指定工具提交用户管理 API 请求的 URL。默认值由 `elasticsearch.yml` 文件中的设置决定。如果 `xpack.security.http.ssl.enabled` 设为 `true`，必须指定 HTTPS URL。 |
| `-v`, `--verbose` | 显示详细输出。 |

## 示例

以下示例用 `-u` 参数告诉工具向何处提交用户管理 API 请求：

```bash
bin/elasticsearch-setup-passwords auto -u "http://localhost:9201"
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/setup-passwords.html)
