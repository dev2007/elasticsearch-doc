# 监控 Elasticsearch 集群状态（Watching the status of an Elasticsearch cluster）

可以轻松配置一个监控来跟踪集群健康状况：调度监控并定义获取集群健康状态的输入，添加条件判断健康状态，并在状态为 RED 时执行动作。

## 调度监控并添加输入

最简单的调度方式是固定间隔。下例每 10 秒运行一次（实际配置应使用更长间隔，试验后记得删除监控）：

```http
PUT _watcher/watch/cluster_health_watch
{
  "trigger": {
    "schedule": {"interval": "10s"}
  }
}
```

要用 HTTP 输入调用集群健康 API 加载状态：

```http
PUT _watcher/watch/cluster_health_watch
{
  "trigger": {
    "schedule": {"interval": "10s"}
  },
  "input": {
    "http": {
      "request": {
        "host": "localhost",
        "port": 9200,
        "path": "/_cluster/health"
      }
    }
  }
}
```

如果使用安全功能，还需要提供认证凭据：

```http
PUT _watcher/watch/cluster_health_watch
{
  "trigger": {
    "schedule": {"interval": "10s"}
  },
  "input": {
    "http": {
      "request": {
        "host": "localhost",
        "port": 9200,
        "path": "/_cluster/health",
        "auth": {
          "basic": {
            "username": "elastic",
            "password": "x-pack-test-password"
          }
        }
      }
    }
  }
}
```

建议创建一个只具备此类监控所需最小权限的用户。根据集群配置，可能还需要 keystore、truststore 或证书等设置。

查看监控历史可以看到每次执行都会记录集群状态：

```http
GET .watcher-history*/_search
{
  "sort": [
    {"result.execution_time": "desc"}
  ]
}
```

## 添加条件

条件求值输入加载的数据，判断是否需要执行动作。可以检查状态是否为 RED：

```http
PUT _watcher/watch/cluster_health_watch
{
  "trigger": {
    "schedule": {"interval": "10s"}
  },
  "input": {
    "http": {
      "request": {
        "host": "localhost",
        "port": 9200,
        "path": "/_cluster/health"
      }
    }
  },
  "condition": {
    "compare": {
      "ctx.payload.status": {"eq": "red"}
    }
  }
}
```

要查看条件是否满足，可以查询：

```http
GET .watcher-history*/_search?pretty
{
  "query": {
    "match": {"result.condition.met": true}
  }
}
```

## 执行动作

监控的真正能力在于根据告警做出响应。可以添加动作，在状态为 RED 时索引集群状态信息或发送邮件：

```http
PUT _watcher/watch/cluster_health_watch
{
  "trigger": {
    "schedule": {"interval": "10s"}
  },
  "input": {
    "http": {
      "request": {
        "host": "localhost",
        "port": 9200,
        "path": "/_cluster/health"
      }
    }
  },
  "condition": {
    "compare": {
      "ctx.payload.status": {"eq": "red"}
    }
  },
  "actions": {
    "send_email": {
      "email": {
        "to": "username@example.org",
        "subject": "Cluster Status Warning",
        "body": "Cluster status is RED"
      }
    }
  }
}
```

要让 Watcher 发送邮件，必须在 `elasticsearch.yml` 中配置邮件账户（通过 `xpack.notification.email.account` 属性）并重启 Elasticsearch。如果邮件账户启用了高级安全选项，发送邮件可能还需要额外步骤。

## 删除监控

由于该监控每 10 秒运行一次，试验完成后务必删除：

```http
DELETE _watcher/watch/cluster_health_watch
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/watch-cluster-status.html)
