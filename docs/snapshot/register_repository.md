# 注册快照仓库（Register a snapshot repository）

快照仓库是快照的集群外存储位置。在创建或恢复快照前必须注册仓库。

本指南涵盖：

- 注册快照仓库；
- 验证仓库是否可用；
- 清理仓库以移除不需要的文件。

## 前置条件

- 使用 Kibana 的快照与恢复功能需要以下权限：
  - 集群权限：`monitor`、`manage_slm`、`cluster:admin/snapshot` 和 `cluster:admin/repository`；
  - 索引权限：对 monitor 索引的 `all`。
- 注册仓库时集群全局元数据必须可写，确保没有阻止写入的集群阻塞。

## 注意事项

- 每个快照仓库都是独立互不共享的，Elasticsearch 不会在仓库之间共享数据。
- 集群应只注册某个仓库存储桶一次。如果多个集群注册同一仓库，只能有一个集群有写权限，其他集群应注册为只读。这可以防止多个集群同时写入导致内容损坏，也避免 Elasticsearch 缓存仓库内容，使其他集群的变更立即可见。
- 升级到新版本时可以继续使用原来的仓库。如果仓库被多个集群访问，它们应具有相同版本。仓库被某个版本修改后，旧版本可能无法正确访问；但仍可通过把升级前拍摄的快照恢复到升级前版本的集群来从失败升级中恢复。

## 管理仓库

可以通过两种方式注册和管理快照仓库：

- Kibana 的 Snapshot and Restore 功能：主菜单 → Stack Management > Snapshot and Restore > Repositories，点击「注册仓库」。
- Elasticsearch 快照仓库管理 API。

## 仓库类型

支持的类型取决于部署方式。

**Elasticsearch Service** 会自动注册 `found-snapshots` 仓库，并用它和 `cloud-snapshot-policy` 定期拍摄集群快照。也可以把该仓库用于自己的 SLM 策略或存储可搜索快照。该仓库特定于每个部署，但同一账号同一区域下的部署可以互相恢复。Elasticsearch Service 还支持 Azure、GCS、AWS S3、source-only 等类型。

**自管集群** 支持内置类型：Azure、GCS、AWS S3、共享文件系统、只读 URL、source-only。官方插件还提供 HDFS。也可以使用完全兼容的替代实现，例如 MinIO 提供 AWS S3 API 的替代实现。

某些存储系统声称兼容但不完全模拟其行为。Elasticsearch 要求完全兼容：替代实现必须支持相同 API 端点、失败时返回相同错误，并在多节点并发访问时提供等效的一致性保证和性能。可以用 Repository analysis API 做基本适用性检查。

## 验证仓库

注册仓库时，Elasticsearch 会自动验证它在所有主节点和数据节点上可用且功能正常。可以把 create snapshot repository API 的 `verify` 参数设为 `false` 禁用验证（Kibana 中不能禁用）：

```http
PUT _snapshot/my_unverified_backup?verify=false
{
  "type": "fs",
  "settings": {
    "location": "my_unverified_backup_location"
  }
}
```

也可以手动验证：

```http
POST _snapshot/my_unverified_backup/_verify
```

成功时返回用于验证的节点列表；失败时返回错误。还可以用 repository analysis API 做更彻底的测试。

## 清理仓库

仓库可能随时间积累不被任何现有快照引用的数据。这是快照功能在创建失败场景中的数据安全保证和分布式特性造成的。这些未引用数据不会影响性能或安全，但会占用额外空间。可以运行清理操作：

```http
POST _snapshot/my_repository/_cleanup
```

返回：

```json
{
  "results": {
    "deleted_bytes": 20,
    "deleted_blobs": 5
  }
}
```

具体数值是近似还是精确取决于仓库实现。删除的 blob 数非零说明发现并清理了未引用 blob。删除快照时大多会自动执行这些清理操作，如果经常删除快照，手动清理通常收益很小。

## 备份仓库

可能希望为仓库做独立备份，以便日后重建当前状态。备份期间必须确保 Elasticsearch 不向仓库写入，方法是把仓库从有写权限的集群注销；或者如果底层存储支持，先做原子文件系统快照再备份该快照。

不要依赖本节之外的方法备份仓库，否则副本可能捕获不一致的数据视图。不要用单节点文件系统快照作为备份机制；应使用 Elasticsearch 快照与恢复功能把集群内容复制到单独仓库，然后可选地对该仓库做文件系统快照。

从备份恢复仓库时，必须在内容完全恢复后才把仓库注册到 Elasticsearch。注册期间修改仓库内容可能导致不可读或静默丢失内容。恢复后先用 Verify repository integrity API 验证完整性再使用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/snapshots-register-repository.html)
