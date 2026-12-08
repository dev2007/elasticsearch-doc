# Watcher 输入（Watcher inputs）

监控触发时，其输入（input）把数据加载到执行上下文。该 payload 在后续执行阶段可访问，例如可以基于输入加载的数据设置监控条件。

Watcher 支持四种输入类型：

- [Simple input](./watcher_input_simple)：把静态数据加载到执行上下文；
- [Search input](./watcher_input_search)：把搜索结果加载到执行上下文；
- [HTTP input](./watcher_input_http)：把 HTTP 请求结果加载到执行上下文；
- [Chain input](./watcher_input_chain)：用一系列输入加载数据到执行上下文。

如果没有为监控定义输入，会向执行上下文加载空 payload。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/input.html)
