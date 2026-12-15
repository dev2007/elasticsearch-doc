# 常见 SAML 问题（Common SAML issues）

下面列出一些常见的 SAML 问题及解决提示。

## 1. 匹配不到 SAML realm

**症状**：Kibana 中认证失败，Elasticsearch 日志打印如下错误：

```text
Cannot find any matching realm for [SamlPrepareAuthenticationRequest{realmName=saml1,
assertionConsumerServiceURL=https://my.kibana.url/api/security/saml/callback}]
```

**解决方法**：要发起 SAML 认证，Kibana 需要知道应使用 Elasticsearch 中配置的哪个 SAML realm。可以用 `xpack.security.authc.providers.saml.<provider-name>.realm` 设置在 Kibana 中显式指定 SAML realm 名称，它必须与 Elasticsearch 中配置的 SAML realm 名称一致。

如果出现上述错误，可能意味着 Kibana 配置中 `xpack.security.authc.providers.saml.<provider-name>.realm` 的值有误。请核对其与 Elasticsearch 中所配置 realm 的名称（即配置中 `xpack.security.authc.realms.saml.` 之后的字符串）一致。

## 2. Audience（受众）不匹配

**症状**：Kibana 中认证失败，日志显示 SAML 响应的 Conditions 与所需 audience 不匹配的异常。

**解决方法**：收到了发往另一个 SAML 服务提供者的 SAML 响应。通常意味着 `elasticsearch.yml` 中配置的 SAML 服务提供者 Entity ID（`sp.entity_id`）与 SAML 身份提供者侧配置的不一致。

确保 Elasticsearch 的 saml realm 与 IdP 为服务提供者的 SAML Entity ID 配置了相同的字符串。Elasticsearch 日志中异常前会有一条 INFO 级别的「Audience restriction ... does not match required audience」消息，其中括号内描述两个 audience 标识差异的文本仅在两个字符串相似时显示。

这些字符串按大小写敏感的字符串比较，而非 URL 规范化比较。注意尾部斜杠、端口号等细节。

## 3. 在元数据中找不到 Entity ID

**症状**：日志显示 `Cannot find metadata for entity [your:entity.id] in [metadata.xml]`。

**解决方法**：在配置的元数据文件中找不到 SAML Entity ID 的元数据。

1. 确保使用的 `metadata.xml` 确实是 SAML 身份提供者提供的文件。
2. 确保该文件包含 `<EntityDescriptor>` 元素，且 `entityID` 属性值与 `elasticsearch.yml` 的 saml realm 配置中 `idp.entity_id` 一致。
3. 同样按大小写敏感的字符串比较，而非 URL 规范化比较。

## 4. 无法处理 SAML 认证消息

**症状**：日志显示 `unable to authenticate user [<unauthenticated-saml-user>] for action [cluster:admin/xpack/security/saml/authenticate]`。

**解决方法**：Elasticsearch 未能处理收到的 SAML 认证消息。由于消息无法处理，Elasticsearch 不知道待认证的用户是谁，因此使用 `<unauthenticated-saml-user>` 占位符。要诊断实际问题，必须查看 Elasticsearch 日志中的更多细节。

## 5. 找不到必需的 SAML 属性（principal 映射失败）

**症状**：日志显示 SAML Attribute `[AttributeName0]` for `attributes.principal` not found 的错误，并列出实际收到的属性与 NameID。

**解决方法**：Elasticsearch 未能在 IdP 发送的 SAML 响应中找到必需的 SAML 属性。`attributes.principal` 是必需的用户属性，映射失败则认证失败。

- 如果要映射 NameID，确保期望的 NameID 格式与实际发送的格式一致，参见「特殊属性名称」。
- 如果要映射 SAML 属性但错误消息列表中没有它，可能属性名拼写有误或 IdP 未发送该属性。可以用列表中的另一个属性映射到 principal，或咨询 IdP 管理员确认能否发送所需属性。

## 6. 元数据中缺少 HTTP-Redirect 绑定

**症状**：日志显示 `Cannot find [IDPSSODescriptor]/[HTTP-Redirect] in descriptor`。

**解决方法**：身份提供者的 SAML 元数据不包含 HTTP-Redirect 绑定的 `<SingleSignOnService>` 端点。Elasticsearch 对 SAML 认证请求仅支持 HTTP-Redirect 绑定（不支持 HTTP-POST 绑定）。请咨询 IdP 管理员启用至少一个支持 HTTP-Redirect 绑定的 `<SingleSignOnService>` 并更新 IdP 的 SAML 元数据。

## 7. IdP 返回非成功状态的 SAML 响应

**症状**：日志显示 SAML Response is not a 'success' response，并附带具体状态码。

**解决方法**：SAML 身份提供者认证用户失败并向服务提供者发送了指示失败的 SAML 响应。消息会指出 IdP 认为问题在服务提供者（Elastic Stack）侧还是身份提供者侧，其后的具体状态码通常能指示根本问题。常见状态码（定义于 SAML 2.0 Core 规范 3.2.2.2 节）：

1. **`urn:oasis:names:tc:SAML:2.0:status:AuthnFailed`**：IdP 未能认证用户。Elastic Stack 侧无可排查项，IdP 日志会提供更多信息。
2. **`urn:oasis:names:tc:SAML:2.0:status:InvalidNameIDPolicy`**：IdP 无法按请求的格式发布 NameID。Elasticsearch 构造认证请求时用 `nameid_format` 配置参数设置 `NameIDPolicy` 元素，未设置时默认 `urn:oasis:names:tc:SAML:2.0:nameid-format:transient`。若 IdP 只能返回 persistent 等其他格式，就会返回此错误。可调整 `nameid_format` 以匹配 IdP 能返回的格式，或设为 `urn:oasis:names:tc:SAML:2.0:nameid-format:unspecified` 允许 IdP 返回任意格式。

## 8. SAML 消息的 XML 签名验证失败

**症状**：日志显示 `The XML Signature of this SAML message cannot be validated...`。

**解决方法**：Elasticsearch 未能验证 IdP 发送的 SAML 消息的数字签名。Elasticsearch 使用 IdP 元数据中包含的公钥验证 IdP 用对应私钥创建的签名。失败的可能原因：

1. 最常见原因是使用了错误的元数据文件，其中的公钥与 IdP 实际使用的私钥不对应。
2. IdP 配置变更或密钥轮换后，Elasticsearch 使用的元数据文件未更新。
3. SAML 响应在传输中被篡改，即使密钥正确也无法验证签名。

SAML 数字签名使用的私钥、公钥和自签名 X.509 证书与传输层或 HTTP 层 TLS 所用的密钥和证书**没有任何关系**。此类失败与 `xpack.ssl` 相关配置无关。

## 9. 启用 SAML 后无法使用本地账号密码登录

**症状**：由于启用了 SAML，用户无法在 Kibana 中用本地用户名密码登录。

**解决方法**：如果希望用户在使用 SAML 单点登录的同时也能用本地凭据登录 Kibana，必须在 Kibana 中启用 basic `authProvider`。流程见「SAML 指南」。

## 10. 缺少 SAML 请求 ID（in-response-to 问题）

**症状**：日志显示 `SAML content is in-response-to [...] but expected one of []`，即 Kibana 未传递任何 SAML 请求 ID。

**解决方法**：Elasticsearch 收到与特定 SAML 请求关联的响应，但 Kibana 未显式指定该请求的 ID——通常意味着 Kibana 找不到此前存储 SAML 请求 ID 的用户会话。

确保 Kibana 配置中 `xpack.security.sameSiteCookies` 未设为 `Strict`。根据配置情况，可以依赖默认值或显式设为 `None`。更多信息参见 MDN 的 SameSite cookies 文档。

如果在负载均衡器后部署多个 Kibana 实例，请确保所有实例使用相同的安全配置。

## 启用调试日志

如果上述方法未能解决问题，为 SAML realm 启用额外的调试日志进一步排查。用以下持久化设置启用：

```http
PUT /_cluster/settings
{
  "persistent": {
    "logger.org.elasticsearch.xpack.security.authc.saml": "debug"
  }
}
```

或者，在 `ES_PATH_CONF` 目录的 `log4j2.properties` 配置文件末尾添加：

```properties
logger.saml.name = org.elasticsearch.xpack.security.authc.saml
logger.saml.level = DEBUG
```

更多配置日志级别的信息参见「配置日志级别」。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-saml.html)
