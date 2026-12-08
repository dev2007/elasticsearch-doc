# Painless 脚本语言（Painless scripting language）

Painless 是一种高性能、安全的脚本语言，专为 Elasticsearch 设计。可以使用 Painless 在 Elasticsearch 支持脚本的任何地方安全地编写内联脚本和存储脚本。

Painless 围绕以下核心原则提供了大量能力：

- **安全性**：确保集群安全至关重要。为此，Painless 使用细粒度白名单，粒度可到类的成员级别。任何不在白名单中的内容都会导致编译错误。完整的可用类、方法和每个脚本上下文的字段列表请参见 Painless API 参考。
- **性能**：Painless 直接编译为 JVM 字节码，以利用 JVM 提供的所有可能优化。Painless 通常还避免那些需要在运行时做额外较慢检查的特性。
- **简洁性**：Painless 实现的语法对任何有基本编码经验的人都自然熟悉。它使用 Java 语法的一个子集，并加入了一些改进，以提升可读性、减少样板代码。

## 开始编写脚本

准备用 Painless 编写脚本了吗？可以学习如何编写第一个脚本。如果已经熟悉 Painless，请参阅 Painless 语言规范，了解 Painless 语法和语言特性的详细描述。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting-painless.html)
