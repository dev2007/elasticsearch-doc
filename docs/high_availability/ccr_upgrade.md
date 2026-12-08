# 使用 CCR 升级集群（Upgrading clusters using cross-cluster replication）

正在使用跨集群复制的集群需要谨慎升级。以下情况可能导致滚动升级期间索引跟随失败：

- 尚未升级的集群会拒绝从已升级集群复制过来的新索引设置或映射类型；
- 当索引跟随退化为基于文件的恢复时，尚未升级集群的节点会拒绝来自已升级集群节点的索引文件。这是 Lucene 不向后兼容造成的限制。

在启用跨集群复制的集群上执行滚动升级的方式，取决于单向和双向索引跟随。

## 单向跟随

单向配置中，一个集群只包含 leader 索引，另一个只包含 follower 索引。应先升级包含 follower 索引的集群，再升级包含 leader 索引的集群。这样 follower 集群始终能理解从 leader 复制过来的新设置和映射类型。

升级 follower 集群期间，复制会继续；升级 leader 集群时，如果 follower 集群已升级，则能接受新索引文件和设置。

## 双向跟随

双向配置中，每个集群都同时有 leader 和 follower 索引。必须临时暂停其中一个方向的复制，并让另一个方向继续，然后按顺序升级集群。

一种常见做法是：

1. 暂停从集群 A 到集群 B 的复制；
2. 升级集群 A；
3. 恢复 A 到 B 的复制，并暂停 B 到 A 的复制；
4. 升级集群 B；
5. 恢复 B 到 A 的复制。

升级完成后，确认两个方向的复制都正常，且 follower 索引没有处于暂停或失败状态。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ccr-upgrading.html)
