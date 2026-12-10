# elasticsearch-syskeygen

## 语法

```text
bin/elasticsearch-syskeygen
[-E <KeyValuePair>] [-h, --help]
([-s, --silent] | [-v, --verbose])
```

## 描述

`elasticsearch-syskeygen` 命令在 `elasticsearch` 配置目录中创建系统密钥文件。

该命令生成 `system_key` 文件，可用于对称加密敏感数据。例如可以用此密钥防止 Watcher 返回并存储包含明文凭据的信息。参见「在 Watcher 中加密敏感数据」。

系统密钥是对称密钥，因此集群中的每个节点必须使用相同的密钥。

## 参数

| 参数 | 描述 |
|---|---|
| `-E <KeyValuePair>` | 配置一个设置。例如自定义安装 Elasticsearch 时，可以用此参数指定 `ES_PATH_CONF` 环境变量。 |
| `-h, --help` | 返回所有命令参数。 |
| `-s, --silent` | 显示最少输出。 |
| `-v, --verbose` | 显示详细输出。 |

## 示例

以下命令在默认 `$ES_HOME/config` 目录中生成 `system_key` 文件：

```bash
bin/elasticsearch-syskeygen
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/syskeygen.html)
