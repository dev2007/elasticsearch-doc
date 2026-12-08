# 约定与术语（Conventions and Terminology）

为清晰起见，有必要先明确某些词语的含义：根据读者对 SQL 与 Elasticsearch 的熟悉程度不同，同样的表述可能传达不同的意思。

本文档虽然力求完整，但假定读者对 Elasticsearch 和/或 SQL 有**基本**了解。如果并非如此，也可以继续阅读文档，但对不清楚的主题请做好记录，并通过 Elasticsearch 主文档或公开的丰富 SQL 资料进一步学习（优秀资源太多，无法一一列举）。

一般而言，Elasticsearch SQL 顾名思义提供了面向 Elasticsearch 的 SQL 接口。因此，只要可能，它首先遵循 SQL 的术语和约定。然而其底层引擎是 Elasticsearch，Elasticsearch SQL 正是为此而生，所以 SQL 中不存在或无法正确映射的特性与概念也会出现在 Elasticsearch SQL 中。最后还要说明，Elasticsearch SQL 尽量遵循[最小惊讶原则](https://en.wikipedia.org/wiki/Principle_of_least_astonishment)，不过和世间万物一样，一切都是相对的。

## 子页面

- [SQL 与 Elasticsearch 的概念映射](./sql_mapping_concepts)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-concepts.html)
