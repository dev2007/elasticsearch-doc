# 运行异步 SQL 搜索（Run an async SQL search）

默认情况下，SQL 搜索是同步的：它们等待完整结果后再返回响应。但跨大型数据集或冻结数据搜索时，结果可能需要更长时间。

为避免长时间等待，可以运行异步 SQL 搜索。将 `wait_for_completion_timeout` 设置为你愿意等待同步结果的时间：

```http
POST _sql?format=json
{
  "wait_for_completion_timeout": "2s",
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

如果搜索在该时间内没有完成，就会转为异步。API 返回：

- 搜索的 id。
- `is_partial` 值为 `true`，表示搜索结果不完整。
- `is_running` 值为 `true`，表示搜索仍在后台运行。

对于 CSV、TSV 和 TXT 响应，API 会改为在相应的 `Async-ID`、`Async-partial` 和 `Async-running` HTTP 请求头中返回这些值。

```json
{
  "id": "FnR0TDhyWUVmUmVtWXRWZER4MXZiNFEad2F5UDk2ZVdTVHV1S0xDUy00SklUdzozMTU=",
  "is_partial": true,
  "is_running": true,
  "rows": [ ]
}
```

要查看异步搜索的进度，可使用搜索 ID 调用 get async SQL search status API：

```http
GET _sql/async/status/FnR0TDhyWUVmUmVtWXRWZER4MXZiNFEad2F5UDk2ZVdTVHV1S0xDUy00SklUdzozMTU=
```

如果 `is_running` 和 `is_partial` 都为 `false`，说明异步搜索已完成并返回完整结果：

```json
{
  "id": "FnR0TDhyWUVmUmVtWXRWZER4MXZiNFEad2F5UDk2ZVdTVHV1S0xDUy00SklUdzozMTU=",
  "is_running": false,
  "is_partial": false,
  "expiration_time_in_millis": 1611690295000,
  "completion_status": 200
}
```

要获取结果，可使用搜索 ID 调用 get async SQL search API。如果搜索仍在运行，可通过 `wait_for_completion_timeout` 指定等待时间，也可以指定响应格式：

```http
GET _sql/async/FnR0TDhyWUVmUmVtWXRWZER4MXZiNFEad2F5UDk2ZVdTVHV1S0xDUy00SklUdzozMTU=?wait_for_completion_timeout=2s&format=json
```

## 更改搜索保留期

默认情况下，Elasticsearch 将异步 SQL 搜索保存五天。此后，即使搜索仍在运行，Elasticsearch 也会删除该搜索及其结果。要更改保留期，可使用 `keep_alive` 参数：

```http
POST _sql?format=json
{
  "keep_alive": "2d",
  "wait_for_completion_timeout": "2s",
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

之后可以使用 get async SQL search API 的 `keep_alive` 参数更改保留期。新保留期从请求运行后开始计算：

```http
GET _sql/async/FmdMX2pIang3UWhLRU5QS0lqdlppYncaMUpYQ05oSkpTc3kwZ21EdC1tbFJXQToxOTI=?keep_alive=5d&wait_for_completion_timeout=2s&format=json
```

可以使用 delete async SQL search API 在 `keep_alive` 期限结束前删除异步搜索。如果搜索仍在运行，Elasticsearch 会取消它：

```http
DELETE _sql/async/delete/FmdMX2pIang3UWhLRU5QS0lqdlppYncaMUpYQ05oSkpTc3kwZ21EdC1tbFJXQToxOTI=
```

## 存储同步 SQL 搜索

默认情况下，Elasticsearch 只存储异步 SQL 搜索。要保存同步搜索，需指定 `wait_for_completion_timeout` 并将 `keep_on_completion` 设为 `true`：

```http
POST _sql?format=json
{
  "keep_on_completion": true,
  "wait_for_completion_timeout": "2s",
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

如果 `is_partial` 和 `is_running` 均为 `false`，说明该搜索是同步的且返回了完整结果：

```json
{
  "id": "Fnc5UllQdUVWU0NxRFNMbWxNYXplaFEaMUpYQ05oSkpTc3kwZ21EdC1tbFJXQTo0NzA=",
  "is_partial": false,
  "is_running": false,
  "rows": ...,
  "columns": ...,
  "cursor": ...
}
```

之后可以使用搜索 ID 通过 get async SQL search API 获取相同结果。保存的同步搜索仍受 `keep_alive` 保留期约束；期限结束后，Elasticsearch 会删除搜索结果。也可以使用 delete async SQL search API 删除已保存的搜索。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-async.html)
