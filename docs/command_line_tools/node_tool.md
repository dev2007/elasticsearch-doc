# elasticsearch-node

> [!WARNING]
> 运行此工具前必须停止 Elasticsearch。

## 语法

```text
bin/elasticsearch-node repurpose|unsafe-bootstrap|detach-cluster|override-version
  [-E <KeyValuePair>]
  [-h, --help] ([-s, --silent] | [-v, --verbose])
```

## 描述

`elasticsearch-node` 命令可以在节点关闭时执行某些只能在停机状态下进行的不安全操作。该命令允许调整节点角色、不安全地编辑集群设置，并可能在灾难后恢复部分数据，或在与磁盘数据不兼容的情况下启动节点。

该工具有多种模式：

- `elasticsearch-node repurpose`：当节点曾是数据节点或主节点候选节点、但已被改变角色时，用于删除其上不需要的数据。
- `elasticsearch-node remove-settings`：当集群状态包含阻碍集群形成的持久设置时，用于移除这些设置。
- `elasticsearch-node remove-index-settings`：当集群状态包含阻碍集群形成的索引设置时，用于移除这些索引设置。
- `elasticsearch-node remove-customs`：当集群状态包含损坏的自定义元数据、阻碍集群状态加载时，用于移除这些元数据。
- `elasticsearch-node unsafe-bootstrap`：执行不安全的集群引导。强制其中一个节点使用其本地的集群元数据副本独自形成全新集群。
- `elasticsearch-node detach-cluster`：把节点从一个集群移到另一个集群，可用于把节点移入用 `unsafe-bootstrap` 创建的新集群；如果无法进行不安全引导，也可以把节点移入全新集群。
- `elasticsearch-node override-version`：即使数据路径中的数据由不兼容版本写入也能启动节点，有时可用于降级到较早版本。

### JVM 选项

CLI 工具以 64MB 堆运行。大多数工具下该值足够，必要时可通过 `CLI_JAVA_OPTS` 环境变量覆盖。例如把 `elasticsearch-node` 工具的堆增大到 1GB：

```bash
export CLI_JAVA_OPTS="-Xmx1g"
bin/elasticsearch-node ...
```

## 更改节点角色

有时可能想在不遵循正确流程的情况下改变节点用途。`elasticsearch-node repurpose` 工具允许删除多余的磁盘数据，然后在改变用途后启动节点。

预期用法：

1. 停止节点
2. 在 `elasticsearch.yml` 中按需设置 `node.roles`
3. 在该节点上运行 `elasticsearch-node repurpose`
4. 启动节点

在无 data 角色但有 master 角色的节点上运行 `repurpose` 会删除其上残留的分片数据，但保留索引和集群元数据。在既无 data 也无 master 角色的节点上运行会删除残留分片数据和索引元数据，但保留集群元数据。

如果相关索引的数据在其他节点上不可用，运行此命令可能导致数据丢失。仅在理解并接受可能的后果、且已确定节点无法干净地改变用途后才运行此工具。

该工具会提供待删除数据的摘要并在更改前请求确认。传入详细（`-v`）选项可获取受影响索引和分片的详细信息。

## 移除持久集群设置

有时节点包含阻碍集群形成的持久集群设置。由于集群无法形成，无法用 Cluster update settings API 移除这些设置。

`elasticsearch-node remove-settings` 工具可以强制从磁盘上的集群状态移除这些持久设置。该工具接受要移除的设置列表作为参数，也支持通配符模式。

预期用法：

1. 停止节点
2. 在该节点上运行 `elasticsearch-node remove-settings <待移除设置名>`
3. 对所有其他主节点候选节点重复
4. 启动节点

## 移除索引设置

有时索引包含阻碍集群形成的索引设置。由于集群无法形成，无法用 Update index settings API 移除这些设置。

`elasticsearch-node remove-index-settings` 工具可以强制从磁盘上的集群状态移除这些索引设置，接受要移除的索引设置列表作为参数，也支持通配符模式。

预期用法：

1. 停止节点
2. 在该节点上运行 `elasticsearch-node remove-index-settings <待移除索引设置名>`
3. 对所有节点重复
4. 启动节点

## 从集群状态移除自定义元数据

有时节点包含阻碍其启动并从磁盘加载集群的自定义元数据（通常由插件提供）。

`elasticsearch-node remove-customs` 工具可以强制移除这些有问题的自定义元数据，接受要移除的自定义元数据名称列表作为参数，也支持通配符模式。

预期用法：

1. 停止节点
2. 在该节点上运行 `elasticsearch-node remove-customs <待移除自定义元数据名>`
3. 对所有其他主节点候选节点重复
4. 启动节点

## 灾后恢复数据

有时 Elasticsearch 节点会被临时停止，可能因为维护活动或硬件故障。解决临时状况并重启节点后，它会重新加入集群并正常运行。根据配置，即使一个或多个节点停止，集群可能仍能完全可用。

有时节点停止后可能无法重启。例如节点主机出现无法修复的硬件问题。如果集群仍可用，可以在另一台主机上启动新节点，Elasticsearch 会让它代替故障节点加入集群。

每个节点把数据存储在 `path.data` 设置定义的数据目录中。这意味着灾难中可以把节点数据目录移到另一台主机来重启节点，前提是这些数据目录能从故障主机恢复。

Elasticsearch 需要主节点候选节点的多数响应才能选举主节点并更新集群状态。有三个主节点候选节点时，即使其中一个故障集群仍可用；但三个中两个故障时，集群在至少一个重启前不可用。

极少数情况下可能无法重启足够多的节点来恢复集群可用性。发生这种灾难时应从最近的快照构建新集群，并重新导入快照之后摄取的数据。

但如果灾难严重到无法从最近快照恢复，则无法避免数据丢失风险，不过可以用 `elasticsearch-node` 工具构建包含故障集群部分数据的新集群。

## 绕过版本检查

Elasticsearch 写入磁盘的数据设计为由当前版本及有限的未来版本读取。通常不能被更旧版本读取，也不能被超过一个大版本的更新版本读取。磁盘数据包含写入它的节点版本，Elasticsearch 启动时检查兼容性。

极少数情况下可能希望绕过此检查，用不兼容版本写入的数据启动节点。如果存储数据格式已变化则可能失败，且有风险——格式变化方式可能被 Elasticsearch 误解，静默导致数据丢失。

要绕过此检查，可以用 `elasticsearch-node override-version` 工具把数据路径中存储的版本号覆盖为当前版本，让 Elasticsearch 认为其与磁盘数据兼容。

## 不安全的集群引导

如果至少剩下一个主节点候选节点但无法重启多数节点，`elasticsearch-node unsafe-bootstrap` 命令会不安全地覆盖集群的投票配置，如同再次执行集群引导过程。目标节点随后可以用其本地保存的集群元数据独自形成新集群。

这些步骤可能导致任意数据丢失，因为目标节点可能不持有最新的集群元数据，过期的元数据可能使集群中部分或全部索引无法使用。

由于不安全引导形成的是单节点新集群，运行后必须用 `elasticsearch-node detach-cluster` 工具把故障集群中其他幸存节点迁移到新集群。

运行 `unsafe-bootstrap` 工具时它会分析节点状态并在操作前请求确认。确认前它会报告运行节点上集群状态的 term 和 version：

```text
Current node cluster state (term, version) pair is (4, 12)
```

如果可以在多个节点上运行此工具，应选择 term 尽可能大的节点。term 相同时选 version 最大的。此信息标识集群状态最新的节点，能把可能丢失的数据量降到最低。例如第一个节点报告 `(4, 12)`、第二个节点报告 `(5, 3)`，则优先选第二个（term 更大）；但若第二个报告 `(3, 17)` 则优先选第一个；若第二个报告 `(4, 10)`，term 相同但 version 更小，仍选第一个。

运行此命令可能导致任意数据丢失。仅在理解并接受可能的后果、且已穷尽所有其他集群恢复可能后才运行此工具。

使用此工具的操作序列：

1. 确认确实失去了集群中至少一半主节点候选节点的访问，且无法通过把数据路径移到健康硬件来修复或恢复。
2. 停止所有剩余节点。
3. 按上述方法选择一个剩余主节点候选节点作为新当选主节点。
4. 在该节点上运行 `elasticsearch-node unsafe-bootstrap` 命令。确认工具报告 `Master node was successfully bootstrapped`。
5. 启动该节点并确认它被选举为主节点。
6. 对集群中其他每个节点运行下述 `elasticsearch-node detach-cluster` 工具。
7. 启动所有其他节点并确认各自加入集群。
8. 检查集群数据，确认此过程中是否有数据丢失。

运行工具时会确保用于引导集群的节点未在运行。工具运行期间所有其他主节点候选节点也必须停止，但工具不检查这一点。

消息 `Master node was successfully bootstrapped` 不代表没有数据丢失，只表示工具能够完成其工作。

## 把节点从其集群分离

节点在集群间移动是不安全的，因为不同集群的集群元数据完全不同，无法安全合并两个集群的元数据。

为防止意外加入错误的集群，每个集群首次启动时创建唯一标识（集群 UUID）。每个节点记录其集群的 UUID，拒绝加入 UUID 不同的集群。

但如果节点的集群已永久故障，可能需要把它移入新集群。`elasticsearch-node detach-cluster` 命令通过重置节点的集群 UUID 把节点从其集群分离，之后它可以加入 UUID 不同的其他集群。

例如在不安全集群引导后，需要把所有其他幸存节点从旧集群分离，以便加入新的、不安全引导的集群。

只有存在至少一个幸存主节点候选节点时才能进行不安全集群引导。如果没有任何剩余主节点候选节点，集群元数据就完全丢失了。但各数据节点还包含与其分片对应的索引元数据副本，这有时允许新集群把这些分片作为悬空索引导入。在失去所有主节点候选节点后，有时可以通过创建新集群并用 `detach-cluster` 命令把幸存节点移入来恢复部分索引。新集群完全形成后，用 Dangling indices API 列出、导入或删除悬空索引。

导入悬空索引有数据丢失风险，因为数据节点可能没有最新的索引元数据副本，也不知道哪些分片副本是同步的。这意味着可能选中过期的分片副本作为主分片，且部分分片可能与导入的映射不兼容。

执行此命令可能导致任意数据丢失。仅在理解并接受可能的后果、且已穷尽所有其他集群恢复可能后才运行此工具。

使用此工具的操作序列：

1. 确认确实失去了集群中所有主节点候选节点的访问，且无法通过把数据路径移到健康硬件来修复或恢复。
2. 启动一个新集群并确认其健康。该集群可以包含一个或多个全新主节点候选节点，也可以是如上所述不安全引导的集群。
3. 停止所有剩余数据节点。
4. 在每个数据节点上运行 `elasticsearch-node detach-cluster` 工具。确认工具报告 `Node was successfully detached from the cluster`。
5. 必要时配置每个数据节点发现新集群。
6. 启动每个数据节点并确认其已加入新集群。
7. 等待所有恢复完成，检查集群数据确认是否有丢失。用 Dangling indices API 列出、导入或删除悬空索引。

消息 `Node was successfully detached from the cluster` 不代表没有数据丢失，只表示工具能够完成其工作。

## 参数

| 参数 | 描述 |
|---|---|
| `repurpose` | 节点角色变更时删除多余数据。 |
| `unsafe-bootstrap` | 不安全地把该节点引导为新的单节点集群。 |
| `detach-cluster` | 不安全地把该节点从其集群分离，以便加入其他集群。 |
| `override-version` | 覆盖数据路径中存储的版本号，使节点即使与磁盘数据不兼容也能启动。 |
| `remove-settings` | 强制从磁盘上的集群状态移除提供的持久集群设置。 |
| `-E <KeyValuePair>` | 配置一个设置。 |
| `-h, --help` | 返回所有命令参数。 |
| `-s, --silent` | 显示最少输出。 |
| `-v, --verbose` | 显示详细输出。 |

## 示例

### 把节点改为专用主节点

本例把原数据节点改为专用主节点。先在其 `elasticsearch.yml` 配置文件中更新设置为 `node.roles: [ "master" ]`，然后运行 `repurpose` 命令查找并移除多余分片数据：

```text
node$ ./bin/elasticsearch-node repurpose

    WARNING: Elasticsearch MUST be stopped before running this tool.

Found 2 shards in 2 indices to clean up
Use -v to see list of paths and indices affected
Node is being re-purposed as master and no-data. Clean-up of shard data will be performed.
Do you want to proceed?
Confirm [y/N] y
Node successfully repurposed to master and no-data.
```

### 把节点改为仅协调节点

本例把原先持有数据的节点改为仅协调节点。先更新设置为 `node.roles: []`，然后运行 `repurpose` 命令移除多余分片数据和索引元数据：

```text
node$./bin/elasticsearch-node repurpose

    WARNING: Elasticsearch MUST be stopped before running this tool.

Found 2 indices (2 shards and 2 index meta data) to clean up
Use -v to see list of paths and indices affected
Node is being re-purposed as no-master and no-data. Clean-up of index data will be performed.
Do you want to proceed?
Confirm [y/N] y
Node successfully repurposed to no-master and no-data.
```

### 移除持久集群设置

如果节点包含阻碍集群形成的持久集群设置（即无法用 Cluster update settings API 移除），可以运行以下命令移除一个或多个集群设置：

```text
node$ ./bin/elasticsearch-node remove-settings xpack.monitoring.exporters.my_exporter.host

    WARNING: Elasticsearch MUST be stopped before running this tool.

The following settings will be removed:
xpack.monitoring.exporters.my_exporter.host: "10.1.2.3"

You should only run this tool if you have incompatible settings in the
cluster state that prevent the cluster from forming.
This tool can cause data loss and its use should be your last resort.

Do you want to proceed?

Confirm [y/N] y

Settings were successfully removed from the cluster state
```

也可以用通配符移除多个设置：

```bash
node$ ./bin/elasticsearch-node remove-settings xpack.monitoring.*
```

### 移除索引设置

如果索引包含阻碍集群形成的索引设置，可以运行以下命令移除一个或多个索引设置：

```text
node$ ./bin/elasticsearch-node remove-index-settings index.my_plugin.foo

    WARNING: Elasticsearch MUST be stopped before running this tool.

You should only run this tool if you have incompatible index settings in the
cluster state that prevent the cluster from forming.
This tool can cause data loss and its use should be your last resort.

Do you want to proceed?

Confirm [y/N] y

Index settings were successfully removed from the cluster state
```

也可以用通配符移除多个索引设置：

```bash
node$ ./bin/elasticsearch-node remove-index-settings index.my_plugin.*
```

### 从集群状态移除自定义元数据

如果磁盘上的集群状态包含阻碍节点启动并加载集群状态的自定义元数据，可以运行以下命令移除：

```text
node$ ./bin/elasticsearch-node remove-customs snapshot_lifecycle

    WARNING: Elasticsearch MUST be stopped before running this tool.

The following customs will be removed:
snapshot_lifecycle

You should only run this tool if you have broken custom metadata in the
cluster state that prevents the cluster state from being loaded.
This tool can cause data loss and its use should be your last resort.

Do you want to proceed?

Confirm [y/N] y

Customs were successfully removed from the cluster state
```

### 不安全的集群引导

假设集群有五个主节点候选节点，永久失去三个，剩两个节点。

- 在第一个剩余节点上运行工具，但在确认步骤回答 `n`：

```text
node_1$ ./bin/elasticsearch-node unsafe-bootstrap

    WARNING: Elasticsearch MUST be stopped before running this tool.

Current node cluster state (term, version) pair is (4, 12)

You should only run this tool if you have permanently lost half or more
of the master-eligible nodes in this cluster, and you cannot restore the
cluster from a snapshot. This tool can cause arbitrary data loss and its
use should be your last resort. If you have multiple surviving master
eligible nodes, you should run this tool on the node with the highest
cluster state (term, version) pair.

Do you want to proceed?

Confirm [y/N] n
```

- 在第二个剩余节点上运行工具，同样在确认步骤回答 `n`：

```text
node_2$ ./bin/elasticsearch-node unsafe-bootstrap

    WARNING: Elasticsearch MUST be stopped before running this tool.

Current node cluster state (term, version) pair is (5, 3)

You should only run this tool if you have permanently lost half or more
of the master-eligible nodes in this cluster, and you cannot restore the
cluster from a snapshot. This tool can cause arbitrary data loss and its
use should be your last resort. If you have multiple surviving master
eligible nodes, you should run this tool on the node with the highest
cluster state (term, version) pair.

Do you want to proceed?

Confirm [y/N] n
```

- 由于第二个节点的 term 更大、集群状态更新，用它来不安全引导集群更好：

```text
node_2$ ./bin/elasticsearch-node unsafe-bootstrap

    WARNING: Elasticsearch MUST be stopped before running this tool.

Current node cluster state (term, version) pair is (5, 3)

You should only run this tool if you have permanently lost half or more
of the master-eligible nodes in this cluster, and you cannot restore the
cluster from a snapshot. This tool can cause arbitrary data loss and its
use should be your last resort. If you have multiple surviving master
eligible nodes, you should run this tool on the node with the highest
cluster state (term, version) pair.

Do you want to proceed?

Confirm [y/N] y
Master node was successfully bootstrapped
```

### 把节点从其集群分离

不安全引导新集群后，运行 `detach-cluster` 命令把所有剩余节点从故障集群分离，以便加入新集群：

```text
node_3$ ./bin/elasticsearch-node detach-cluster

    WARNING: Elasticsearch MUST be stopped before running this tool.

You should only run this tool if you have permanently lost all of the
master-eligible nodes in this cluster and you cannot restore the cluster
from a snapshot, or you have already unsafely bootstrapped a new cluster
by running `elasticsearch-node unsafe-bootstrap` on a master-eligible
node that belonged to the same cluster as this node. This tool can cause
arbitrary data loss and its use should be your last resort.

Do you want to proceed?

Confirm [y/N] y
Node was successfully detached from the cluster
```

### 绕过版本检查

运行 `override-version` 命令覆盖数据路径中存储的版本，使节点即使与数据路径中的数据不兼容也能启动：

```text
node$ ./bin/elasticsearch-node override-version

    WARNING: Elasticsearch MUST be stopped before running this tool.

This data path was last written by Elasticsearch version [x.x.x] and may no
longer be compatible with Elasticsearch version [y.y.y]. This tool will bypass
this compatibility check, allowing a version [y.y.y] node to start on this data
path, but a version [y.y.y] node may not be able to read this data or may read
it incorrectly leading to data loss.

You should not use this tool. Instead, continue to use a version [x.x.x] node
on this data path. If necessary, you can use reindex-from-remote to copy the
data from here into an older cluster.

Do you want to proceed?

Confirm [y/N] y
Successfully overwrote this node's metadata to bypass its version compatibility checks.
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/node-tool.html)
