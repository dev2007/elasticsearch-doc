# 摄取处理器参考（Ingest processor reference）

[摄取管道](/ingest_pipelines/ingest_pipelines)由一系列处理器组成，在文档摄取到索引时按序应用于文档。每个处理器执行特定任务，如过滤、转换或丰富数据。

每个后续处理器依赖前一个处理器的输出，因此处理器的顺序很重要。所有处理器应用完成后，修改后的文档被索引到 Elasticsearch。

Elasticsearch 包含 40 多个可配置处理器。本节的子页面包含每个处理器的参考文档。要获取可用处理器列表，使用 [nodes info](/rest_apis/cluster_apis/nodes_info) API。

### REST 示例

```console
GET _nodes/ingest?filter_path=nodes.*.ingest.processors
```

## 按类别划分的摄取处理器

我们在此页面按类别整理了可用处理器并概述其功能，帮助你为用例找到合适的处理器。

- 数据丰富处理器
- 数据转换处理器
- 数据过滤处理器
- 管道处理处理器
- 数组/JSON 处理处理器

## 数据丰富处理器

### 通用目标

- **`append` 处理器** — 向字段追加值。
- **`date_index_name` 处理器** — 基于日期或时间戳字段把文档指向正确的时间序列索引。
- **`enrich` 处理器** — 用另一个索引的数据丰富文档。

  关于如何使用 `enrich` 处理器在摄取时把现有索引的数据添加到传入文档的详细示例，参见「丰富你的数据」。
- **`inference` 处理器** — 使用机器学习对文本字段分类和打标签。

### 特定目标

- **`attachment` 处理器** — 解析并索引二进制数据，如 PDF 和 Word 文档。
- **`circle` 处理器** — 把位置字段转换为 Geo-Point 字段。
- **`community_id` 处理器** — 为网络流数据计算 Community ID。
- **`fingerprint` 处理器** — 计算文档内容的哈希。
- **`geo_grid` 处理器** — 把网格瓦片或单元格的 geo-grid 定义转换为描述其形状的边界框或多边形。
- **`geoip` 处理器** — 从 Maxmind 数据库添加 IPv4 或 IPv6 地址的地理位置信息。
- **`ip_location` 处理器** — 从 IP 地理位置数据库添加 IPv4 或 IPv6 地址的地理位置信息。
- **`network_direction` 处理器** — 给定源 IP 地址、目标 IP 地址和内部网络列表，计算网络方向。
- **`registered_domain` 处理器** — 从完全限定域名（FQDN）提取注册域名（也称有效顶级域名或 eTLD）、子域和顶级域名。
- **`set_security_user` 处理器** — 从当前认证用户设置用户相关详情（如 `username`、`roles`、`email`、`full_name`、`metadata`、`api_key`、`realm` 和 `authentication_type`）。
- **`uri_parts` 处理器** — 解析 URI 字符串并把其组件提取为对象。
- **`urldecode` 处理器** — 对字符串进行 URL 解码。
- **`user_agent` 处理器** — 解析 user-agent 字符串提取 web 客户端信息。

## 数据转换处理器

### 通用目标

- **`convert` 处理器** — 把当前摄取文档中的字段转换为其他类型，例如把字符串转换为整数。
- **`dissect` 处理器** — 从文档中的单个文本字段提取结构化字段。与 [grok 处理器](/ingest_pipelines/processors/grok)不同，dissect 不使用正则表达式，因此更简单且通常更快。
- **`grok` 处理器** — 使用支持可重用别名声式的 [Grok](/ingest_pipelines/grok) 正则表达式方言，从文档中的单个文本字段提取结构化字段。
- **`gsub` 处理器** — 应用正则表达式和替换来转换字符串字段。
- **`redact` 处理器** — 使用 Grok 规则引擎遮蔽输入文档中匹配给定 Grok 模式的文本。
- **`rename` 处理器** — 重命名现有字段。
- **`set` 处理器** — 为字段设置值。

### 特定目标

- **`bytes` 处理器** — 把人类可读的字节值转换为字节数（例如 `1kb` 变为 `1024`）。
- **`csv` 处理器** — 从文本字段提取单行 CSV 数据。
- **`date` 处理器** — 提取并转换日期字段。
- **`dot_expand` 处理器** — 把带点的字段展开为对象字段。
- **`html_strip` 处理器** — 从字段移除 HTML 标签。
- **`join` 处理器** — 用分隔符把数组的每个元素连接为单个字符串。
- **`kv` 处理器** — 解析包含键值对的消息（或特定事件字段）。
- **`lowercase` 处理器** 与 **`uppercase` 处理器** — 把字符串字段转换为小写或大写。
- **`split` 处理器** — 把字段拆分为值数组。
- **`trim` 处理器** — 去除字段中的空白。

## 数据过滤处理器

- **`drop` 处理器** — 丢弃文档且不抛出任何错误。
- **`remove` 处理器** — 从文档移除字段。

## 管道处理处理器

- **`fail` 处理器** — 抛出异常。适用于预期管道会失败并希望向请求者传递特定消息的场景。
- **`pipeline` 处理器** — 执行另一个管道。
- **`reroute` 处理器** — 把文档重新路由到另一个目标索引或数据流。
- **`terminate` 处理器** — 终止当前摄取管道，不再运行后续处理器。

## 数组/JSON 处理处理器

- **`for_each` 处理器** — 对数组或对象的每个元素运行摄取处理器。
- **`json` 处理器** — 把 JSON 字符串转换为结构化 JSON 对象。
- **`script` 处理器** — 对传入文档运行内联或存储的脚本。脚本在 painless `ingest` 上下文中运行。
- **`sort` 处理器** — 按升序或降序排列数组元素。

## 添加额外处理器

可以把额外处理器作为插件安装。

必须在集群的所有节点上安装插件处理器。否则 Elasticsearch 将无法创建包含该处理器的管道。

通过在 `elasticsearch.yml` 中设置 `plugin.mandatory` 把插件标记为强制。未安装强制插件时节点将无法启动。

```yaml
plugin.mandatory: my-ingest-plugin
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/processors.html)（正文取自 8.17 版补全）
