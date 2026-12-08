# DbVisualizer

可以使用 Elasticsearch JDBC 驱动从 DbVisualizer 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持。

## 前置条件

- DbVisualizer 13.0 或更高版本
- Elasticsearch SQL JDBC 驱动

> 注意：13.0 之前版本的 DbVisualizer 也可以通过通用的 **Custom** 模板设置 JDBC 驱动来连接 Elasticsearch。

## 设置 Elasticsearch JDBC 驱动

通过「工具 > 驱动管理器」设置 Elasticsearch JDBC 驱动：从左侧边栏选择 **Elasticsearch** 驱动模板以创建新的用户驱动；将驱动下载到本地并检查其可用状态。

## 新建连接

驱动就位后，创建新连接：双击可用驱动列表中的 Elasticsearch 条目，输入连接详情，然后按「连接」，驱动版本（以及集群版本）应显示在「连接消息」下。

## 执行 SQL 查询

设置完成。现在可以使用 DbVisualizer 对 Elasticsearch 运行查询并探索其内容。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-dbvis.html)
