# elasticsearch-saml-metadata

## 语法

```text
bin/elasticsearch-saml-metadata
[--realm <name>]
[--out <file_path>] [--batch]
[--attribute <name>] [--service-name <name>]
[--locale <name>] [--contacts]
([--organisation-name <name>] [--organisation-display-name <name>] [--organisation-url <url>])
([--signing-bundle <file_path>] | [--signing-cert <file_path>][--signing-key <file_path>])
[--signing-key-password <password>]
[-E <KeyValuePair>]
[-h, --help] ([-s, --silent] | [-v, --verbose])
```

## 描述

SAML 2.0 规范提供了一种机制，让服务提供者（Service Provider）用元数据文件描述其能力和配置。

`elasticsearch-saml-metadata` 命令基于 Elasticsearch 中 SAML realm 的配置生成这样的文件。

把 Elastic Stack 配置为服务提供者时，部分 SAML 身份提供者（Identity Provider）允许自动导入元数据文件。

可以选择对元数据文件进行数字签名，以便在与身份提供者共享前确保其完整性和真实性。签名元数据文件所用的密钥不必与 `saml` realm 配置中已用于 SAML 消息签名的密钥相同。

如果 Elasticsearch keystore 有密码保护，运行 `elasticsearch-saml-metadata` 命令时会提示输入密码。

## 参数

| 参数 | 描述 |
|---|---|
| `--attribute <name>` | 指定应作为 `<RequestedAttribute>` 元素包含在元数据中的 SAML 属性。Elasticsearch realm 中配置的任何属性都会自动包含，无需通过命令行选项指定。 |
| `--batch` | 不提示用户输入。 |
| `--contacts` | 指定元数据应包含一个或多个 `<ContactPerson>` 元素。会提示输入每个人的详细信息。 |
| `-E <KeyValuePair>` | 配置一个 Elasticsearch 设置。 |
| `-h, --help` | 返回所有命令参数。 |
| `--locale <name>` | 指定 `<ServiceName>` 等元数据元素使用的语言环境。默认为 JVM 的默认系统语言环境。 |
| `--organisation-display-name <name>` | 指定 `<OrganizationDisplayName>` 元素的值。仅在同时指定 `--organisation-name` 时有效。 |
| `--organisation-name <name>` | 指定元数据应包含 `<Organization>` 元素并提供 `<OrganizationName>` 的值。指定此项时还必须指定 `--organisation-url`。 |
| `--organisation-url <url>` | 指定 `<OrganizationURL>` 元素的值。指定 `--organisation-name` 时必须提供。 |
| `--out <file_path>` | 指定输出文件的路径。默认 `saml-elasticsearch-metadata.xml`。 |
| `--service-name <name>` | 指定元数据中 `<ServiceName>` 元素的值。默认 `elasticsearch`。 |
| `--signing-bundle <file_path>` | 指定现有密钥对（PKCS#12 格式）的路径。该密钥对的私钥用于签名元数据文件。 |
| `--signing-cert <file_path>` | 指定用于签名元数据文件的现有证书（PEM 格式）路径。必须同时指定 `--signing-key` 参数。该参数不能与 `--signing-bundle` 同时使用。 |
| `--signing-key <file_path>` | 指定用于签名元数据文件的现有密钥（PEM 格式）路径。必须同时指定 `--signing-cert` 参数。该参数不能与 `--signing-bundle` 同时使用。 |
| `--signing-key-password <password>` | 指定签名密钥的密码。可与 `--signing-key` 或 `--signing-bundle` 参数一起使用。 |
| `--realm <name>` | 指定为其生成元数据的 realm 名称。Elasticsearch 配置中有多个 `saml` realm 时必须提供此参数。 |
| `-s, --silent` | 显示最少输出。 |
| `-v, --verbose` | 显示详细输出。 |

## 示例

### 示例 1：为 realm 生成默认元数据文件

以下命令为 `saml1` realm 生成默认元数据文件：

```bash
bin/elasticsearch-saml-metadata --realm saml1
```

文件会写入 `saml-elasticsearch-metadata.xml`。可能会提示为 realm 使用的任何属性提供「friendlyName」值。

### 示例 2：带服务名、语言环境、联系人和组织的元数据文件

以下命令为 `saml2` realm 生成元数据文件，`<ServiceName>` 为 `kibana-finance`，语言环境为 `en-GB`，并包含 `<ContactPerson>` 元素和 `<Organization>` 元素：

```bash
bin/elasticsearch-saml-metadata --realm saml2 \
    --service-name kibana-finance \
    --locale en-GB \
    --contacts \
    --organisation-name "Mega Corp. Finance Team" \
    --organisation-url "http://mega.example.com/finance/"
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/saml-metadata.html)
