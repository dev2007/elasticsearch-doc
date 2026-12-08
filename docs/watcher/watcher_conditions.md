# Watcher 条件（Watcher conditions）

条件决定监控是否执行其动作。Watcher 在执行输入（以及可选转换）之后求值条件；只有条件为真时才执行动作。

支持的条件类型：

- [Always condition](./watcher_condition_always)：始终为真；
- [Never condition](./watcher_condition_never)：始终为假；
- [Compare condition](./watcher_condition_compare)：比较上下文值与阈值；
- [Array compare condition](./watcher_condition_array_compare)：对数组元素比较；
- [Script condition](./watcher_condition_script)：用 Painless 脚本实现复杂条件。

条件可以访问执行上下文中的 `ctx` 对象，包括 `ctx.payload`、`ctx.execution_time` 和 `ctx.trigger`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/condition.html)
