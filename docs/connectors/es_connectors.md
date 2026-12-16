# 使用 Elastic 连接器摄取内容（Ingest content with Elastic connectors）

> **连接器文档历史**：请注意在 8.16.0 版本之前，连接器文档位于 Enterprise Search 文档中。

连接器是一种 Elastic 集成类型，用于把原始数据源的内容同步到 Elasticsearch 索引。连接器让你可以为数据源创建可搜索的只读副本。

这些连接器专注于一般内容，即非时间戳数据。如果你有兴趣摄取带时间戳的数据，请参阅「向 Elasticsearch 添加数据」。

连接器提取原始文件、记录或对象，并把它们转换为 Elasticsearch 文档。

许多连接器在 Elastic Cloud 上开箱即用。你还可以访问这些（以及更多）连接器的源代码，并在自己的基础设施上运行它们。

- **Elastic 托管连接器**直接在你的 Elastic Cloud 部署中可用。
- **自管理连接器**在你自己的基础设施上自行管理。

## Elastic 托管连接器

托管连接器作为托管服务直接在你的 Elastic Cloud 部署中可用，无需额外基础设施。

请注意，Elastic 托管连接器以前称为「原生连接器」。

有关如何配置和使用 Elastic 托管连接器的详细信息，请参阅「Elastic 托管连接器」。

可用的 Elastic 托管连接器包括：

- Azure Blob Storage
- Box
- Confluence（含 Confluence Data Center）
- Dropbox
- GitHub
- Gmail
- Google Cloud Storage
- Google Drive
- Jira（含 Jira Data Center）
- Microsoft SQL
- MongoDB
- MySQL
- Network Drive
- Notion
- OneDrive
- Oracle
- Outlook
- PostgreSQL
- Amazon S3
- Salesforce
- ServiceNow
- SharePoint Online
- SharePoint Server
- Slack
- Teams
- Zoom

## 自管理连接器

自管理连接器让你可以在自己的基础设施上本地运行连接器。这意味着你可以在新连接器于 Elastic Cloud 原生可用之前试用它们，和/或自定义现有连接器。

请注意，自管理连接器以前称为「连接器客户端」。

有关如何部署自管理连接器的详细信息，请参阅「自管理连接器」。

可用的自管理连接器包括：

- Azure Blob Storage
- Box
- Confluence
- Dropbox
- GitHub
- Gmail
- Google Cloud Storage
- Google Drive
- GraphQL
- Jira
- Microsoft SQL
- MongoDB
- MySQL
- Network drive
- Notion
- OneDrive
- OpenText Documentum
- Oracle
- Outlook
- PostgreSQL
- Redis
- S3
- Salesforce
- ServiceNow
- SharePoint Online
- SharePoint Server
- Slack
- Teams
- Zoom

## 连接器框架

所有 Elastic 连接器都使用我们的 Python 连接器框架构建。源代码在 GitHub 的 elastic/connectors 仓库中提供。

连接器框架可供开发人员自定义现有自管理连接器或构建自己的连接器。详细信息参见「构建与自定义连接器」。

## 连接器概览图

下图提供了 Elastic 连接器产品的高层概览和一些关键事实。

## 可用连接器与功能支持

下表概述了可用连接器、其当前支持状态及所支持的功能。

各列的具体含义：

- **Status（状态）**：连接器处于正式发布（GA）、技术预览、Beta 还是示例连接器。
- **Native (Elastic Cloud)（原生）**：连接器作为托管服务可用的版本（如适用）。
- **Advanced sync rules（高级同步规则）**：支持高级同步规则的版本（如适用）。
- **Local binary extraction service（本地二进制提取服务）**：支持本地二进制提取服务的版本（如适用）。
- **Incremental syncs（增量同步）**：支持增量同步的版本（如适用）。
- **Document level security（文档级安全）**：支持文档级安全的版本（如适用）。
- **Code（源代码）**：连接器源代码在 elastic/connectors GitHub 仓库中的链接。

所有连接器都可以作为自管理连接器使用。

| 连接器 | 状态 | 原生（Elastic Cloud） | 高级同步规则 | 本地二进制提取服务 | 增量同步 | 文档级安全 |
|---|---|---|---|---|---|---|
| Azure Blob | GA | 8.9+ | - | 8.11+ | 8.13+ | - |
| Box | 预览 | 8.14+ | - | - | 8.13+ | - |
| Confluence Cloud | GA | 8.9+ | 8.9+ | 8.11+ | 8.13+ | 8.10 |
| Confluence Data Center | 预览 | 8.13+ | 8.13+ | 8.13+ | 8.13+ | 8.14+ |
| Confluence Server | GA | 8.9+ | 8.9+ | 8.11+ | 8.13+ | 8.14+ |
| Dropbox | GA | 8.10+ | - | 8.11+ | 8.13+ | 8.12+ |
| GitHub Enterprise Cloud/Server | GA | 8.11+ | 8.10+ | 8.11+ | 8.13+ | 8.12+ |
| Gmail | GA | 8.13+ | - | - | 8.13+ | 8.10+ |
| Google Cloud Storage | GA | 8.12+ | - | 8.11+ | 8.13+ | - |
| Google Drive | GA | 8.11+ | - | 8.11+ | 8.13+ | 8.10+ |
| GraphQL | 预览 | - | - | - | - | - |
| Jira Cloud | GA | 8.9+ | 8.9+ | 8.11+ | 8.13+ | 8.10+ |
| Jira Data Center | 预览 | 8.13+ | 8.13+ | 8.13+ | 8.13+ | 8.13+* |
| Jira Server | GA | 8.9+ | 8.9+ | 8.11+ | 8.13+ | - |
| MongoDB | GA | 8.8 | 8.8 原生 / 8.12 自管理 | - | - | - |
| Microsoft SQL Server | GA | 8.8+ | 8.11+ | - | - | - |
| MySQL | GA | 8.5+ | 8.8+ | - | - | - |
| Network drive | GA | 8.9+ | 8.10+ | 8.14+ | 8.13+ | 8.11+ |
| Notion | GA | 8.14+ | 8.14+ | - | - | - |
| OneDrive | GA | 8.11+ | 8.11+ | 8.11+ | 8.13+ | 8.11+ |
| Oracle | GA | 8.12+ | - | - | - | - |
| Outlook | GA | 8.13+ | - | 8.11+ | 8.13+ | 8.14+ |
| PostgreSQL | GA | 8.8+ | 8.11+ | - | - | - |
| Redis | 预览 | - | - | - | - | - |
| Amazon S3 | GA | 8.12+ | 8.12+ | 8.11+ | - | - |
| Salesforce | GA | 8.12+ | 8.12+ | 8.11+ | 8.13+ | 8.13+ |
| ServiceNow | GA | 8.10+ | 8.10+ | 8.11+ | 8.13+ | 8.13+ |
| SharePoint Online | GA | 8.9+ | 8.9+ | 8.9+ | 8.9+ | 8.9+ |
| SharePoint Server | Beta | 8.15+ | - | 8.11+ | 8.13+ | 8.15+ |
| Slack | 预览 | 8.14+ | - | - | - | - |
| Teams | 预览 | 8.14+ | - | - | 8.13+ | - |
| Zoom | 预览 | 8.14+ | - | 8.11+ | 8.13+ | - |

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/es-connectors.html)
