# 因配置文件位置变更导致的故障（Failures due to relocation of the configuration files）

## 症状

- 升级到 Elasticsearch 6.3 或更高版本后，Active Directory 或 LDAP realm 可能停止工作。
- 在 6.4 或更高版本中，Elasticsearch 日志中可能出现提示配置文件位于已弃用位置的消息。

## 解决方法

默认情况下，在 6.2 及更早版本中，安全配置文件位于 `ES_PATH_CONF/x-pack` 目录，其中 `ES_PATH_CONF` 是定义配置目录位置的环境变量。

在 6.3 及更高版本中，config 目录不再包含 `x-pack` 目录。原先存储在该文件夹中的文件（如 `log4j2.properties`、`role_mapping.yml`、`roles.yml`、`users` 和 `users_roles`）现在直接位于 config 目录中。

如果升级到 6.3 或更高版本，旧的安全配置文件仍存在于 `x-pack` 文件夹中。该文件路径已弃用，应把文件移出该文件夹。

在 6.3 及更高版本中，`files.role_mapping` 等设置默认指向 `ES_PATH_CONF/role_mapping.yml`。如果不想使用默认位置，必须相应地更新设置。参见「安全设置」。

文件布局对比：

```text
# 旧版（6.2 及更早）
ES_PATH_CONF/
└── x-pack/
    ├── log4j2.properties
    ├── role_mapping.yml
    ├── roles.yml
    ├── users
    └── users_roles

# 新版（6.3 及以后）
ES_PATH_CONF/
├── log4j2.properties
├── role_mapping.yml
├── roles.yml
├── users
└── users_roles
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-path.html)
