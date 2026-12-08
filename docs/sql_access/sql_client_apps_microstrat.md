# MicroStrategy Desktop

可以使用 Elasticsearch ODBC 驱动从 MicroStrategy Desktop 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- MicroStrategy Desktop 11 或更高版本
- Elasticsearch SQL ODBC 驱动
- 预先配置好的 User DSN 或 System DSN

## 加载数据

启动 MicroStrategy Desktop 后，创建新的 Dossier。在「DATASETS」列中点击「New Data」。在数据源选择窗口中点击「Databases」图标。在「Import from Table - Select」中，点击「DATA SOURCES」旁边的「+」按钮。

选择「DSN Data Sources」，选中配置好的 DSN，并将「Version」设为「Generic DBMS」。输入用户名和密码——即使这些凭据已包含在 DSN 中，该应用仍要求输入，且新输入的值优先。为数据源命名。

选择导入方式，示例中使用「Select Tables」。命名的数据源会出现在「DATA SOURCES」下。点击它会通过 DSN 查询 Elasticsearch 并列出可用表。

选择表并点击「Finish」，然后选择数据访问/加载方式，示例中使用「Connect Live」。最后，从「DATASETS」列中选择要可视化的表列或索引字段。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-microstrat.html)
