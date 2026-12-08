# Tableau Server

使用 Elasticsearch JDBC 驱动和专用的 Elasticsearch Tableau Connector，从 Tableau Server 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- Tableau Server 2019.4 或更高版本
- Elasticsearch SQL JDBC 驱动
- Elasticsearch Connector for Tableau

## 加载数据

首先，将 JDBC 驱动移动或下载到 Tableau Server 驱动目录：

- Windows：`C:\Program Files\Tableau\Drivers`
- Mac：`/Users/[user]/Library/Tableau/Drivers`

将 Elasticsearch Connector for Tableau 移动到 Tableau Server 连接器目录。要找到该目录的位置，请参阅 Tableau Server 文档或使用 TSM 命令行界面。

重启 Tableau Server。

要将数据加载到工作簿，请从「数据」菜单或图标添加新数据源。在「连接到数据」对话框的「连接器」选项卡中，选择「Elasticsearch by Elastic」。

输入 Elasticsearch 实例的信息，然后点击「Sign In」。

在主窗口中，选择 Elasticsearch 实例作为数据库，然后选择要加载的表。最后生成报表。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-tableau-server.html)
