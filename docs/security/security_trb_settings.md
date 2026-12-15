# 某些设置未通过 nodes settings API 返回（Some settings are not returned via the nodes settings API）

## 症状

- 使用 **nodes info API** 检索节点设置时，部分信息缺失。

## 解决方法

这是**有意为之**。某些设置被视为高度敏感：

- 所有 `ssl` 设置
- `ldap` 的 `bind_dn`
- `bind_password`

因此我们过滤这些设置，不通过 **nodes info API** REST 端点暴露它们。

还可以用 `xpack.security.hide_settings` 设置定义应隐藏的其他敏感设置。

**示例**：以下片段隐藏 `ldap1` realm 的 `url` 设置和 `ad1` realm 的所有设置：

```yaml
xpack.security.hide_settings: xpack.security.authc.realms.ldap1.url,
  xpack.security.authc.realms.ad1.*
```

- `xpack.security.authc.realms.ldap1.url` — 只隐藏名为 `ldap1` 的 realm 的 `url` 设置。
- `xpack.security.authc.realms.ad1.*` — 通配符（`*`）隐藏名为 `ad1` 的 realm 的**所有**设置。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/security-trb-settings.html)
