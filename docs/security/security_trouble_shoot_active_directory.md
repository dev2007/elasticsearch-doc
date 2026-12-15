# 用户频繁被 Active Directory 锁定（Users are frequently locked out of Active Directory）

## 症状

- 某些用户频繁被 Active Directory 锁定。

## 解决方法

检查你的 realm 配置；realm 是串行逐个检查的。如果 Active Directory realm 在其他 realm 之前被检查，且某些用户名同时出现在 Active Directory 和另一个 realm 中，其中一个 realm 的有效登录可能导致另一个 realm 的登录失败尝试。

**示例**：

> 例如，如果 `UserA` 同时存在于 Active Directory 和 `file` realm 中，且 Active Directory realm 先被检查、`file` 后被检查，以 `UserA` 身份在 file realm 认证的尝试会先对 Active Directory 认证并失败，然后才在 file realm 成功认证。由于认证在每个请求上都会验证，file realm 中每次 `UserA` 的请求都会检查 Active Directory realm 并失败。这种情况下，虽然认证请求最终成功，Active Directory 上的账户会收到多次失败的登录尝试，该账户可能被临时锁定。

**建议**：

相应地规划 realm 的顺序。

**补充说明**：

> 另请注意，通常不需要定义多个 Active Directory realm 来处理域控制器故障。使用 Microsoft DNS 时，域的 DNS 条目应始终指向可用的域控制器。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trouble-shoot-active-directory.html)
