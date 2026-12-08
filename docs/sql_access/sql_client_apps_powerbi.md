# Microsoft Power BI Desktop

可以使用 Elasticsearch ODBC 驱动从 Microsoft Power BI Desktop 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- Microsoft Power BI Desktop 2.63 或更高版本
- Elasticsearch SQL ODBC 驱动
- 预先配置好的 User DSN 或 System DSN（关于如何配置 DSN，请参见配置一节）

## 数据加载

首先选择 ODBC 作为数据来源。启动后，点击「获取数据」按钮（位于「主页」选项卡下），然后点击列表底部的「更多…」。

在新打开的窗口中，滚动到「全部」列表底部并选择 ODBC 条目，然后点击「连接」。

当前窗口会被新的「从 ODBC」窗口取代，需要在其中选择之前配置好的 DSN。

连接后，Power BI 会读取 Elasticsearch 的 catalog 并提供可加载数据的表（索引）列表。点击其中一个表会加载数据预览。

现在勾选所选的表并点击「加载」按钮。Power BI 将加载并分析数据，填充可用列的列表，随后即可用这些列构建所需的可视化内容。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-powerbi.html)
