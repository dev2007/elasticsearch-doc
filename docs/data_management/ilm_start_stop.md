# 启动和停止索引生命周期管理（Start and stop ILM）

默认情况下，索引生命周期管理（ILM）服务处于 `RUNNING` 状态，并管理所有具有生命周期策略的索引。

可以停止 ILM 以暂停对所有索引的管理操作。常见原因包括计划维护，或进行可能影响 ILM 动作执行的集群变更。

ILM 停止时，SLM 操作也会暂停。在 ILM 重启前不会按计划创建快照，正在进行的快照不受影响。

## 查看 ILM 状态

使用 get status API 查看 ILM 服务的当前状态：

```http
GET _ilm/status
```

正常运行时 ILM 报告 `RUNNING`。响应的 `operation_mode` 字段表示当前操作模式。

## 停止 ILM

使用 stop API 停止 ILM 服务，暂停所有生命周期策略的执行：

```http
POST _ilm/stop
```

ILM 会运行所有策略到可以安全停止的位置。停止过程中状态为 `STOPPING`；所有策略都到达安全停止点后，状态变为 `STOPPED`。

计划中的 SLM 快照会暂停到 ILM 重启，正在进行的快照不受影响。

## 启动 ILM

使用 start API 重启 ILM，恢复策略执行：

```http
POST _ilm/start
```

启动后服务进入 `RUNNING` 状态，并从中断处继续执行策略。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/start-stop-ilm.html)
