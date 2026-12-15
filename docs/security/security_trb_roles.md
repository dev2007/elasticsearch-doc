# 授权异常（Authorization exceptions）

## 症状

- 我配置了合适的角色和用户，但仍然收到授权异常。
- 我可以通过 LDAP 认证，但仍然收到授权异常。

## 解决方法

### 1. 验证角色名与 `roles.yml` 中定义的角色匹配

可以用 `elasticsearch-users` 工具列出所有用户。任何未知角色都标有 `*`。

```bash
bin/elasticsearch-users list
rdeniro        : admin
alpacino       : power_user
jacknich       : monitoring,unknown_role*
```

`unknown_role` 在 `roles.yml` 中未找到。

有关此命令的更多信息，参见 elasticsearch-users 命令。

### 2. 如果你是通过 LDAP 认证

多个配置选项可能导致此错误：

#### 组识别

组通过 LDAP 搜索或用户的「memberOf」属性定位。此外，如果关闭了子树搜索，则只搜索一层深。所有选项参见 LDAP realm 设置。这里的选项很多，坚持使用默认值并不能适用于所有场景。

#### 组到角色的映射

`role_mapping.yml` 文件或该文件的位置可能配置错误。更多信息参见「安全文件」。

#### 角色定义

角色定义可能缺失或无效。

### 启用调试日志进一步排查

为帮助排查这些可能性，启用额外的日志记录。可以通过配置以下持久设置启用调试日志：

```http
PUT /_cluster/settings
{
  "persistent": {
    "logger.org.elasticsearch.xpack.security.authc": "debug"
  }
}
```

也可以在 `ES_PATH_CONF` 目录的 `log4j2.properties` 配置文件末尾添加以下行：

```properties
logger.authc.name = org.elasticsearch.xpack.security.authc
logger.authc.level = DEBUG
```

更多配置日志级别的信息参见「配置日志级别」。

**结果**：成功的认证应产生列出组和角色映射的调试语句。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/security-trb-roles.html)
