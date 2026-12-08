# 保护 Elastic Stack 安全（Secure the Elastic Stack）

Elastic Stack 由许多部分组成：组成集群的 Elasticsearch 节点，以及与集群通信的 Logstash 实例、Kibana 实例、Beats agent 和客户端。要保护集群安全，应遵循 Elasticsearch 安全原则。

第一条原则是启用安全功能运行 Elasticsearch。配置安全可能很复杂，因此 Elastic 让新集群默认启用并配置好安全：启动 Elasticsearch 即自动启用密码保护、用 TLS 保护节点间通信，并加密 Elasticsearch 与 Kibana 之间的连接。

如果是已有的非安全集群，或希望自行管理安全，可以手动启用和配置安全，以保护 Elasticsearch 集群及与其通信的客户端。还可以实现额外安全措施，如基于角色的访问控制、IP 过滤和审计。

启用安全可通过以下方式保护集群：

- 通过密码保护、基于角色的访问控制和 IP 过滤防止未授权访问；
- 通过 SSL/TLS 加密保持数据完整性；
- 维护审计记录，了解谁在集群及其数据上做了什么。

如果要在启用 FIPS 140-2 的 JVM 中运行 Elasticsearch，请参见 FIPS 140-2。

## 防止未授权访问

要防止未授权访问，需要一种认证用户的方式，验证用户确实是其声称的身份。Elasticsearch 安全特性提供独立的认证机制，可快速为集群加上密码保护。如果组织已用 LDAP、Active Directory 或 PKI 管理用户，安全功能可与这些系统集成完成认证。

很多情况下仅认证还不够，还需要控制用户能访问哪些数据、执行什么任务。可以把访问权限分配给角色，再把角色分配给用户。通过这种基于角色的访问控制（RBAC），可以限制用户只对 `events` 索引执行读操作，并禁止访问其他索引。

安全功能还可以基于 IP 过滤限制能连接到集群的节点和客户端，可以阻止或允许特定 IP 地址、子网或 DNS 域，控制集群的网络级访问。

## 保持数据完整性与机密性

安全的关键部分是保护机密数据。Elasticsearch 内置了防止意外数据丢失和损坏的保护，但无法阻止蓄意篡改或数据截获。Elastic Stack 安全功能用 TLS 保持数据完整性，并通过加密集群内外通信提供机密性。还可以提高加密强度以获得更强保护。

## 维护审计记录

保持系统安全需要警惕。通过 Elastic Stack 安全功能维护审计记录，可以清楚看到谁在访问集群以及做了什么。可以配置审计级别，决定记录哪些类型的事件，包括失败的认证尝试、用户访问被拒、节点连接被拒等。分析访问模式和失败尝试可以洞察攻击企图和数据泄露；保存可审计的活动日志也有助于诊断运维问题。

## 子页面

- [用户认证](./security_authentication)
- [配置 SAML 单点登录](./security_saml)
- [使用 OpenID Connect 配置单点登录](./security_oidc)
- [用户授权](./security_authorization)
- [启用审计日志](./security_auditing)
- [使用 IP 过滤限制连接](./security_ip_filtering)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/secure-cluster.html)
