# SQL Workbench/J

可以使用 Elasticsearch JDBC 驱动从 SQL Workbench/J 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- SQL Workbench/J build 125 或更高版本
- Elasticsearch SQL JDBC 驱动

## 添加 Elasticsearch JDBC 驱动

通过主窗口「文件」菜单或连接窗口中的「Manage Drivers」，将 Elasticsearch JDBC 驱动添加到 SQL Workbench/J。在左侧选择 Elasticsearch 配置文件（如果没有，请检查 SQL Workbench/J 版本，或通过左上角空白页按钮在列表中新增条目）。添加 JDBC jar（如果驱动名称尚未自动识别，点击放大镜按钮）。

## 新建连接配置文件

驱动配置好后，通过「文件 > 连接窗口」（或 Alt+C 快捷键）创建新的连接配置文件。选择之前配置的驱动，并使用 JDBC 语法设置集群 URL。通过「Test」按钮验证连接，应出现一切配置正确的确认窗口。

设置完成。

## 执行 SQL 查询

SQL Workbench/J 已准备好通过 SQL 与 Elasticsearch 通信：点击创建的配置文件即可执行语句或探索数据。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-workbench.html)
