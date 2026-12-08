# 脚本（Scripting）

借助脚本，可以在 Elasticsearch 中求值自定义表达式。例如，可以使用脚本返回计算得到的值作为字段，或为查询计算自定义评分。

默认脚本语言是 Painless。也可以使用额外的语言插件运行用其他语言编写的脚本。在任何支持脚本的地方都可以指定脚本语言。

## 可用脚本语言

Painless 专为 Elasticsearch 构建，可用于脚本 API 的任何用途，灵活性最高。其他语言灵活性较低，但在特定场景下很有用。

| 语言 | 沙箱 | 必需插件 | 用途 |
|---|---|---|---|
| painless | 是 | 内置 | 专为 Elasticsearch 构建 |
| expression | 是 | 内置 | 快速自定义排序和打分 |
| mustache | 是 | 内置 | 模板 |
| java | 否 | 由你编写 | 专家级 API |

## 子页面

- [如何编写脚本](./scripting_using)
  - [脚本、缓存与搜索速度](./scripting_speed)
- [访问文档字段和特殊变量](./scripting_fields)
- [脚本与安全](./scripting_security)
- [Painless 脚本语言](./scripting_painless)
- [Lucene expressions 语言](./scripting_expression)
- [使用脚本引擎编写高级脚本](./scripting_engine)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting.html)
