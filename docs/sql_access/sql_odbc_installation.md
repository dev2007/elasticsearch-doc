# ODBC 驱动安装（Driver installation）

Elasticsearch SQL ODBC 驱动可以通过 MSI 包安装在 Microsoft Windows 上。安装过程很简单，由标准 MSI 向导步骤组成。

## 安装前置条件

推荐的安装平台是 Windows 10 64 位或 Windows Server 2016 64 位。

安装 Elasticsearch SQL ODBC 驱动前需要满足以下前置条件：

- 最新版完整的 .NET Framework 4.x — https://dotnet.microsoft.com/download/dotnet-framework
- Microsoft Visual C++ Redistributable for Visual Studio 2017 或更高版本 — https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist
  - 64 位驱动需要 x64 redistributable
  - 32 位驱动需要 x86 或 x64 redistributable，后者也会安装 32 位驱动所需的组件
- 执行安装的用户需要提升的管理员权限。

如果未满足任何前置条件，安装程序会显示错误消息并中止安装。

不能使用 MSI 直接就地升级。要升级，必须先卸载旧驱动，再安装新驱动。

安装 MSI 时，Windows Defender SmartScreen 可能会警告运行未识别的应用。如果 MSI 是从 Elastic 网站下载的，可以点击「仍要运行」允许安装继续。

## 版本兼容性

驱动版本必须与 Elasticsearch 版本兼容。驱动版本不能比 Elasticsearch 版本更新，例如 Elasticsearch 7.10.0 不兼容 8.18.8 驱动。

| Elasticsearch 版本 | 兼容的驱动版本 | 示例 |
|---|---|---|
| 8.0.0–8.18.8 | 相同版本；任何更早的 8.x 版本；7.7.0 之后的任何 7.x 版本。 | Elasticsearch 8.18.8 兼容 8.18.8 及更早的 8.x 驱动，也兼容 7.7.0 及之后的 7.x 驱动。 |
| 7.7.1–7.17 | 相同版本；早于当前版本的 7.x 驱动，最低到 7.7.0。 | Elasticsearch 7.10.0 兼容 7.7.0–7.10.0 驱动。 |
| 7.7.0 及更早版本 | 仅相同版本。 | Elasticsearch 7.6.1 只兼容 7.6.1 驱动。 |

## 下载 .msi 包

从 https://www.elastic.co/downloads/odbc-client 下载 Elasticsearch SQL ODBC Driver 8.18.8 的 .msi 包。

安装包有两个版本：

- 32 位驱动 x86，用于 Microsoft Office 2016 套件应用，尤其是 Microsoft Excel、Microsoft Access 和其他 32 位程序。
- 64 位驱动 x64，推荐用于所有其他应用。

为了在系统上已安装的应用中获得最大兼容性，建议同时下载并安装 32 位和 64 位驱动。

## 使用图形界面（GUI）安装

双击下载的 .msi 包，启动 GUI 向导引导完成安装。

首先会显示欢迎界面。点击「下一步」会显示最终用户许可协议，需要接受许可协议才能继续安装。接下来的界面允许自定义 Elasticsearch ODBC 驱动文件的安装路径。

默认安装路径格式为：

```text
%ProgramFiles%\Elastic\ODBCDriver\8.18.8
```

现在可以安装驱动了，安装需要管理员权限。如果安装无误，会先显示进度界面，然后显示完成界面。

在完成界面上，可以勾选对话框中的复选框启动 ODBC 数据源管理界面。关闭时会自动启动 32 位或 64 位配置界面，可在其中配置 DSN。

与任何 MSI 安装包一样，安装过程的日志文件位于 `%TEMP%` 目录，名称格式为：

```text
MSI<random>.LOG
```

如果安装过程中遇到错误，建议在 https://github.com/elastic/elasticsearch-sql-odbc/issues 提交 issue，附上安装日志并提供更多细节，以便调查。

## 使用命令行安装

以下示例适用于 64 位 MSI 包的安装。要对 32 位 MSI 包实现相同效果，需改用文件名后缀：

```text
windows-x86.msi
```

`.msi` 也可以通过命令行安装。最简单的安装方式（使用与 GUI 相同的默认值）是先进入下载目录，然后运行：

```bat
msiexec.exe /i esodbc-8.18.8-windows-x86_64.msi /qn
```

默认情况下，`msiexec.exe` 不会等待安装过程完成，因为它在 Windows 子系统中运行。为了等待进程结束并确保 `%ERRORLEVEL%` 被正确设置，建议使用 `start /wait` 创建进程并等待其退出：

```bat
start /wait msiexec.exe /i esodbc-8.18.8-windows-x86_64.msi /qn
```

与任何 MSI 安装包一样，安装日志可在 `%TEMP%` 目录中找到，名称格式为 `MSI<random>.LOG`。可以通过 `/l` 命令行参数指定日志文件路径：

```bat
start /wait msiexec.exe /i esodbc-8.18.8-windows-x86_64.msi /qn /l install.log
```

可以使用以下命令查看支持的 Windows Installer 命令行参数：

```bat
msiexec.exe /help
```

或查阅 Windows Installer SDK Command-Line Options。

## 命令行选项

GUI 中暴露的所有设置也可以作为命令行参数（Windows Installer 文档中称为属性）传给 `msiexec.exe`：

`INSTALLDIR`

安装目录。默认值为：

```text
%ProgramFiles%\Elastic\ODBCDriver\8.18.8
```

要传值，只需在安装命令后追加属性名和值，格式为：

```text
<PROPERTYNAME>="<VALUE>"
```

例如，使用不同于默认值的安装目录：

```bat
start /wait msiexec.exe /i esodbc-8.18.8-windows-x86_64.msi /qn INSTALLDIR="c:\CustomDirectory"
```

有关含引号的值的其他规则，请查阅 Windows Installer SDK Command-Line Options。

## 使用添加/删除程序卸载

`.msi` 包会处理安装时添加的所有目录和文件的卸载。卸载将移除安装过程中创建的所有内容。

可以通过按 Windows 键并输入「添加或删除程序」打开系统设置来卸载已安装程序。打开后，在已安装应用列表中找到 Elasticsearch ODBC Driver 安装项，点击并选择「卸载」。

## 使用命令行卸载

也可以进入包含 `.msi` 包的目录并运行以下命令，从命令行卸载：

```bat
start /wait msiexec.exe /x esodbc-8.18.8-windows-x86_64.msi /qn
```

与安装过程类似，可以通过 `/l` 命令行参数指定卸载日志的路径：

```bat
start /wait msiexec.exe /x esodbc-8.18.8-windows-x86_64.msi /qn /l uninstall.log
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-odbc-installation.html)
