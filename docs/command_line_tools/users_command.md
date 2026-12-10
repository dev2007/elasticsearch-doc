# elasticsearch-users

## 语法

```bash
bin/elasticsearch-users [-h, --help] [-v, --verbose] [-b, --batch] COMMAND
```

## 描述

`elasticsearch-users` 命令用于添加、移除和编辑基于文件的用户（file-based users），并为这些用户分配角色。

基于文件的用户定义在 file realm 中，存储在：

- `ES_PATH_CONF/users` — 用户数据库（用户名和密码哈希）
- `ES_PATH_CONF/users_roles` — 基于文件用户的角色映射

要点：

- 密码在写入用户文件前会被**哈希**，永远不会以明文存储。
- 基于文件的用户通常用于**引导/初始设置**（例如引导初始管理员凭据）。完整的生产使用中，Elastic 建议通过 native realm 或其他认证 realm 管理用户。
- 此工具所做的更改在相关用户缓存被清除或节点重新加载 file realm 时生效。

## 命令

### `useradd`

添加基于文件的用户。

```bash
bin/elasticsearch-users useradd <username> [-p, --password <password>] [-r, --roles <roles>]
```

| 选项 | 描述 |
|---|---|
| `-p`, `--password` | 用户密码。未提供时命令会提示输入。 |
| `-r`, `--roles` | 分配给用户的角色名的逗号分隔列表。 |

### `passwd`

更改现有基于文件用户的密码。

```bash
bin/elasticsearch-users passwd <username> [-p, --password <password>] [-b, --batch]
```

| 选项 | 描述 |
|---|---|
| `-p`, `--password` | 新密码。省略时交互式提示输入。 |
| `-b`, `--batch` | 批处理模式；读取输入时不进行交互确认。 |

### `roles`

更改分配给现有基于文件用户的角色。可以**替换**全部现有角色，或向现有角色集**添加**角色。

```bash
bin/elasticsearch-users roles <username> [-r, --roles <roles>] [-a, --add <roles>]
```

| 选项 | 描述 |
|---|---|
| `-r`, `--roles` | **替换**用户现有角色的角色名的逗号分隔列表。 |
| `-a`, `--add` | **添加**到用户现有角色的角色名的逗号分隔列表。 |

### `list`

列出所有基于文件的用户。

```bash
bin/elasticsearch-users list [-v, --verbose]
```

| 选项 | 描述 |
|---|---|
| `-v`, `--verbose` | 显示更多细节，包括角色。 |

### `userdel`

删除现有的基于文件用户。

```bash
bin/elasticsearch-users userdel <username>
```

## 示例

添加带密码和角色的用户：

```bash
bin/elasticsearch-users useradd user1 -p password1 -r r1,r2
```

更改用户密码：

```bash
bin/elasticsearch-users passwd user1 -p newpassword1
```

替换用户的角色：

```bash
bin/elasticsearch-users roles user1 -r r3,r4
```

向用户添加角色（保留现有角色）：

```bash
bin/elasticsearch-users roles user1 -a r5
```

列出所有基于文件的用户：

```bash
bin/elasticsearch-users list
```

删除用户：

```bash
bin/elasticsearch-users userdel user1
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/users-command.html)
