# ODBC 配置（Configuration）

驱动安装完成后，为了让应用能通过 ODBC 连接 Elasticsearch，必须向驱动提供一组配置参数。根据应用不同，通常有三种提供这些参数的方式：

- 通过连接字符串；
- 使用 User DSN 或 System DSN；
- 通过 File DSN。

DSN（*data source name*，数据源名称）是对 ODBC 驱动连接数据库所需参数集合的统称。

下文将这些参数称为*连接参数*或 *DSN*（尽管其中一些参数配置的是驱动的其他方面，例如日志、缓冲区大小等）。

使用 DSN 是最广泛、最简单也最安全的驱动配置方式。构造连接字符串则是最原始、因此也最少使用的方法。这里只关注 DSN 的使用。

## 1. 启动 ODBC 数据源管理员

ODBC 提供了 *ODBC Data Source Administrator* 应用来管理 DSN，所有较新的 Windows 桌面操作系统都已安装该工具。

- 32 位 `Odbcad32.exe` 位于 `%systemdrive%\Windows\SysWoW64` 文件夹。
- 64 位 `Odbcad32.exe` 位于 `%systemdrive%\Windows\System32` 文件夹。

要启动它，打开搜索菜单（*Win + S*），输入「ODBC Data Sources (64-bit)」或「ODBC Data Sources (32-bit)」并按 *Enter*。

启动后，可以点击 ODBC 数据源管理员的 *Drivers* 选项卡，检查已安装驱动列表中是否存在 *Elasticsearch Driver*，以确认驱动安装正确。同时应该能看到已安装驱动的版本号。

## 2. 配置 DSN

下一步是配置 DSN。可以在管理员应用的前三个选项卡中选择以下方式之一：

- **User DSN**：此选项卡下配置的连接仅对当前登录用户可用。每个 DSN 由用户任选的名称（通常是主机或集群名）引用。构成 DSN 的实际参数集合由驱动存储在系统注册表中，因此用户之后只需向应用提供 DSN 名称即可连接到配置好的 Elasticsearch 实例。
- **System DSN**：与 User DSN 类似，但此选项卡下配置的连接对系统上所有用户可用。
- **File DSN**：此选项卡中的功能允许将一组连接参数写入文件而不是注册表。该文件可在多个系统之间共享，用户只需指定文件路径，应用即可连接到配置好的 Elasticsearch 实例。

上述各项的配置步骤类似，以下以配置 System DSN 为例。

### 2.1 启动 Elasticsearch SQL ODBC Driver DSN 编辑器

点击 *System DSN* 选项卡，然后点击 *Add…* 按钮。会打开一个新窗口，列出所有已安装驱动。点击 *Elasticsearch Driver* 使其高亮，然后点击 *Finish* 按钮。此操作会关闭之前打开的第二个窗口，并打开新窗口：Elasticsearch SQL ODBC Driver 的 DSN 编辑器。

该窗口有三个选项卡，各自负责一组配置参数。

### 2.2 连接参数

此选项卡可配置以下项目：

- **Name**：DSN 被引用的名称。可用字符受注册表键允许的字符集限制。示例：*localhost*。
- **Description**：任意文本，通常用于对配置的连接做简短说明。示例：*Clear-text connection to the local \[::1\]:9200.*
- **Cloud ID**：一个字符串，用于简化连接 Elastic Cloud Elasticsearch Service 时的配置。它从每个 Elasticsearch 集群的 Cloud 控制台获取，并对该集群的连接参数进行编码。提供此字段时，*Hostname*、*Port* 和安全设置也会一并填入，且对应输入框会被禁用。
- **Hostname**：驱动要连接的 Elasticsearch 实例的 IP 地址或可解析的 DNS 名称。示例：*::1*。
- **Port**：Elasticsearch 监听的端口。留空则使用默认值 **9200**。
- **Username、Password**：如果启用了安全功能，这些字段需要包含访问用户的凭据。

保存 DSN 前至少要填写 *Name* 和 *Hostname* 字段。连接加密默认启用；如果连接到未加密的 Elasticsearch 节点，需要更改此设置。

### 2.3 加密参数

可以选择以下 SSL 选项之一：

- **Disabled（禁用）**：所有通信均不加密。驱动与 Elasticsearch 实例之间通过明文连接通信。此设置可能使访问凭据暴露给拦截网络流量的第三方，不推荐使用。
- **Enabled. Certificate not validated（启用，不验证证书）**：启用连接加密，但不验证服务器证书。这是当前默认设置。此设置使第三方可以轻易充当中间人并拦截所有通信。
- **Enabled. Certificate is validated; hostname not validated（启用，验证证书但不验证主机名）**：启用连接加密，驱动验证服务器证书有效，但**不**验证该证书是否部署在预期的服务器上。此设置使获得服务器证书的第三方可以充当中间人并拦截所有通信。
- **Enabled. Certificate is validated; hostname validated（启用，验证证书和主机名）**：启用连接加密，驱动同时验证证书有效且其部署在证书对应的服务器上。
- **Enabled. Certificate identity chain validated（启用，验证证书身份链）**：与上一项相同，并额外检查证书吊销。这是最安全的选项，推荐用于生产部署。
- **Certificate File（证书文件）**：如果服务器使用不属于 PKI 的证书（例如自签名证书），可以配置 X.509 证书文件路径，供驱动验证服务器提供的证书。驱动仅在尝试连接前读取文件内容。证书文件不能打包或设置密码保护，因为驱动不会提示输入密码。如果使用文件浏览器查找证书，默认只考虑 `*.pem` 和 `*.der` 扩展名的文件；如果文件扩展名不同，请从下拉菜单选择「All Files (*.*)」。

### 2.4 代理参数

如果连接 Elasticsearch 节点需要经过代理，需要配置以下参数：

- **Type**：连接代理主机时使用的协议类型。这也决定了要通过代理连接的 Elasticsearch 节点在「2.2 连接参数」中如何指定：
  - HTTP、SOCKS4A、SOCKS5H：可接受 IP 地址或主机名，代理会解析 DNS 名称；
  - SOCKS4、SOCKS5：Elasticsearch 节点位置必须以 IP 地址形式提供。
- **Port**：代理监听连接的 TCP 端口。
- **Username**：用于向代理认证的凭据中的用户名部分。
- **Password**：代理凭据中的密码部分。

### 2.5 连接参数

连接配置还可以通过以下参数进一步调整：

- **Request timeout (s)**：向服务器发出请求的最长时间（秒）。可被更大的语句级超时设置覆盖。值 0 表示无超时。
- **Max page size (rows)**：Elasticsearch SQL 服务器每页发送给驱动的最大行数，对应 SQL 搜索 API 的 `fetch_size` 参数。值为 `0` 表示使用服务器默认值。
- **Max page length (MB)**：响应在驱动判定过大并拒绝前可以增长到的最大大小（MB）。这里指单页的 HTTP 响应体，而不是查询可能产生的累计数据量。
- **Varchar limit**：字符串列的最大宽度。如果此值大于零，驱动会将所有字符串类型列声明为具有该最大字符长度，并截断更长的字符串。字符串类型包括文本字段（TEXT、KEYWORD 等）和某些专用字段（IP、GEO 等）。注意截断前不会解释值，如果限制设置过低可能产生无效值。某些应用不支持 Elasticsearch 字段那么大的列长度，此时需要此设置。
- **Floats format**：控制驱动将浮点数转换为字符串时的打印方式。可选值：`scientific`（指数记法，如 1.23E01）、`default`（默认记法，如 12.3）、`auto`（驱动根据要打印的值选择前两者之一）。小数位数取决于被打印值的精度（或 ODBC scale），并随 Elasticsearch SQL 支持的不同浮点类型而变化。如果应用以数值形式从驱动获取值并自行转换，此设置不起作用。
- **Data encoding**：控制 REST 内容使用哪种数据格式编码。可选值：`CBOR`（Concise Binary Object Representation，因更紧凑而首选）、`JSON`（JavaScript Object Notation，更冗长但更易读，排查问题时特别有用）。
- **Data compression**：控制是否以及何时压缩按上述格式编码的 REST 内容。可选值：`on`（启用压缩）、`off`（禁用压缩）、`auto`（启用压缩，但数据经过安全连接时除外；因为加密层本身已有压缩，再启用额外压缩可能有安全隐患，因此生产环境建议保持该值）。
- **Follow HTTP redirects**：驱动是否应跟随请求到服务器的 HTTP 重定向。
- **Use local timezone**：控制以下内容的时区：查询执行的上下文（对处理时间戳成分的函数尤其重要），以及从服务器接收/发送到服务器的时间戳。禁用时应用 UTC 时区，否则使用本机设置的时区。
- **Auto-escape PVAs**：模式值参数使用 `_` 和 `%` 作为特殊字符来构造模式匹配值。但某些应用把这些字符当作普通字符，可能导致 Elasticsearch SQL 返回比应用预期更多的数据。启用自动转义后，驱动会检查参数并在应用尚未转义时转义这些特殊字符。
- **Multi value field lenient**：控制服务器查询多值字段时的行为。如果设置该项且服务器遇到多值字段，会从值集合中选取一个值（不保证是哪一个，但通常是自然升序的第一个）作为该列的值返回；如果不设置，服务器会返回错误。对应 SQL 搜索 API 的 `field_multi_value_leniency` 参数。
- **Include frozen indices**：如果为 `true`，服务器会在查询执行中包含冻结索引。对应 Elasticsearch SQL 的请求参数 `index_include_frozen`。
- **Early query execution**：如果设置该项，应用提交语句进行预编译后驱动就会立即执行（即提前执行），功能上等同于直接执行。仅当查询没有参数时才会如此。对于会在真正执行查询前检查结果的应用，提前执行很有用。Elasticsearch SQL 没有预编译 API，因此为了实现互操作性需要提前执行。

### 2.6 日志参数

为便于故障排查，Elasticsearch SQL ODBC 驱动提供记录应用 API 调用的功能，可在管理员应用中启用。但这只会记录应用向 *Driver Manager* 发出的 ODBC API 调用，不会记录 *Driver Manager* 向驱动本身发出的调用。要启用对驱动收到的调用以及驱动内部处理事件的日志记录，可以在编辑器的 *Logging* 选项卡中启用驱动日志：

- **Enable Logging?** — 勾选后启用驱动日志。启用此选项时必须指定日志目录（见下一项）。不过即使日志被禁用，只要提供了日志目录，该目录也会保存在 DSN 中。
- **Log Directory** — 指定写入日志文件的目录。驱动会为每个产生日志消息的连接有**一个日志文件**。
- **Log Level** — 配置日志的详细程度。

启用认证后，密码会从日志中脱敏。调试日志很快会产生大量超大文件并带来显著的处理开销，只在被要求时启用，并且最好只在抓取少量数据时启用。

### 2.7 测试连接

配置好 *Hostname*、*Port*（如果不同于隐式默认值）和 SSL 选项后，可以点击 *Test Connection* 按钮测试提供的参数是否正确。这会指示驱动连接到 Elasticsearch 实例并执行一个简单的 SQL 测试查询（因此需要运行中的 Elasticsearch 实例且启用 SQL 插件）。

测试连接时会考虑所有配置参数，包括日志配置，这样能及早发现潜在的文件/目录访问权限冲突。

## 3. DSN 可用

一切就绪后，点击 *Save* 按钮会将配置存储到选定目标（注册表或文件）。保存 DSN 配置前，驱动会验证提供的文件/目录路径在当前系统上有效。但 DSN 编辑器不会以任何方式验证配置的 *Hostname* : *Port* 是否有效或可达。完整检查请参见「2.7 测试连接」一节。

如果一切正确，新建 DSN 的名称会显示在可用列表中。

## 备用日志配置

由于 ODBC API 的规范，驱动只有在调用连接 API（如 *SQLConnect* 或 *SQLDriverConnect*）后才会收到配置好的 DSN 参数（包括日志参数）。但 *Driver Manager* 在尝试建立连接之前总会对驱动发起一组 API 调用。要捕获这些调用，需要用另一种方式传入日志配置参数。Elasticsearch SQL ODBC 驱动为此使用环境变量。

配置环境变量的方式取决于操作系统，本指南不详述。变量应配置为系统级还是用户级，取决于启用 ODBC 的应用如何运行，以及日志是否只影响当前用户。

环境变量定义如下：

- 名称：*ESODBC\_LOG\_DIR*
- 值：\[path\]\[,level\]，其中：
  - \[path\] 是日志文件要写入的目录路径；
  - \[level\] 可选，可取 *debug*、*info*、*warn*、*error*；未提供时默认为 *debug*。

通过环境变量启用日志时，驱动会为**每个进程**创建一个日志文件。

两种日志配置方式可以共存，也可以使用相同的日志目录。但一条日志消息只会记录一次，连接日志优先于环境变量日志。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-odbc-setup.html)
