# 快照生命周期管理（Snapshot lifecycle management，SLM）

SLM 可自动创建和管理快照，满足定期备份和保留策略需求。8.18 中原来的 SLM 独立章节已合并到「创建、监控与删除快照」页面，本节给出要点。

## 安全与角色

SLM 管理角色需要 `manage_slm` 和 `cluster:admin/snapshot/*` 集群权限，以及 `.slm-history-*` 索引上的 `all` 权限；只读角色需要 `read_slm` 和 `.slm-history-*` 的 `read` 权限。示例见[创建、监控与删除快照](./create_monitor_delete)。

## 自动备份教程要点

1. 注册快照仓库。
2. 创建 SLM 策略，指定调度计划、快照名称、仓库、索引范围和全局状态。
3. 可选：配置保留策略 `expire_after`、`min_count`、`max_count`。
4. 在 Kibana 的 Snapshot and Restore 界面查看策略执行历史，或用 API 手动执行。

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

## 快照保留

保留计划由 `slm.retention_schedule` 集群设置控制，可用 `POST _slm/_execute_retention` 立即执行。保留操作会删除超过 `expire_after` 的快照，同时遵守 `min_count` 和 `max_count` 限制。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/snapshot-lifecycle-management.html)
