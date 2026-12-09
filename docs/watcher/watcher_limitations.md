# Watcher 限制（Watcher limitations）

## 文件脚本变更不会更新监控

如果监控引用了文件中的脚本，修改文件系统上的脚本不会更新监控本身。

目前重新加载监控中文件脚本的唯一方法是删除监控并重新创建。

## 安全集成

启用安全功能时，监控会存储创建监控的用户在当时被允许执行的信息。这意味着如果权限随时间变化，监控仍能以创建监控时存在的权限执行。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/watcher-limitations.html)
