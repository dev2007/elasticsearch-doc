# DBeaver

可以使用 Elasticsearch JDBC 驱动从 DBeaver 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- DBeaver 6.0.0 或更高版本
- Elasticsearch SQL JDBC 驱动

## 新建连接

通过菜单「文件 > 新建 > 数据库连接」或直接在「数据库连接」面板创建新的连接。

## 选择 Elasticsearch 类型

从可用的连接类型中选择 Elasticsearch 类型。

## 指定 Elasticsearch 集群信息

正确配置 Elasticsearch SQL 连接。

## 验证驱动版本

通过「编辑驱动设置」按钮确保使用了正确的 JDBC 驱动版本。

DBeaver 知道 Elasticsearch JDBC 的 Maven 仓库，因此只需下载/更新构件或新增一个构件即可。如果无法使用 Elasticsearch Maven 仓库，也可以改为添加本地文件。

更换驱动时，务必点击底部的「查找类」按钮——驱动类通常会自动选出，但这一步可确认驱动 jar 被正确找到且没有损坏。

## 测试连通性

驱动版本和设置就位后，使用「测试连接」检查一切是否正常。如果一切正常，会看到一个确认窗口，显示驱动版本和 Elasticsearch SQL 版本。

点击「完成」，新的 Elasticsearch 连接会出现在「数据库连接」面板中。DBeaver 现已配置为可与 Elasticsearch 通信。

## 连接到 Elasticsearch

只需点击 Elasticsearch 连接，即可开始查询和探索 Elasticsearch。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-dbeaver.html)
