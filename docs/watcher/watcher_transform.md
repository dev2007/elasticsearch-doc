# Payload transforms（Payload 转换）

payload transform 处理并改变监控执行上下文中的 payload，为动作准备数据。Watcher 支持三种转换类型：search、script 和 chain。

payload transform 是可选的。如果未定义，动作直接使用输入加载的 payload。

可以在两个位置定义 payload transform：

- 作为监控定义的顶层结构：在任何动作执行前转换 payload；
- 作为动作定义的一部分：只在该动作执行前转换 payload，且只作用于该动作。

如果所有动作都需要相同的 payload 视图，应在监控级别定义转换；如果每个动作需要不同视图，应在各自动作中定义各自的转换。

下例同时定义了监控级转换和 `my_webhook` 动作级转换：

```http
PUT _watcher/watch/my_watch
{
  "trigger": {"schedule": {"interval": "1h"}},
  "input": {"simple": {}},
  "condition": {"always": {}},
  "transform": {
    "search": {
      "request": {
        "body": {"query": {"match_all": {}}}
      }
    }
  },
  "actions": {
    "my_webhook": {
      "transform": {
        "script": "return ctx.payload.hits"
      },
      "webhook": {
        "host": "host.domain",
        "port": 8089,
        "path": "/notify/{{ctx.watch_id}}"
      }
    }
  }
}
```

## 子页面

- [Search payload transform](./watcher_transform_search)
- [Script payload transform](./watcher_transform_script)
- [Chain payload transform](./watcher_transform_chain)

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform.html)
