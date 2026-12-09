# Script payload transform（脚本 payload 转换）

script payload transform 用脚本处理监控执行上下文中的 payload。脚本对 `ctx.payload` 进行求值，返回值会成为新的 payload。

```http
PUT _watcher/watch/my_watch
{
  "transform": {
    "script": "return ctx.payload.hits"
  }
}
```

脚本返回的值会替换执行上下文中的 payload，因此后续动作看到的是处理后的结果。

脚本使用 Painless 语言，可以访问执行上下文中的字段，例如过滤或重塑数据。例如只保留 hits 数组中的特定字段：

```http
PUT _watcher/watch/my_watch
{
  "transform": {
    "script": {
      "source": """
        def transformed = new ArrayList();
        for (hit in ctx.payload.hits.hits) {
          transformed.add(hit._id);
        }
        return transformed;
      """
    }
  }
}
```

也可以把 script transform 定义在动作内部，只作用于该动作。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-script.html)
