# SQL 与 Elasticsearch 的概念映射（Mapping concepts across SQL and Elasticsearch）

SQL 和 Elasticsearch 对数据组织方式的称呼不同（语义也有差异），但本质上的目的是相同的。

从最底层开始，大致对应关系如下：

| SQL | Elasticsearch | 描述 |
|---|---|---|
| column（列） | field（字段） | 两者在最底层都把数据存储在具名条目中，条目具有多种数据类型并包含一个值。SQL 称之为列，Elasticsearch 称之为字段。注意 Elasticsearch 的字段可以包含同一类型的多个值（本质上是一个列表），而 SQL 的列只能包含该类型的一个值。Elasticsearch SQL 会尽力保留 SQL 语义，并视查询情况拒绝那些返回多值字段的查询。 |
| row（行） | document（文档） | 列和字段不会独立存在，它们属于一行或一个文档。两者语义略有差异：行往往更严格（有更多约束），文档则相对灵活宽松（仍然有结构）。 |
| table（表） | index（索引） | 执行 SQL 查询或 Elasticsearch 查询的目标对象。 |
| schema（模式） | 隐式（implicit） | 在 RDBMS 中，schema 主要是表的命名空间，通常用作安全边界。Elasticsearch 没有等价概念。但启用安全功能后，Elasticsearch 会自动实施安全约束，使某个角色只能看到它允许访问的数据（用 SQL 术语说，就是它的 schema）。 |
| catalog 或 database（目录/数据库） | cluster instance（集群实例） | 在 SQL 中，catalog 和 database 可互换使用，表示一组 schema，也就是若干表。在 Elasticsearch 中，可用索引的集合被归组到一个集群里。语义也略有不同：database 本质上又是一个命名空间（可能对数据存储方式产生影响），而 Elasticsearch 集群是一个运行时实例，或者更准确地说，是一组至少一个 Elasticsearch 实例（通常以分布式方式运行）。实践中，SQL 在一个实例中可以有多个 catalog，而 Elasticsearch 只能有一个。 |
| cluster（集群） | cluster（联邦集群） | 传统 SQL 中，cluster 指包含若干 catalog 或数据库的单个 RDBMS 实例（见上文）。Elasticsearch 中也沿用这个词，但语义更明确：RDBMS 通常只有单台机器上运行的单个实例（非分布式），而 Elasticsearch 相反，默认就是分布式、多实例的。此外，Elasticsearch 集群可以通过联邦方式连接其他集群，因此 cluster 可以指：单个集群——通常分布在不同机器上、运行在同一个命名空间中的多个 Elasticsearch 实例；多个集群——每个集群有自己的命名空间，通过联邦配置互连（参见跨集群搜索）。 |

可以看到，这些概念之间并非严格一一对应，语义也有些差异，但共同点多于差异。事实上，得益于 SQL 的声明式特性，许多概念可以透明地迁移到 Elasticsearch 中，后续材料中也可能会混用两套术语。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/_mapping_concepts_across_sql_and_elasticsearch.html)
