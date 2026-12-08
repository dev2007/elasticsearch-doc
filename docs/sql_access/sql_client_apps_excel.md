# Microsoft Excel

可以使用 Elasticsearch ODBC 驱动从 Microsoft Excel 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- Microsoft Office 2016 或更高版本
- Elasticsearch SQL ODBC 驱动
- 预先配置好的 User DSN 或 System DSN（关于如何配置 DSN，请参见配置一节）

## 将数据加载到电子表格

首先需要选择 ODBC 作为数据来源。点击「数据」选项卡，然后点击「新建查询」按钮，在下拉菜单中展开「从其他源」，选择「从 ODBC」。

此时会打开一个新窗口，下拉菜单中填充了 Excel 在系统上找到的 DSN。选择配置为连接到 Elasticsearch 实例的 DSN，然后按「确定」。

接下来会打开一个新窗口，要求输入连接凭据。即使 Elasticsearch 实例没有启用安全功能，Excel 也可能要求输入用户名；此时提供随意的用户名且不填密码不会影响连接。但请注意 Excel 会缓存这些凭据（因此如果确实启用了安全功能，第二次不会再提示输入）。

填写用户名和密码，然后按「连接」。

连接后，Excel 会读取 Elasticsearch 的 catalog 并提供可加载数据的表（索引）列表。点击其中一个表会加载数据预览。

现在点击「加载」按钮，Excel 会把该表中的所有数据加载到电子表格中。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-excel.html)
