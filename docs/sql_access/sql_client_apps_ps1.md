# Microsoft PowerShell

可以使用 Elasticsearch ODBC 驱动从 Microsoft PowerShell 访问 Elasticsearch 数据。

Elastic 不认可、推广或为此应用提供支持；如需此产品中的原生 Elasticsearch 集成，请联系其供应商。

## 前置条件

- Microsoft PowerShell
- Elasticsearch SQL ODBC 驱动
- 预先配置好的 User DSN 或 System DSN（关于如何配置 DSN，请参见配置一节）

## 编写脚本

虽然把下面的说明写进脚本文件并非绝对必要，但这样更便于扩展和复用。以下示例演示如何使用预先配置好的 DSN，对 Elasticsearch 实例中已有的索引执行简单的 SELECT 查询。新建一个文件 `select.ps1`，并将以下内容放入其中：

```powershell
$connectstring = "DSN=Local Elasticsearch;"
$sql = "SELECT * FROM library"

$conn = New-Object System.Data.Odbc.OdbcConnection($connectstring)
$conn.open()
$cmd = New-Object system.Data.Odbc.OdbcCommand($sql,$conn)
$da = New-Object System.Data.Odbc.OdbcDataAdapter($cmd)
$dt = New-Object System.Data.datatable
$null = $da.fill($dt)
$conn.close()
$dt
```

现在打开 PowerShell shell，直接执行该脚本即可。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-client-apps-ps1.html)
