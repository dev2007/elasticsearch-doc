# 用户授权（User authorization）

授权（authorization）决定用户能做什么。Elasticsearch 通过角色（role）授予权限，再把角色分配给用户或组。认证成功后，用户只能执行其角色允许的操作。

## 核心概念

- **内置角色（Built-in roles）**：Elasticsearch 提供 `superuser`、`kibana_admin`、`monitoring_user`、`read` 等内置角色，可直接分配。
- **定义角色（Defining roles）**：可以用角色管理 API 或 Kibana 创建自定义角色，指定集群权限、索引权限和应用程序权限。
- **角色限制（Role restriction）**：可以限制角色的适用范围，例如只在某些字段或文档上生效。
- **安全权限（Security privileges）**：权限按集群、索引、应用程序等层级划分。

## 创建角色示例

```http
POST /_security/role/events_reader
{
  "cluster": ["monitor"],
  "indices": [
    {
      "names": ["events-*"],
      "privileges": ["read", "view_index_metadata"]
    }
  ]
}
```

然后把角色分配给用户：

```http
POST /_security/user/kandorra
{
  "password": "changeme",
  "roles": ["events_reader"]
}
```

## 文档级与字段级安全

- **文档级安全（Document level security，DLS）**：限制角色只能看到匹配的文档，通过查询定义。
- **字段级安全（Field level security，FLS）**：限制角色只能访问指定字段，可列出允许或排除的字段。

这两种安全机制可以在角色中同时配置，并适用于搜索、聚合和检索等操作。

## 数据流与别名的权限

可以为数据流和索引别名授予权限。对数据流授予权限会应用于其后备索引；别名权限可用于简化对多索引的授权。

## 用户与组到角色的映射

外部认证系统（如 LDAP、Active Directory、SAML、OIDC、PKI、JWT）中的用户和组可以通过角色映射（role mapping）关联到 Elasticsearch 角色。角色映射可用 API 或 Kibana 管理，但某些外部认证方式不支持基于文件的角色映射。

示例：把某 realm 的用户映射到 `kibana_admin`：

```http
PUT /_security/role_mapping/saml-kibana-admin
{
  "roles": ["kibana_admin"],
  "enabled": true,
  "rules": {
    "field": { "realm.name": "saml1" }
  }
}
```

## 代表其他用户提交请求

受信任用户可以在请求中指定 `es-security-runas-user` 头，代表其他用户执行操作。这需要相应权限配置。

## 授权委托

可以让一个 realm 负责认证，另一个 realm 负责授权（查找角色），通过 `authorization_realms` 配置实现。

## 自定义角色与授权

可以通过角色 API 与角色映射 API 组合出复杂的授权结构，并根据应用程序需求定义 application privileges。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/authorization.html)
