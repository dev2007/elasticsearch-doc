# 恢复快照（Restore a snapshot）

## 前置条件

恢复数据流前，确保集群包含匹配的、启用了数据流的索引模板，否则数据流无法滚动或创建后备索引：

```http
GET _index_template/*?filter_path=index_templates.name,index_templates.index_template.index_patterns,index_templates.index_template.data_stream
```

## 查看可用快照

```http
GET _snapshot
```

```http
GET _snapshot/my_repository/*?verbose=false
```

## 恢复索引或数据流

### 删除后恢复

```http
DELETE my-index
DELETE _data_stream/logs-my_app-default
```

```http
POST _snapshot/my_repository/my_snapshot_2099.05.06/_restore
{
  "indices": "my-index,logs-my_app-default"
}
```

### 恢复时重命名

```http
POST _snapshot/my_repository/my_snapshot_2099.05.06/_restore
{
  "indices": "my-index,logs-my_app-default",
  "rename_pattern": "(.+)",
  "rename_replacement": "restored-$1"
}
```

也可以先删除原索引，再用 reindex 把恢复的索引重命名为原名：

```http
DELETE my-index
POST _reindex
{
  "source": {"index": "restored-my-index"},
  "dest": {"index": "my-index"}
}
```

对于数据流，需要指定 `op_type: create`：

```http
DELETE _data_stream/logs-my_app-default
POST _reindex
{
  "source": {"index": "restored-logs-my_app-default"},
  "dest": {
    "index": "logs-my_app-default",
    "op_type": "create"
  }
}
```

## 恢复特性状态

先查看快照内容：

```http
GET _snapshot/my_repository/my_snapshot_2099.05.06
```

然后只恢复指定特性状态：

```http
POST _snapshot/my_repository/my_snapshot_2099.05.06/_restore
{
  "feature_states": ["geoip"],
  "include_global_state": false,
  "indices": "-*"
}
```

## 恢复整个集群

恢复整个集群前，通常应先停止可能干扰恢复的功能，例如 GeoIP 下载器、ILM 历史索引、ILM、机器学习、监控、Watcher 和 Universal Profiling：

```http
PUT _cluster/settings
{
  "persistent": {
    "ingest.geoip.downloader.enabled": false,
    "indices.lifecycle.history_index_enabled": false
  }
}
```

```http
POST _ilm/stop
POST _ml/set_upgrade_mode?enabled=true
PUT _cluster/settings
{"persistent":{"xpack.monitoring.collection.enabled":false}}
POST _watcher/_stop
PUT _cluster/settings
{"persistent":{"xpack.profiling.templates.enabled":false}}
```

删除现有数据流和索引后恢复：

```http
PUT _cluster/settings
{"persistent":{"action.destructive_requires_name":false}}
DELETE _data_stream/*?expand_wildcards=all
DELETE *?expand_wildcards=all
POST _snapshot/my_repository/my_snapshot_2099.05.06/_restore
{"indices":"*","include_global_state":true}
```

恢复后再重新启用上述功能，并把 `action.destructive_requires_name` 恢复为 `null`。

## 监控恢复

```http
GET _cluster/health
GET my-index/_recovery
GET _cat/shards?v=true&h=index,shard,prirep,state,node,unassigned.reason&s=state
GET _cluster/allocation/explain
{"index":"my-index","shard":0,"primary":false,"current_node":"my-node"}
```

## 取消恢复

取消恢复的方法是删除正在恢复的索引或数据流：

```http
DELETE my-index
DELETE _data_stream/logs-my_app-default
```

## 恢复到不同集群

可以在恢复时覆盖索引设置：

```http
POST _snapshot/my_repository/my_snapshot_2099.05.06/_restore
{
  "indices": "my-index,logs-my_app-default",
  "index_settings": {
    "index.number_of_replicas": 1
  }
}
```

## 常见错误

- **Cannot restore index [index] because an open index with same name already exists in the cluster**：恢复前删除同名索引，或使用重命名。
- **Cannot restore index [index] with [x] shards from a snapshot of index [snapshot-index] with [y] shards**：目标集群或索引设置导致分片数不匹配，需要检查模板与恢复设置。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/snapshots-restore-snapshot.html)
