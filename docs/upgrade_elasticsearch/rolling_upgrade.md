# 滚动升级（Rolling upgrade）

滚动升级允许 Elasticsearch 集群一次升级一个节点，因此升级不会中断服务。在同一集群中运行多个版本的 Elasticsearch，仅在升级过程中受支持，因为分片无法从已升级的节点复制到运行旧版本的节点。同一集群中运行超过两个版本的 Elasticsearch 不受支持。

在开始滚动升级之前，应先规划升级并完成升级准备步骤。不支持从 `9.0.0-rc1` 等候选版本构建升级；预发布版本仅用于在临时环境中测试。

Elasticsearch 不支持降级到较早版本。混合版本集群仅在滚动升级期间有效：只要至少有一个节点运行目标版本，集群就可能执行无法回滚的更新，因此必须把相同的升级执行到最后一个节点。除非能为每个节点完成滚动升级，否则不要开始升级。如果必须在升级中途停止，无法把现有集群退回较早版本；可以重建一个较早版本的空集群，再从快照恢复。

集群升级可以按以下两种方式执行：

- **滚动重启**（推荐）：一次升级一个节点，不中断服务。
- **全集群重启**：所有节点同时停机、升级并启动。停机期间如果没有高可用保障，升级过程管理不当可能导致数据丢失。

以下指南以滚动重启为主升级路径描述流程（生产环境的默认方式）。全集群重启升级可以使用相同的工作流，只是所有节点同时升级。

## 节点升级顺序

执行滚动升级时，按下列节点角色分组顺序逐个升级节点。如果一个节点承担多个角色，按列表中第一个适用的分组处理。这样可以确保：

- ILM、transform 等内置插件可以持续处理数据而不报错。
- 所有节点都能在升级期间加入集群。已升级节点可以加入由旧版本主节点领导的集群，但旧版本节点不一定能加入已升级主节点领导的集群。

推荐的节点升级顺序：

1. 先升级 `data` 节点，按层依次进行：
   1. `data_frozen` 层；
   2. `data_cold` 层；
   3. `data_warm` 层；
   4. `data_hot` 层；
   5. 其他不属于任何数据层的 `data` 节点，例如 `data_content` 层。
2. 升级所有既不是主节点候选也不是数据节点的其余节点。组内顺序不限，包括：
   - `ml` 机器学习角色；
   - `ingest` 角色；
   - 任意专用协调节点；
   - `transform` 角色；
   - `remote_cluster_client` 角色。
3. 最后升级 `master` 和 `voting_only` 主节点候选节点。

可以用 get node information API 获取特定角色的节点列表，例如查询 `data_frozen`：

```http
GET /_nodes/data_frozen:true/_none
```

如果节点在其分组顺序之前被意外升级，可能遇到各种错误，这些错误会持续到所有节点完成滚动升级。在 `data` 节点子分组内部，可能遇到分片分配错误，并持续到该子分组的更多节点升级完成，例如：

```text
cannot allocate replica shard to a node with version [x.x.x] since this is older than the primary version [y.y.y]
```

## 升级过程

升级集群时，对每个节点完成以下步骤。

### 1.（可选）禁用分片分配

关闭数据节点时，分配过程会等待 `index.unassigned.node_left.delayed_timeout`（默认一分钟），然后开始把该节点上的分片复制到集群中的其他节点，这可能涉及大量 I/O。由于节点很快会重启，这些 I/O 是不必要的。可以在关闭数据节点前禁用副本分配来避免：

```http
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "primaries"
  }
}
```

### 2.（可选）停止非必要索引并执行 flush

升级期间可以继续索引，但如果临时停止非必要的索引写入并执行 flush，分片恢复会快得多：

```http
POST /_flush
```

### 3.（可选）临时停止机器学习作业与数据馈送相关任务

升级期间可以让机器学习作业继续运行，但这会给集群增加负载。关闭机器学习节点时，其作业会自动迁移到其他节点并恢复模型状态。

- 使用 set upgrade mode API 暂停机器学习作业和数据馈送的关联任务，并防止新作业打开：

  ```http
  POST _ml/set_upgrade_mode?enabled=true
  ```

  禁用升级模式时，作业会使用自动保存的最后一个模型状态恢复运行。此选项避免在升级期间管理活动作业的开销，比显式停止数据馈送并关闭作业更快。

- 停止所有数据馈送并关闭所有作业。此选项在关闭时保存模型状态；升级后重新打开作业时会使用完全相同的模型。但保存最新模型状态比使用升级模式更耗时，尤其是作业很多或模型状态很大时。

### 4. 关闭单个节点

关闭单个节点的方式取决于当前运行 Elasticsearch 的方式。例如使用 `systemd` 或 SysV `init` 时执行以下命令。

使用 `systemd` 运行：

```sh
sudo systemctl stop elasticsearch.service
```

使用 SysV `init` 运行：

```sh
sudo -i service elasticsearch stop
```

### 5. 升级已关闭节点的版本

使用 Debian 或 RPM 包升级时，用 `dpkg` 或 `rpm` 安装新包。所有文件会安装到操作系统对应的位置，Elasticsearch 配置文件不会被覆盖。

使用 zip 或压缩 tar 包升级时：

1. 把 zip 或 tar 包解压到一个**新**目录。如果没有使用外部 `config` 和 `data` 目录，这一步至关重要。
2. 设置 `ES_PATH_CONF` 环境变量，指定外部 `config` 目录和 `jvm.options` 文件的位置。如果没有使用外部 `config` 目录，把旧配置复制到新安装目录。
3. 在 `config/elasticsearch.yml` 中设置 `path.data`，指向外部数据目录。如果没有使用外部 `data` 目录，把旧数据目录复制到新安装目录。

   > **重要**：如果使用监控功能，升级 Elasticsearch 时必须复用数据目录。监控功能使用数据目录中存储的持久化 UUID 来唯一标识 Elasticsearch 节点。

4. 在 `config/elasticsearch.yml` 中设置 `path.logs`，指向要存储日志的位置。如果未指定，日志会存储在解压归档的目录中。

> 提示：解压 zip 或 tar 包时，`elasticsearch-<版本>` 目录包含 Elasticsearch 的 `config`、`data` 和 `logs` 目录。建议把这些目录移出 Elasticsearch 目录，以免升级时被误删。生产环境推荐使用 Debian 或 RPM 包。

### 6. 合并已关闭节点的配置覆盖

应用必要的配置变更，使配置与要升级到的版本对齐。需要重点检查的常见设置包括：

- 执行滚动升级时，`elasticsearch.yml` 中的 `cluster.initial_master_nodes` 保持未设置。每个升级节点都在加入现有集群，因此不需要集群引导。必须在每个节点上配置 `discovery.seed_hosts` 或 `discovery.seed_providers`。
- Elasticsearch 在 `jvm.options` 中内置了推荐的 JVM 设置，不同版本可能变化。确保把覆盖项复制到新版本的 `jvm.options.d` 文件中，避免漂移。
- Elasticsearch 在 `log4j2.properties` 中内置了推荐的日志设置，不同版本可能变化。确保把覆盖项复制到新版本的文件中。
- 避免各节点之间的操作系统级系统设置漂移。这种情况最可能发生在添加或重建节点、且操作系统不是上一台副本时。

### 7. 升级已关闭节点上的插件

使用 `elasticsearch-plugin` 脚本安装每个已安装插件的升级版本。升级节点时必须升级所有插件。

### 8. 启动已升级的节点

启动新升级的节点，并通过检查日志文件或提交 `_cat/nodes` 请求确认它已加入集群：

```http
GET _cat/nodes
```

### 9. 重新启用分片分配

对数据节点，节点加入集群后，移除 `cluster.routing.allocation.enable` 设置以启用分片分配并开始使用该节点：

```http
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
```

### 10. 等待节点恢复

升级下一个节点前，等待集群完成分片分配并报告 `status: green`。可以用集群健康 API 检查进度：

```http
GET _cluster/health
```

未 flush 的分片可能需要更长时间恢复。可以用 CAT recovery API 监控单个分片的恢复状态：

```http
GET _cat/recovery?v=true&expand_wildcards=all&active_only=true
```

如果停止了索引，恢复完成后即可安全恢复索引。

### 11. 重启机器学习作业

如果临时暂停了机器学习作业的关联任务，使用 set upgrade mode API 让它们恢复活动状态：

```http
POST _ml/set_upgrade_mode?enabled=false
```

如果升级前关闭了所有机器学习作业，从 Kibana 打开作业并启动数据馈送，或使用 open jobs 和 start datafeed API。

如果计划快速连续升级节点，可以选择在整个升级过程中保持索引停止、机器学习作业和数据馈送暂停。但仍应在每个节点重启后重新启用分片分配。

要监控哪些节点已完成升级，使用 CAT nodes API：

```http
GET _cat/nodes?v=true&h=name,ip,role,master,version,uptime&s=uptime
```

如果滚动升级期间遇到问题，参阅升级故障排查。

## 配置集群状态加密

在 9.5 之前的版本上创建的集群，需要在每个节点上手动配置集群状态加密密码。这是使用会在集群状态中存储敏感值的特性（例如 ES|QL data federation）所必需的，它用该加密保护外部数据源的凭据。升级后，如果尚未配置，请配置密码。

## 归档设置

如果升级的集群使用了目标版本中已弃用、不再使用的集群或索引设置，这些设置会被归档。升级后应移除归档设置。更多信息参阅「归档设置」。

## 后续步骤

成功升级 Elasticsearch 后，继续升级其余 Elastic Stack 组件：Kibana、Elastic APM、摄取组件。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/rolling-upgrades.html)
