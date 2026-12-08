# 设置 transform（Set up transforms）

## 需求概览

要使用 transform，必须具备：

- 至少一个 transform 节点；
- Kibana 空间中可见的管理功能；
- 能使用 transform 并访问源索引与目标索引的安全权限。

## 安全权限

分配安全权限会影响用户访问 transform 的方式。主要分两类：

- **Elasticsearch API 用户**：使用 Elasticsearch 客户端、cURL 或 Kibana Dev Tools 通过 API 访问 transform，需要 Elasticsearch 安全权限。
- **Kibana 用户**：在 Kibana 中使用 transform，需要 Kibana 功能权限和 Elasticsearch 安全权限。

### Elasticsearch API 用户

要管理 transform，必须同时满足：

- `transform_admin` 内置角色或 `manage_transform` 集群权限；
- 源索引上的 read 和 `view_index_metadata` 索引权限；
- 目标索引上的 `create_index`、`index`、`manage` 和 `read` 索引权限。如果配置了 `retention_policy`，目标索引还需要 `delete` 权限。

只查看 transform 的配置和状态，需要：

- `transform_user` 内置角色或 `monitor_transform` 集群权限。

### Kibana 用户

在 Kibana 空间中对 transform 拥有完整访问权限，必须同时满足：

- Kibana 空间中可见的管理功能，包括 Data View Management 和 Stack Monitoring；
- `monitoring_user` 内置角色；
- `transform_admin` 内置角色或 `manage_transform` 集群权限；
- `kibana_admin` 内置角色，或具有 Data View Management 功能 read/all Kibana 权限的自定义角色（取决于目标索引的数据视图是否已存在）；
- 源索引的数据视图；
- 源索引上的 read 和 `view_index_metadata` 权限；
- 目标索引上的 `create_index`、`index`、`manage` 和 `read` 权限；使用 `retention_policy` 时还需要 `delete` 权限；
- 如果 transform 使用 ingest pipeline，还需要 `read_pipeline` 集群权限。

在 Kibana 空间中对 transform 拥有只读访问权限，必须同时满足：

- Kibana 空间中可见的管理功能，包括 Stack Monitoring；
- `monitoring_user` 内置角色；
- `transform_user` 内置角色或 `monitor_transform` 集群权限；
- `kibana_admin` 内置角色，或对该空间中至少一个功能具有 read Kibana 权限的自定义角色；
- 源索引和目标索引的数据视图；
- 源索引和目标索引上的 read 与 `view_index_metadata` 权限。

### Kibana 空间

空间（Spaces）可让你在 Kibana 中组织源索引、目标索引和其他已保存对象，并只看到属于该空间的对象。但 transform 是在集群级别管理的长时间运行任务，因此不限于某些空间。可以在 Stack Management > Kibana 中为数据视图实现空间感知，从而授予对 transform 目标索引的权限。

要在 Kibana 中成功创建 transform，必须登录到源索引可见、且 Data View Management 与 Stack Monitoring 功能可见的空间。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-setup.html)
