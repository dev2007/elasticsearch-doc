# 管理跨集群复制（Manage cross-cluster replication）

可以用以下信息管理跨集群复制任务，例如检查复制进度、暂停和恢复复制、重建 follower 索引，以及终止复制。

要从 Kibana 开始使用跨集群复制，进入 Management > Stack Management，在侧边导航中选择 Cross-Cluster Replication。

## 检查复制统计

在 Kibana 的 Cross-Cluster Replication 界面可以查看每个 follower 索引的复制状态，也可以用 follower 索引的 stats API：

```http
GET follower_index/_ccr/stats
```

## 暂停与恢复复制

可以暂停 follower 索引的索引跟随，之后再恢复：

```http
POST follower_index/_ccr/pause_follow
```

```http
POST follower_index/_ccr/resume_follow
```

暂停会停止从 leader 拉取变更；恢复后从暂停处继续。

## 重建 follower 索引

如果需要重新创建 follower 索引，可先暂停跟随、关闭并删除 follower，然后重新创建：

```http
POST follower_index/_ccr/pause_follow
POST follower_index/_close
DELETE follower_index
PUT follower_index
{
  "remote_cluster": "leader_cluster",
  "leader_index": "leader_index"
}
```

重建会重新走远程恢复过程，从 leader 复制当前数据。

## 终止复制

如果只是想保留已复制的数据而不再跟随，可以取消跟随（unfollow）：

```http
POST follower_index/_ccr/unfollow
```

取消跟随后，follower 索引变成普通可写索引，不再从 leader 拉取变更。

## 故障排查提示

- 如果读请求失败且原因可恢复（如网络故障），follower 分片会自动重试；否则会暂停，需要手动恢复。
- 如果 leader 的分片历史保留租约过期且缺失操作已被丢弃，follower 无法自动恢复，必须重建。
- follower 索引是只读的，写入请求必须发往 leader 索引。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ccr-managing.html)
