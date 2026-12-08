# 设置跨集群复制（Set up cross-cluster replication）

可以在两个数据中心的两组集群之间设置跨集群复制（CCR）。跨数据中心复制数据有以下好处：

- 让数据更靠近用户或应用服务器，减少延迟和响应时间；
- 让关键任务应用能够承受数据中心或区域中断；
- 支持地理上就近的读取。

本指南将学习如何：

1. 配置包含 leader 索引的远程集群；
2. 创建 follower 索引；
3. 配置自动跟随模式（可选），为新时间序列索引自动创建 follower。

## 前置条件

- 安装两个 Elasticsearch 集群（本地集群和远程集群）；
- 获取包含 CCR 功能的许可；
- leader 索引必须启用软删除（7.0.0 及以后创建的索引默认启用）。

## 配置远程集群

在本地集群上把远程集群添加到集群设置中，指定远程集群的地址和名称：

```http
PUT _cluster/settings
{
  "persistent": {
    "cluster": {
      "remote": {
        "leader_cluster": {
          "seeds": ["remote-host:9300"]
        }
      }
    }
  }
}
```

## 创建 leader 索引

在远程集群上创建带软删除的 leader 索引：

```http
PUT leader_index
{
  "settings": {
    "index.soft_deletes.enabled": true
  }
}
```

## 创建 follower 索引

在本地集群上创建 follower 索引，引用远程集群和 leader 索引：

```http
PUT follower_index
{
  "remote_cluster": "leader_cluster",
  "leader_index": "leader_index"
}
```

## 检查复制状态

可以用 follower 索引的 stats API 检查复制进度：

```http
GET follower_index/_ccr/stats
```

要验证复制的数据，可在本地集群搜索 follower 索引：

```http
GET follower_index/_search
```

## 自动跟随模式

如果希望新索引自动被跟随，可以配置自动跟随模式：

```http
PUT _ccr/auto_follow/my_auto_follow_pattern
{
  "remote_cluster": "leader_cluster",
  "leader_index_patterns": ["logs-*"],
  "follow_index_pattern": "{{leader_index}}-follower"
}
```

更多细节参见[管理自动跟随模式](./ccr_auto_follow)。

> [原文链接](https://www.elastic.co/docs/deploy-manage/tools/cross-cluster-replication/set-up-cross-cluster-replication)
