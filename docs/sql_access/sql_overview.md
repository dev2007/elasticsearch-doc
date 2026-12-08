# SQL 概览（Overview）

Elasticsearch SQL 旨在为 Elasticsearch 提供一个强大而轻量的 SQL 接口。

## 简介

Elasticsearch SQL 是一项允许对 Elasticsearch 实时执行类 SQL 查询的功能。无论使用 REST 接口、命令行还是 JDBC，任何客户端都可以使用 SQL 在 Elasticsearch 内部原生地搜索和聚合数据。可以把 Elasticsearch SQL 看作一个「翻译器」：它同时理解 SQL 和 Elasticsearch，借助 Elasticsearch 的能力，让大规模数据的实时读取和处理变得简单。

## 为什么选择 Elasticsearch SQL？

**原生集成**

Elasticsearch SQL 从零开始就是为 Elasticsearch 构建的。每个查询都会根据底层存储情况，在相关节点上高效执行。

**无外部组件**

查询 Elasticsearch 不需要额外的硬件、进程、运行时或库。Elasticsearch SQL 运行在 Elasticsearch 集群内部，消除了多余的外部组件。

**轻量高效**

Elasticsearch SQL 并没有抽象掉 Elasticsearch 及其搜索能力——恰恰相反，它包容并公开 SQL，使用同样的声明式、简洁方式支持真正的实时全文搜索。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-overview.html)
