# elasticsearch-service-tokens

> **注意**：使用 `elasticsearch-service-tokens` 命令创建、列出和删除基于文件的服务账户令牌。

## 语法

```text
bin/elasticsearch-service-tokens
([create <service_account_principal> <token_name>]) |
([list] [<service_account_principal>]) |
([delete <service_account_principal> <token_name>])
```

## 描述

- 管理服务令牌的推荐方式是通过「Create service account tokens API」。基于文件的令牌供 **Elastic Cloud Enterprise** 和 **Elastic Cloud on Kubernetes** 等编排器使用。

- 创建第一个服务账户令牌时，此命令会在 `$ES_HOME/config` 目录创建 `service_tokens` 文件。该文件默认不存在。Elasticsearch 监视此文件的更改并动态重新加载。

- 此命令只修改**本地节点**上的 `service_tokens` 文件。如果服务令牌将用于对集群中多个节点认证请求，必须把 `service_tokens` 文件复制到每个节点。

- 服务账户的行为和服务令牌管理的更多信息参见「服务账户」。

- 为确保 Elasticsearch 在启动时能读取服务账户令牌信息，请以**运行 Elasticsearch 的同一用户**运行 `elasticsearch-service-tokens`。以 root 或其他用户运行会更新 `service_tokens` 文件的权限，阻止 Elasticsearch 访问它。

## 参数

### `create`

为指定的服务账户创建服务账户令牌。

| 参数 | 必需 | 类型 | 描述 |
|---|---|---|---|
| `<service_account_principal>` | 是 | string | 服务账户主体，格式为 `<namespace>/<service>`，namespace 是服务账户的顶层分组，service 是服务名称。例如 `elastic/fleet-server`。服务账户主体必须匹配已知的服务账户。 |
| `<token_name>` | 是 | string | 令牌名称的标识符。令牌名长度至少 1、最多 256 个字符，可包含字母数字（a-z、A-Z、0-9）、连字符（`-`）和下划线（`_`），但不能以下划线开头。令牌名在关联服务账户的上下文中必须唯一。 |

### `list`

列出 `service_tokens` 文件中定义的所有服务账户令牌。如果指定服务账户主体，命令只列出属于该服务账户的令牌。

| 参数 | 必需 | 类型 | 描述 |
|---|---|---|---|
| `<service_account_principal>` | 否 | string | 服务账户主体，格式为 `<namespace>/<service>`。服务账户主体必须匹配已知的服务账户。 |

### `delete`

删除指定服务账户的服务账户令牌。

| 参数 | 必需 | 类型 | 描述 |
|---|---|---|---|
| `<service_account_principal>` | 是 | string | 服务账户主体，格式为 `<namespace>/<service>`。服务账户主体必须匹配已知的服务账户。 |
| `<token_name>` | 是 | string | 现有令牌的名称。 |

## 示例

### 创建服务账户令牌

以下命令为 `elastic/fleet-server` 服务账户创建名为 `my-token` 的服务账户令牌：

```bash
bin/elasticsearch-service-tokens create elastic/fleet-server my-token
```

输出是一个 bearer token，即 Base64 编码的字符串：

```text
SERVICE_TOKEN elastic/fleet-server/my-token = AAEAAWVsYXN0aWM...vZmxlZXQtc2VydmVyL3Rva2VuMTo3TFdaSDZ
```

用此 bearer token 对 Elasticsearch 集群认证：

```bash
curl -H "Authorization: Bearer AAEAAWVsYXN0aWM...vZmxlZXQtc2VydmVyL3Rva2VuMTo3TFdaSDZ" http://localhost:9200/_cluster/health
```

> 如果节点把 `xpack.security.http.ssl.enabled` 设为 `true`，请求 URL 中必须指定 `https`。

### 列出服务账户令牌

以下命令列出 `service_tokens` 文件中定义的所有服务账户令牌：

```bash
bin/elasticsearch-service-tokens list
```

终端会显示所有服务账户令牌的列表：

```text
elastic/fleet-server/my-token
elastic/fleet-server/another-token
```

### 删除服务账户令牌

以下命令删除 `elastic/fleet-server` 服务账户的 `my-token` 服务账户令牌：

```bash
bin/elasticsearch-service-tokens delete elastic/fleet-server my-token
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/service-tokens-command.html)
