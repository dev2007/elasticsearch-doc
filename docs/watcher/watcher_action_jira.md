# Jira 动作（Jira action）

jira 动作可在 Jira 中创建问题（issue），适合把告警自动转为工单。

前置条件：在 Elasticsearch 中配置 Jira 账号，包括 URL 和认证信息，放在 `xpack.notification.jira` 设置中。

```http
PUT _watcher/watch/log_event_watch
{
  "trigger": {"schedule": {"interval": "5m"}},
  "input": {
    "search": {
      "request": {
        "indices": "log-events",
        "body": {
          "query": {"match": {"status": "error"}}
        }
      }
    }
  },
  "condition": {
    "compare": {"ctx.payload.hits.total": {"gt": 5}}
  },
  "actions": {
    "create_jira_issue": {
      "jira": {
        "account": "monitoring",
        "project": "OPS",
        "issuetype": "Bug",
        "summary": "High error count in log-events",
        "description": "Found {{ctx.payload.hits.total}} errors",
        "priority": "High"
      }
    }
  }
}
```

常用参数：

- `account`：Jira 账号配置名称；
- `project`：项目 key；
- `issuetype`：问题类型；
- `summary`、`description`：摘要和描述，支持模板；
- `priority`、`labels`、`components`：其他 Jira 字段；
- `fields`：自定义字段。

认证信息属于敏感数据，应存放在 Elasticsearch keystore 中，并可结合 Watcher 敏感数据加密。连接 TLS 端点时可能遇到 OpenJDK CA 证书缺失导致的 TLS 错误，可升级 JDK 解决。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/actions-jira.html)
