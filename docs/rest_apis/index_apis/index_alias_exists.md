# 别名存在 API（Alias exists API）

检查[别名](/rest_apis/index_apis/aliases)是否存在。

## 示例请求

```http
HEAD _alias/my-alias
```

## 请求

```text
HEAD _alias/<alias>
```

```text
HEAD <target>/_alias/<alias>
```

## 前提条件

- 如果启用了 Elasticsearch 安全功能，你必须拥有该别名的 `view_index_metadata` 或 `manage` [索引权限](/security/authorization)（security-privileges）。如果指定了 target，你还必须拥有该目标的 `view_index_metadata` 或 `manage` 索引权限。

## 路径参数

- `<alias>`

  （可选，字符串）要检查的别名的逗号分隔列表。支持通配符（`*`）。

- `<target>`

  （可选，字符串）用于限制请求的数据流或索引的逗号分隔列表。支持通配符（`*`）。要指向所有数据流和索引，省略此参数或使用 `*` 或 `_all`。

## 查询参数

- `expand_wildcards`

  （可选，字符串）通配符模式可匹配的索引类型。如果请求可以指向数据流，此参数决定通配符表达式是否匹配隐藏数据流。支持逗号分隔值，如 `open,hidden`。有效值：

  - `all` — 匹配任何数据流或索引，包括隐藏的。
  - `open` — 匹配打开的非隐藏索引，也匹配任何非隐藏数据流。
  - `closed` — 匹配关闭的非隐藏索引，也匹配任何非隐藏数据流。数据流不能关闭。
  - `hidden` — 匹配隐藏数据流和隐藏索引。必须与 `open`、`closed` 或两者组合。
  - `none` — 不接受通配符模式。

  默认 `all`。

- `ignore_unavailable`

  （可选，布尔值）如果为 `false`，`<target>` 中包含缺失数据流或索引的请求返回错误。默认 `false`。

- `local`

  （可选，布尔值）如果为 `true`，请求仅从本地节点获取信息。默认 `false`，表示从主节点获取信息。

## 响应码

- `200` — 所有指定的别名都存在。
- `404` — 一个或多个指定的别名不存在。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/indices-alias-exists.html)
