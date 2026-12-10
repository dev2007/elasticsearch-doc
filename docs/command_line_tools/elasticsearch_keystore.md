# elasticsearch-keystore

## 语法

```text
bin/elasticsearch-keystore
( [add <settings>] [-f] [--stdin]
| [add-file (<setting> <path>)+]
| [create] [-p]
| [has-passwd]
| [list]
| [passwd]
| [remove <setting>]
| [show [-o <output-file>] <setting>]
| [upgrade]
) [-h, --help] ([-s, --silent] | [-v, --verbose])
```

## 描述

`elasticsearch-keystore` 命令管理 Elasticsearch keystore 中的安全设置。

- 该命令应以将要运行 Elasticsearch 的用户身份运行。
- 目前所有安全设置都是节点特定设置，必须在每个节点上具有相同的值。因此必须在每个节点上运行此命令。
- 当 keystore 有密码保护时，每次启动 Elasticsearch 都必须提供密码。
- 对 keystore 的修改不会自动应用到正在运行的 Elasticsearch 节点。任何更改将在重启 Elasticsearch 后生效。部分安全设置可以不重启显式重新加载。
- 只有一部分设置设计为从 keystore 读取。但没有验证阻止不受支持的设置进入 keystore，它们可能导致 Elasticsearch 无法启动。要查看某设置是否支持从 keystore 读取，参见设置参考。

## 参数

| 参数 | 描述 |
|---|---|
| `add <settings>` | 向 keystore 添加设置。可以指定多个设置名。默认提示输入设置值。如果 keystore 有密码保护，还会提示输入密码。如果设置已存在，必须确认覆盖当前值。如果 keystore 不存在，必须确认创建。要避免这两个确认提示，使用 `-f` 参数。 |
| `add-file (<setting> <path>)+` | 向 keystore 添加文件。 |
| `create` | 创建 keystore。 |
| `-f, --force` | 与 `add` 参数一起使用时，覆盖 keystore 中现有条目前不再提示。此外如果尚未创建 keystore，会创建一个混淆但无密码保护的 keystore。 |
| `-h, --help` | 返回所有命令参数。 |
| `has-passwd` | 如果 keystore 存在且有密码保护则返回成功消息；否则命令以退出码 1 失败并返回错误消息。 |
| `list` | 列出 keystore 中的设置。如果 keystore 有密码保护，会提示输入密码。 |
| `-p` | 与 `create` 参数一起使用时，提示输入 keystore 密码。如果未指定 `-p` 或输入空密码，keystore 被混淆但无密码保护。 |
| `passwd` | 更改或设置 keystore 密码。如果 keystore 有密码保护，会提示输入当前密码和新密码。可以可选地使用空字符串移除密码。如果 keystore 无密码保护，可以用此命令设置密码。 |
| `remove <settings>` | 从 keystore 移除设置。可以指定多个设置名。 |
| `show <setting>` | 显示 keystore 中单个设置的值。传入 `-o`（或 `--output`）参数把设置写入文件。写入标准输出（终端）时设置值始终解释为 UTF-8 字符串。如果设置包含二进制数据（例如通过 `add-file` 命令添加的数据），务必使用 `-o` 选项写入文件。 |
| `-s, --silent` | 显示最少输出。 |
| `-x, --stdin` | 与 `add` 参数一起使用时，可以通过标准输入（stdin）传递设置值。多个值用回车或换行分隔。参见「向 keystore 添加设置」。 |
| `upgrade` | 升级 keystore 的内部格式。 |
| `-v, --verbose` | 显示详细输出。 |

## 示例

### 创建 keystore

使用 `create` 命令创建 `elasticsearch.keystore`：

```bash
bin/elasticsearch-keystore create -p
```

会提示输入 keystore 密码。会在 `elasticsearch.yml` 文件旁创建有密码保护的 `elasticsearch.keystore` 文件。

### 更改 keystore 密码

使用 `passwd` 命令更改 `elasticsearch.keystore` 的密码：

```bash
bin/elasticsearch-keystore passwd
```

如果 keystore 有密码保护，会提示输入当前密码和新密码。如果无密码保护，会提示设置密码。

### 列出 keystore 中的设置

使用 `list` 命令列出 keystore 中的设置：

```bash
bin/elasticsearch-keystore list
```

如果 keystore 有密码保护，会提示输入密码。

### 向 keystore 添加设置

敏感字符串设置（例如 Cloud 插件的认证凭据）可以用 `add` 命令添加：

```bash
bin/elasticsearch-keystore add the.setting.name.to.set
```

会提示输入设置的值。如果 keystore 有密码保护，还会提示输入密码。

也可以用 `add` 命令添加多个设置：

```bash
bin/elasticsearch-keystore add \
  the.setting.name.to.set \
  the.other.setting.name.to.set
```

会提示输入设置的值。如果 keystore 有密码保护，还会提示输入密码。

通过标准输入（stdin）传递设置值时使用 `--stdin` 标志：

```bash
cat /file/containing/setting/value | bin/elasticsearch-keystore add --stdin the.setting.name.to.set
```

多个设置的值必须用回车或换行分隔。

### 向 keystore 添加文件

可以使用 `add-file` 命令添加敏感文件（例如 Cloud 插件的认证密钥文件）。设置和文件路径以 `setting path` 对的形式指定。设置的值是文件加入 keystore 时该路径文件内容的二进制形式。

```bash
bin/elasticsearch-keystore add-file the.setting.name.to.set /path/example-file.json
```

也可以添加多个文件：

```bash
bin/elasticsearch-keystore add-file \
  the.setting.name.to.set /path/example-file.json \
  the.other.setting.name.to.set /path/other-example-file.json
```

如果 keystore 有密码保护，会提示输入密码。

### 查看 keystore 中的设置

使用 `show` 命令显示 keystore 中设置的值：

```bash
bin/elasticsearch-keystore show the.name.of.the.setting.to.show
```

如果设置包含二进制数据，应用 `-o`（或 `--output`）选项写入文件：

```bash
bin/elasticsearch-keystore show -o my_file binary.setting.name
```

如果 keystore 有密码保护，会提示输入密码。

### 从 keystore 移除设置

使用 `remove` 命令从 keystore 移除设置：

```bash
bin/elasticsearch-keystore remove the.setting.name.to.remove
```

也可以移除多个设置：

```bash
bin/elasticsearch-keystore remove \
  the.setting.name.to.remove \
  the.other.setting.name.to.remove
```

如果 keystore 有密码保护，会提示输入密码。

### 升级 keystore

keystore 的内部格式偶尔会变化。从包管理器安装 Elasticsearch 时，包升级过程中会把磁盘上的 keystore 升级到新格式。其他情况下，Elasticsearch 在节点启动时执行升级。这要求 Elasticsearch 对包含 keystore 的目录有写权限。也可以用 `upgrade` 命令手动执行升级：

```bash
bin/elasticsearch-keystore upgrade
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/elasticsearch-keystore.html)
