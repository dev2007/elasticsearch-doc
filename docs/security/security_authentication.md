# 用户认证（User authentication）

认证（authentication）用于识别个体。要访问受限制资源，用户必须证明自己的身份，例如通过密码、凭据或其他方式（通常称为认证令牌）。Elastic Stack 通过识别请求背后的用户并验证其声称的身份来认证用户。认证过程由一个或多个称为 realm 的认证服务处理。

## 认证方式

- **内置用户（Built-in users）**：Elasticsearch 提供若干内置用户，如 `elastic`、`kibana` 等，用于引导和内部通信。
- **服务账号（Service accounts）**：供应用或服务使用的专用账号。
- **内部用户（Internal users）**：由 Elasticsearch 直接管理的用户，可通过 API 或 Kibana 添加、删除、分配角色和修改密码。
- **基于令牌的认证服务（Token-based authentication services）**：用令牌换取或验证身份。
- **用户配置文件（User profiles）**：存储用户偏好和元数据。
- **Realm（认证域）**：解析并认证用户，支持多种后端。
- **Realm 链（Realm chains）**：按顺序尝试多个 realm。
- **安全域（Security domains）**：把用户映射到不同安全上下文。

## 支持的 Realm 类型

- Active Directory 用户认证
- 文件用户认证
- LDAP 用户认证
- Native（原生）用户认证
- OpenID Connect 认证
- PKI 用户认证
- SAML 认证
- Kerberos 认证
- JWT 认证

还可以与其他认证系统集成、启用匿名访问、在没有认证的情况下查找用户，以及控制用户缓存。

## 单点登录

可以配置 SAML 单点登录和 OpenID Connect 单点登录，把 Elastic Stack 接入组织的身份提供方。

## 子页面

- [配置 SAML 单点登录](./security_saml)
- [使用 OpenID Connect 配置单点登录](./security_oidc)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/setting-up-authentication.html)
