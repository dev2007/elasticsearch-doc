# SQuirreL SQL

可以使用 Elasticsearch JDBC 驱动从 SQuirreL SQL 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- SQuirreL SQL 4.0.0 或更高版本
- Elasticsearch SQL JDBC 驱动

## 添加 Elasticsearch JDBC 驱动

要添加 Elasticsearch JDBC 驱动，使用「Windows > View Drivers」菜单（或 Ctrl+Shift+D 快捷键）。在左侧「Drivers」面板中选择 Elasticsearch 配置文件（如果没有，请检查 SQuirreL SQL 版本，或通过左上角的「+」按钮在列表中新增条目）。

选择「Extra Class Path」选项卡并添加 JDBC jar。为连接命名，并点击「List Drivers」以便在类名未自动填充时填入。驱动现在应出现在列表中，名称旁带有蓝色对勾。

## 为 Elasticsearch 添加别名

使用新驱动添加新连接，在 SQuirreL 术语中称为别名。在左侧选择「Aliases」面板并点击「+」号。为别名命名并选择之前添加的 Elasticsearch 驱动。

设置完成。可以点击「Test Connection」进行复核。

## 执行 SQL 查询

连接会自动打开（如果之前已创建，只需在「Alias」面板中点击「Connect」）。现在 SQuirreL SQL 可以向 Elasticsearch 发出 SQL 命令。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-squirrel.html)
