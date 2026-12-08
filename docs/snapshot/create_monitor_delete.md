# 创建、监控与删除快照（Create, monitor and delete snapshots）

本指南展示如何创建、监控和删除运行中集群的快照，以及如何通过 SLM 自动创建和保留快照。

## 前置条件

- 使用 Kibana 快照与恢复功能需要集群权限 `monitor`、`manage_slm`、`cluster:admin/snapshot`、`cluster:admin/repository`，以及 monitor 索引上的 `all` 权限。
- 只能从具有已选举主节点的运行中集群拍摄快照。
- 必须向集群注册快照仓库并确保其可用。
- 集群全局元数据必须可写；如果要包含某个索引，该索引及其元数据也必须可读，且不能有阻止读取的集群或索引阻塞。

## 注意事项

- 每个快照在仓库中必须有唯一名称，重名会失败。
- 快照会自动去重，频繁拍摄对存储开销影响很小。

## 用 SLM 自动拍摄快照

### SLM 安全

可以创建 SLM 管理角色和只读角色：

```http
POST _security/role/slm-admin
{
  "cluster": ["manage_slm", "cluster:admin/snapshot/*"],
  "indices": [
    {
      "names": [".slm-history-*"],
      "privileges": ["all"]
    }
  ]
}
```

```http
POST _security/role/slm-read-only
{
  "cluster": ["read_slm"],
  "indices": [
    {
      "names": [".slm-history-*"],
      "privileges": ["read"]
    }
  ]
}
```

### 创建 SLM 策略

下例每天凌晨 1:30 拍摄所有索引的快照，包含全局状态，并保留至少 5 个、最多 50 个、30 天内的快照：

```http
PUT _slm/policy/nightly-snapshots
{
  "schedule": "0 30 1 * * ?",
  "name": "<nightly-snap-{now/d}>",
  "repository": "my_repository",
  "config": {
    "indices": "*",
    "include_global_state": true
  },
  "retention": {
    "expire_after": "30d",
    "min_count": 5,
    "max_count": 50
  }
}
```

### 手动执行策略

```http
POST _slm/policy/nightly-snapshots/_execute
```

### SLM 保留

保留计划默认按集群设置执行，可修改：

```http
PUT _cluster/settings
{
  "persistent": {
    "slm.retention_schedule": "0 30 1 * * ?"
  }
}
```

也可立即执行保留：

```http
POST _slm/_execute_retention
```

### 不同时间间隔的快照

可以分别创建小时、每日和每月策略：

```http
PUT _slm/policy/hourly-snapshots
{
  "name": "<hourly-snapshot-{now/d}>",
  "schedule": "0 0 * * * ?",
  "repository": "my_repository",
  "config": {"indices": "*", "include_global_state": true},
  "retention": {"expire_after": "1d", "min_count": 1, "max_count": 24}
}
```

```http
PUT _slm/policy/daily-snapshots
{
  "name": "<daily-snapshot-{now/d}>",
  "schedule": "0 45 23 * * ?",
  "repository": "my_repository",
  "config": {"indices": "*", "include_global_state": true},
  "retention": {"expire_after": "30d", "min_count": 1, "max_count": 31}
}
```

```http
PUT _slm/policy/monthly-snapshots
{
  "name": "<monthly-snapshot-{now/d}>",
  "schedule": "0 56 23 1 * ?",
  "repository": "my_repository",
  "config": {"indices": "*", "include_global_state": true},
  "retention": {"expire_after": "366d", "min_count": 1, "max_count": 12}
}
```

## 手动创建快照

可以用日期数学命名快照：

```http
PUT _snapshot/my_repository/%3Cmy_snapshot_%7Bnow%2Fd%7D%3E
```

也可以等待快照完成：

```http
PUT _snapshot/my_repository/my_snapshot?wait_for_completion=true
```

## 监控快照

```http
GET _snapshot/my_repository/_current
```

```http
GET _snapshot/_status
```

### 检查 SLM 历史

```http
GET _slm/stats
```

```http
GET _slm/policy/nightly-snapshots
```

## 删除或取消快照

```http
DELETE _snapshot/my_repository/my_snapshot_2099.05.06
```

如果删除操作在快照创建期间开始，快照过程会停止，并清除快照过程中创建的所有文件。

## 备份配置文件

除了快照中的数据，还应备份集群配置文件。配置信息位于每个集群节点的普通文本文件中；敏感设置值（如 Watcher 通知服务器密码）存放在二进制安全容器 `elasticsearch.keystore` 中。应备份所有节点的配置文件和 keystore。

## 备份特定特性状态

先用 Features API 查看可用特性：

```http
GET _features
```

然后在 SLM 策略的 `config.feature_states` 中指定：

```http
PUT _slm/policy/nightly-snapshots
{
  "schedule": "0 30 2 * * ?",
  "name": "<nightly-snap-{now/d}>",
  "repository": "my_repository",
  "config": {
    "indices": "*",
    "include_global_state": true,
    "feature_states": ["kibana", "security"]
  },
  "retention": {
    "expire_after": "30d",
    "min_count": 5,
    "max_count": 50
  }
}
```

## 专用集群状态快照

可以创建只包含集群状态、不包含索引的专用快照：

```http
PUT _slm/policy/nightly-cluster-state-snapshots
{
  "schedule": "0 30 2 * * ?",
  "name": "<nightly-cluster-state-snap-{now/d}>",
  "repository": "my_secure_repository",
  "config": {
    "include_global_state": true,
    "indices": "-*"
  },
  "retention": {
    "expire_after": "30d",
    "min_count": 5,
    "max_count": 50
  }
}
```

对应的数据快照可设置 `include_global_state: false`，避免两个策略都备份集群状态。

> [原文链接](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore/create-snapshots)
