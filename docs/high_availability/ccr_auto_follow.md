# 管理自动跟随模式（Manage auto-follow patterns）

要复制时间序列索引，可以配置自动跟随模式，让系列中的每个新索引自动被复制。每当远程集群上新索引的名称匹配自动跟随模式时，本地集群就会添加对应的 follower 索引。

自动跟随模式只匹配远程集群上已打开且所有主分片都已启动的索引。它不匹配不能用于 CCR 的索引，例如关闭的索引或可搜索快照。应避免使用会匹配带读或写阻塞索引的自动跟随模式，因为这些阻塞会阻止 follower 索引复制这些索引。

也可以为数据流创建自动跟随模式。当远程集群生成新的后备索引时，如果数据流名称匹配自动跟随模式，该索引及其数据流会被自动跟随。如果在创建自动跟随模式之后才创建数据流，所有后备索引都会被自动跟随。

由 CCR 从远程集群复制的数据流受到保护，不能在本地 rollover。可以用 promote data stream API 把这些数据流转换为普通数据流。

自动跟随模式与索引生命周期管理（ILM）配合尤其有用，因为 ILM 可能持续在包含 leader 索引的集群上创建新索引。

要从 Kibana 的 Stack Management 使用 CCR 自动跟随模式，请在侧边导航选择 Cross-Cluster Replication，然后选择「自动跟随模式」标签页。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ccr-auto-follow.html)
