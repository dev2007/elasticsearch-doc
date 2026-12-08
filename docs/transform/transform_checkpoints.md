# 检查点工作原理（How transform checkpoints work）

transform 每次查询源索引都会创建一个检查点。批处理 transform 只有一个检查点；持续 transform 会随着新数据摄入不断创建并处理检查点。检查点让 transform 能从上次中断处继续，并在节点故障后保持韧性。

## 使用摄取时间戳同步 transform

持续 transform 需要一个时间字段来识别新数据。如果源数据没有合适的业务时间字段，可以用 ingest pipeline 在文档写入时添加摄取时间戳：

```http
PUT _ingest/pipeline/set_ingest_time
{
  "description": "Set ingest timestamp.",
  "processors": [
    {
      "set": {
        "field": "event.ingested",
        "value": "{{{_ingest.timestamp}}}"
      }
    }
  ]
}
```

随后可以把 `event.ingested` 用作 `sync.time.field`，并配合 `delay` 处理摄取延迟。

## 变更检测启发式

持续 transform 会在每个检查点检测自上次检查以来发生变化的实体，并把这些实体作为 terms 查询传给 composite 聚合，一页一页处理，然后更新目标索引。如果某些实体的时间字段没有更新，或更新不在检查范围内，这些变化不会被检测到。

## 错误处理

transform 是持久化任务。运行出错时会进入失败状态并保留在集群状态中，需要删除任务或解决根本原因后重新启动。轻量审计消息存储在 `.transform-notifications-read` 索引中，可按 `transform_id` 搜索；也可以用 get transform statistics API 查看状态和失败信息。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-checkpoints.html)
