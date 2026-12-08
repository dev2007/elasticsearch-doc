# Watcher 入门（Getting started with Watcher）

要开始使用 Watcher，需要设置一个监控（watch），让它在满足条件时自动执行动作。基本步骤：

1. **调度监控并定义输入**：调度（schedule）控制监控触发频率；输入（input）获取要评估的数据。
2. **添加条件**：检查是否需要发送告警。
3. **配置动作**：条件满足时执行的操作，如发邮件或调用 webhook。

## 调度并定义输入

例如，每 10 秒搜索一次 `logs` 索引中的错误，并把结果加载到监控中：

```http
PUT _watcher/watch/log_error_watch
{
  "trigger": {
    "schedule": {
      "interval": "10s"
    }
  },
  "input": {
    "search": {
      "request": {
        "indices": ["logs"],
        "body": {
          "query": {
            "match": {
              "message": "error"
            }
          }
        }
      }
    }
  }
}
```

调度通常配置为较低频率，这里设为 10 秒是为了便于演示。

## 添加条件

条件决定监控是否触发动作。例如，当错误数大于 0 时：

```json
"condition": {
  "compare": {
    "ctx.payload.hits.total": {
      "gt": 0
    }
  }
}
```

## 配置动作

例如把结果写入索引：

```json
"actions": {
  "index_payload": {
    "index": {
      "index": "log_errors"
    }
  }
}
```

完整监控定义由调度、输入、条件和动作四部分组成。创建后可以用 execute watch API 手动测试，用 get watch API 查看定义，用 activate/deactivate API 启用或停用。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/watcher-getting-started.html)
