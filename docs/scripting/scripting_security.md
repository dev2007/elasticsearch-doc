# 脚本与安全（Scripting and security）

Painless 和 Elasticsearch 实现了多层安全机制，为安全运行脚本构建纵深防御策略。

Painless 使用细粒度白名单，任何不在白名单中的内容都会导致编译错误。这是脚本纵深防御策略的第一层。

第二层是 Java Security Manager。作为启动序列的一部分，Elasticsearch 启用 Java Security Manager 以限制部分代码可以执行的操作。Painless 用 Java Security Manager 作为额外防线，防止脚本执行写文件、监听套接字等操作。

Elasticsearch 在 Linux 上使用 seccomp、macOS 上使用 Seatbelt、Windows 上使用 ActiveProcessLimit 作为额外安全层，防止 Elasticsearch 派生或运行其他进程。

最后，scripted metrics 聚合中使用的脚本可以被限制为指定的脚本列表，或完全禁止，从而防止用户运行特别慢或资源密集的聚合查询。

可以修改以下脚本设置，限制允许运行的脚本类型并控制脚本可运行的上下文。要实现纵深防御策略中的更多层，请遵循 Elasticsearch 安全原则。

## 允许的脚本类型设置

Elasticsearch 支持两种脚本类型：inline 和 stored。默认配置允许运行两种类型。要限制运行的脚本类型，把 `script.allowed_types` 设为 `inline` 或 `stored`；要阻止任何脚本运行，设为 `none`。

如果使用 Kibana，请把 `script.allowed_types` 设为 `both` 或 `inline`。某些 Kibana 功能依赖内联脚本，如果不允许内联脚本，这些功能将无法按预期工作。

例如，只允许运行内联脚本而不允许存储脚本：

```yaml
script.allowed_types: inline
```

## 允许的脚本上下文设置

默认允许所有脚本上下文。使用 `script.allowed_contexts` 设置指定允许的上下文；要禁止所有上下文，设为 `none`。

例如，只允许脚本在评分和更新上下文中运行：

```yaml
script.allowed_contexts: score, update
```

## scripted metrics 聚合中允许的脚本

默认情况下，scripted metrics 聚合允许所有脚本。要限制允许的脚本集合，把 `search.aggs.only_allowed_metric_scripts` 设为 `true`，并通过 `search.aggs.allowed_inline_metric_scripts` 和/或 `search.aggs.allowed_stored_metric_scripts` 提供允许的脚本。

要禁止某种脚本类型，可以省略对应的脚本列表，或将其设为空数组。当两个脚本列表都非空时，给定的存储脚本和内联脚本都会被允许。

下例只允许 4 个指定的存储脚本，不允许内联脚本：

```yaml
search.aggs.only_allowed_metric_scripts: true
search.aggs.allowed_inline_metric_scripts: []
search.aggs.allowed_stored_metric_scripts:
   - script_id_1
   - script_id_2
   - script_id_3
   - script_id_4
```

相反，下例允许指定的内联脚本但不允许存储脚本：

```yaml
search.aggs.only_allowed_metric_scripts: true
search.aggs.allowed_inline_metric_scripts:
   - 'state.transactions = []'
   - 'state.transactions.add(doc.some_field.value)'
   - 'long sum = 0; for (t in state.transactions) { sum += t } return sum'
   - 'long sum = 0; for (a in states) { sum += a } return sum'
search.aggs.allowed_stored_metric_scripts: []
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting-security.html)
