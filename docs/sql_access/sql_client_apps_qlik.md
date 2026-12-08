# Qlik Sense Desktop

可以使用 Elasticsearch ODBC 驱动从 Qlik Sense Desktop 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- Qlik Sense Desktop November 2018 或更高版本
- Elasticsearch SQL ODBC 驱动
- 预先配置好的 User DSN 或 System DSN（关于如何配置 DSN，请参见配置一节）

## 加载数据

要使用 Elasticsearch SQL ODBC 驱动将数据加载到 Qlik Sense Desktop，请依次执行以下步骤：

1. 创建新应用：启动应用后，首先点击「Create new app」按钮。
2. 命名应用，然后打开它。
3. 向应用添加数据：在新创建的应用中开始配置数据来源。
4. 从 ODBC 加载：在可选来源中点击 ODBC 图标。
5. 选择 DSN：在「Create new connection (ODBC)」对话框中，点击之前为 Elasticsearch 实例配置的 DSN 名称。如果实例启用了认证且凭据未包含在 DSN 中，请在相应字段输入用户名和密码，然后按「Create」。
6. 选择源表：应用现在会连接 Elasticsearch 实例并查询 catalog 信息，显示可加载数据的表列表。
7. 可视化数据：点击「Add data」按钮并自定义数据可视化。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-qlik.html)
