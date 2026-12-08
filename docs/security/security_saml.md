# 在 Elastic Stack 上配置 SAML 单点登录（Configuring SAML single-sign-on）

SAML 单点登录是订阅功能。Elastic Stack 支持以 SAML 2.0 Web Browser SSO 方式接入 Kibana，Elasticsearch 作为后端服务。在 SAML 术语中，Elastic Stack 是服务提供方（SP），身份提供方（IdP）负责处理凭据并认证用户。

## 工作原理

- IdP 认证用户并签发 SAML 断言；
- Elastic Stack 作为 SP；
- Kibana 发起并协调基于浏览器的 SSO 流程；
- Elasticsearch 验证 SAML 断言并签发会话令牌；
- 必须先在 IdP 中把 Elastic Stack 注册为 SP，再配置 Elasticsearch 和 Kibana 信任并与 IdP 通信。

启用 SAML 后，未认证用户默认被重定向到 IdP 登录页。SAML 浏览器 SSO 不适合标准 REST 客户端，因此如果为 Kibana 配置了 SAML，还应为 API 访问配置另一个 realm（如 native realm）。SAML 支持单点登出（SLO），在 IdP 支持时同时结束 Kibana 与 IdP 会话。

## 前置条件

- IdP 至少支持 SAML 2.0 Web Browser SSO；已测试 ADFS、Microsoft Entra ID 和 Okta。
- 需要 IdP 的标准 XML 元数据文档（HTTPS URL 或本地文件），其中应包含：
  - `<EntityDescriptor>`，其 `entityID` 与 `idp.entity_id` 匹配；
  - `<IDPSSODescriptor>`，支持 SAML 2.0 协议；
  - 至少一个用于签名的 `<KeyDescriptor>`；
  - HTTP-Redirect 绑定的 `<SingleSignOnService>`；
  - 支持 SLO 时还需要 HTTP-Redirect 绑定的 `<SingleLogoutService>`。
- 自管集群必须启用 Elasticsearch HTTP 接口的 HTTPS 和 token service：

```yaml
xpack.security.authc.token.enabled: true
```

## 配置步骤

### 1. 配置 IdP

在 IdP 中把 Elastic Stack 注册为 SAML 服务提供方：

- ACS URL：`https://kibana.example.com/api/security/saml/callback`
- entity ID：建议使用 Kibana 基础 URL，如 `https://kibana.example.com`
- logout URL（如支持 SLO）：`https://kibana.example.com/logout`
- 确定 IdP 在断言中提供的用户名和组等属性。

### 2. 在 Elasticsearch 中创建 SAML realm

```yaml
xpack.security.authc.realms.saml.saml1:
  order: 2
  idp.metadata.path: "saml/idp-metadata.xml"
  idp.entity_id: "https://idp.example.com/"
  sp.entity_id: "https://kibana.example.com"
  sp.acs: "https://kibana.example.com/api/security/saml/callback"
  sp.logout: "https://kibana.example.com/logout"
  attributes.principal: "urn:oid:0.9.2342.19200300.100.1.1"
  attributes.groups: "urn:oid:1.3.6.1.4.1.5923.1.5.1."
```

- `order`：realm 优先级，数字越小优先级越高；建议 SSO realm 的优先级低于密码类 realm。
- `idp.metadata.path`：IdP 元数据路径或 HTTPS URL，Elasticsearch 会监控并重新加载变更。
- `idp.entity_id`：必须与元数据中的 `entityID` 完全一致（区分大小写）。
- `sp.entity_id`：Kibana 的唯一 URI，必须与 IdP 中配置的 entity ID 一致。
- `sp.acs`：Kibana 的 ACS URL，必须能从用户浏览器访问；若 Kibana 在反向代理后，应使用公开 URL。
- `sp.logout`：Kibana 的单一登出 URL，SLO 必需。
- `attributes.principal`：用作 Elasticsearch 用户名的 SAML 属性；若 IdP 使用 `NameID`，设为 `nameid`。
- `attributes.groups`：用于组成员身份和角色映射的 SAML 属性。

### 3. 配置 Kibana

```yaml
xpack.security.authc.providers:
  saml.saml1:
    order: 0
    realm: "saml1"
```

要同时支持 SSO 与用户名密码登录：

```yaml
xpack.security.authc.providers:
  saml.saml1:
    order: 0
    realm: "saml1"
    description: "Log in with SSO"
  basic.basic1:
    order: 1
```

### 4. 配置角色映射

SAML 只负责认证，不授予访问权限。必须通过 Kibana 或角色映射 API 把 SAML 用户或组映射到 Elasticsearch 角色。可按 realm 映射：

```http
PUT /_security/role_mapping/saml-all-users
{
  "roles": ["example_role"],
  "enabled": true,
  "rules": {
    "field": { "realm.name": "saml1" }
  }
}
```

也可按组映射：

```http
PUT /_security/role_mapping/saml-finance
{
  "roles": ["finance_data"],
  "enabled": true,
  "rules": {
    "all": [
      { "field": { "realm.name": "saml1" } },
      { "field": { "groups": "finance-team" } }
    ]
  }
}
```

### 5. 测试

用浏览器打开 Kibana，确认跳转到 IdP 登录页，认证后返回 Kibana。可用以下请求验证身份与角色：

```http
GET /_security/_authenticate
```

## 高级配置

- **签名与加密**：根据 IdP 要求，用 X.509 证书配置 SAML realm，支持 PEM、PKCS#12、JKS。
- **单点登出**：当 IdP 元数据包含 `<SingleLogoutService>`、IdP 释放 `NameID`、配置了 `sp.logout` 且未把 `idp.use_single_logout` 设为 `false` 时，默认启用 SLO。
- **认证上下文**：`req_authn_context_class_ref` 可指定所需认证方式，如智能卡或 X.509。
- **生成 SP 元数据**：可用 SAML SP metadata API 或 `bin/elasticsearch-saml-metadata --realm saml1` 生成。
- **多 Kibana 实例**：多个实例使用同一 URL（负载均衡）时共用一个 SAML realm；每个实例 URL 不同时各需独立 realm。
- **无 Kibana 的 SAML**：自定义 Web 应用可用 SAML REST API 实现认证流程。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/saml-guide-stack.html)
