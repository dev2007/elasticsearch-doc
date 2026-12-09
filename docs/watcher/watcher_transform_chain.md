# Chain payload transform（链式 payload 转换）

chain payload transform 按顺序执行一系列转换，并把最后一个转换的输出作为新的 payload。适合需要把数据依次经过多个转换的场景。

```http
PUT _watcher/watch/my_watch
{
  "transform": {
    "chain": {
      "transforms": [
        {
          "search": {
            "request": {
              "body": {
                "query": {
                  "match": {"priority": "error"}
                }
              }
            }
          }
        },
        {
          "script": "return ctx.payload.hits.hits"
        }
      ]
    }
  }
}
```

上例先执行搜索，再用脚本把结果缩减为 hits 数组。链中的每个转换按顺序执行，前一个转换的输出成为下一个转换的输入。

和 search、script transform 一样，chain transform 可以定义在监控级别，也可以定义在单个动作内部。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-chain.html)
