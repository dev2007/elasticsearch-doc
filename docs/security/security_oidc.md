# 使用 OpenID Connect 配置单点登录（Configuring SSO using OpenID Connect）

OpenID Connect（OIDC）realm 让 Elasticsearch 作为依赖方（Relying Party，RP），并为 Kibana 提供单点登录。

## 范围与限制

- 面向交互式浏览器认证，不适合作为标准 REST 客户端的认证 realm。
- 如果为 Kibana 配置了 OIDC，还应在认证链中配置另一个 realm（如 native realm）供 API 访问。
- 自定义 Web 应用可以使用 OIDC REST API；非交互服务应考虑 JWT realm。

## 前置条件

- 已配置 OpenID Connect Provider（OP），并在 OP 中把 Elastic Stack 注册为 RP。
- 自管集群必须启用 HTTP TLS 和 token service。启用 TLS 时 token service 会自动启用，也可显式设置：

```yaml
xpack.security.authc.token.enabled: true
```

## 在 OP 中注册 RP

常见注册值：

- RP 名称：任意标识；
- Redirect URI：
  - 授权码流程：`${kibana-url}/api/security/oidc/callback`
  - 隐式流程：`${kibana-url}/api/security/oidc/implicit`
- OP 分配 Client Identifier 和 Client Secret。
- Elasticsearch 中配置的 redirect URI 必须与 OP 中注册的完全一致。
- OP 应在 `<issuer>/.well-known/openid-configuration` 发布 discovery 元数据。

## 创建 OIDC realm

```yaml
xpack.security.authc.realms.oidc.oidc1:
  order: 2
  rp.client_id: "the_client_id"
  rp.response_type: code
  rp.redirect_uri: "<kibana-example-url>:5601/api/security/oidc/callback"
  op.issuer: "<op-example-url>"
  op.authorization_endpoint: "<op-example-url>/oauth2/v1/authorize"
  op.token_endpoint: "<op-example-url>/oauth2/v1/token"
  op.jwkset_path: oidc/jwkset.json
  op.userinfo_endpoint: "<op-example-url>/oauth2/v1/userinfo"
  op.endsession_endpoint: "<op-example-url>/oauth2/v1/logout"
  rp.post_logout_redirect_uri: "<kibana-example-url>:5601/security/logged_out"
  claims.principal: sub
  claims.groups: "<example-url>/claims/groups"
```

关键设置：

- `order`：认证链中的位置，允许 2 到 100，通常为 2。
- `rp.client_id`：OP 分配的客户端 ID。
- `rp.response_type`：`code`（授权码流程，首选）、`id_token token`（带访问令牌的隐式流程）或 `id_token`（不带访问令牌的隐式流程）。
- `rp.redirect_uri`：浏览器在 OP 认证后重定向的地址，必须与 OP 注册值完全一致。
- `op.issuer`：OP 的发行者标识，通常区分大小写。
- `op.authorization_endpoint`、`op.token_endpoint`、`op.userinfo_endpoint`、`op.endsession_endpoint`：OP 的各端点。
- `op.jwkset_path`：用于验证令牌的 JWKS 路径或 URL。
- `rp.post_logout_redirect_uri`：单点登出成功后重定向的地址，不能触发新的认证流程。
- `claims.principal`：映射到 Elasticsearch 用户名的 claim，必需。
- `claims.groups`：映射到组身份的 claim，推荐。

## 存储 client secret

把 OP 分配的 client secret 加入 Elasticsearch keystore，而不是明文写入 `elasticsearch.yml`：

```text
xpack.security.authc.realms.oidc.oidc1.rp.client_secret
```

在 Elastic Cloud Hosted 和 ECE 中，加入 secret 后如果 OIDC 配置未完成，部署重启会失败；可删除该设置回滚。

## 证书信任

Elasticsearch 需要信任 OP 的 TLS 证书以进行后台通信（换取令牌、UserInfo 请求、获取 JWKS）。如果 OP 使用私有 CA，可配置：

```yaml
xpack.security.authc.realms.oidc.oidc1:
  order: 1
  ssl.certificate_authorities: ["/oidc/company-ca.pem"]
```

## Claim 映射

OIDC claim 来自 ID Token 和（配置后）UserInfo 响应；Elasticsearch **不**从访问令牌读取 claim，访问令牌只用于调用 UserInfo。常用 scope 包括必需的 `openid`，以及 `profile`、`email`。

可映射到：

- `principal`（必需）：用户名；
- `groups`（推荐）：角色映射用的组；
- `name`、`mail`、`dn`（可选）。

可以用 `claim_patterns` 提取部分 claim 值，例如用邮箱本地部分作为用户名：

```yaml
xpack.security.authc.realms.oidc.oidc1:
  claims.principal: email_verified
  claim_patterns.principal: "^([^@]+)@staff\\.example\\.com$"
```

正则的小错误可能导致冒充，例如漏掉结尾 `$` 会接受 `admin@staff.example.com.attacker.net`。

## 角色映射

OIDC 认证本身不授予访问权限。可以用 Kibana 角色映射页或角色映射 API 分配角色，不能使用角色映射文件。

按 realm 映射：

```http
POST /_security/role_mapping/CLOUD_OIDC_TO_KIBANA_ADMIN
{
  "enabled": true,
  "roles": ["kibana_admin"],
  "rules": {
    "field": { "realm.name": "oidc-realm-name" }
  },
  "metadata": { "version": 1 }
}
```

按组映射：

```http
PUT /_security/role_mapping/oidc-finance
{
  "roles": ["finance_data"],
  "enabled": true,
  "rules": {
    "all": [
      { "field": { "realm.name": "oidc1" } },
      { "field": { "groups": "finance-team" } }
    ]
  }
}
```

## 可选功能

- **第三方发起的 SSO**：OP 或其他受信任方可以发起登录。
- **RP 发起的登出**：由 `op.endsession_endpoint` 和 `rp.post_logout_redirect_uri` 控制。

## 配置 Kibana

```yaml
xpack.security.authc.providers:
  oidc.oidc1:
    order: 0
    realm: "oidc1"
```

要同时支持用户名密码登录：

```yaml
xpack.security.authc.providers:
  oidc.oidc1:
    order: 0
    realm: "oidc1"
    description: "Log in with my OpenID Connect"
  basic.basic1:
    order: 1
```

## 无 Kibana 使用 OIDC

自定义 Web 应用可充当认证代理，用 OIDC REST API 完成流程。应用需要一个具有 `manage_oidc` 和 `manage_token` 权限的服务账号，依次调用：

```http
POST /_security/oidc/prepare
{"realm": "oidc1"}
```

把返回的 `state` 和 `nonce` 保存在用户会话中，重定向浏览器到 `redirect`；回调后调用：

```http
POST /_security/oidc/authenticate
{
  "redirect_uri": "https://oidc-kibana.elastic.co:5603/api/security/oidc/callback?code=...&state=...",
  "state": "...",
  "nonce": "...",
  "realm": "oidc1"
}
```

Elasticsearch 返回可用于 Bearer 认证的 Elasticsearch 访问令牌和刷新令牌。登出时调用：

```http
POST /_security/oidc/logout
{"token": "...", "refresh_token": "..."}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/oidc-guide.html)
