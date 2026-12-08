# Watcher 工作原理（How Watcher works）

可以添加监控（watch），让它在满足条件时自动执行动作。条件通常基于加载到监控中的数据，即 Watch Payload。该 payload 可来自不同数据源：Elasticsearch 搜索结果、外部 HTTP 服务，或两者的组合。

例如，可以配置一个监控：当日志搜索显示最近 5 分钟内 503 错误过多时，给系统管理员发邮件。

## 监控执行阶段

监控执行时依次进行以下阶段：

1. **调度触发**：按计划触发监控；
2. **输入**：执行输入，把数据加载到执行上下文（payload）；
3. **条件**：对 payload 求条件，判断是否继续；
4. **转换（可选）**：对 payload 做搜索、脚本或链式转换；
5. **动作**：条件为真时执行一个或多个动作。

如果条件为假，监控不会执行动作。

## 执行上下文

每个执行都有上下文，包含触发时间、监控元数据、输入 payload、条件结果和动作结果。动作可以通过 `ctx` 访问这些数据。

## 调度与节流

监控按调度触发，例如每 5 分钟一次。可以配置节流（throttling），限制同一监控在指定时间窗口内执行动作的次数，避免重复告警。

## 监控历史

Watcher 在 `.watch-history-*` 索引中记录每次执行，包括触发时间、查询结果、条件是否满足以及动作执行情况。可以用这些记录排查告警为何触发或未触发。

## 示例

下例每 5 分钟搜索日志中的 503 错误，错误数大于 0 时记录到索引：

```http
PUT _watcher/watch/503_watch
{
  "trigger": {
    "schedule": {
      "interval": "5m"
    }
  },
  "input": {
    "search": {
      "request": {
        "indices": ["logs"],
        "body": {
          "query": {
            "match": {
              "response": 503
            }
          }
        }
      }
    }
  },
  "condition": {
    "compare": {
      "ctx.payload.hits.total": {
        "gt": 0
      }
    }
  },
  "actions": {
    "index_payload": {
      "index": {
        "index": "503_errors"
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/how-watcher-works.html)
