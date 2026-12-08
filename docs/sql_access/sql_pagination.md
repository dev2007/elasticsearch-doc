# 对大型响应分页（Paginating through a large response）

沿用上一节的示例，可以通过回传 `cursor` 字段继续获取下一页。对于 CSV、TSV 和 TXT 格式，游标在 `Cursor` HTTP 请求头中返回。

```http
POST /_sql?format=json
{
  "cursor": "sDXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAEWYUpOYklQMHhRUEtld3RsNnFtYU1hQQ==:BAFmBGRhdGUBZgVsaWtlcwFzB21lc3NhZ2UBZgR1c2Vy9f///w8="
}
```

返回内容类似：

```json
{
  "rows" : [
    ["Dan Simmons",        "Hyperion",             482,  "1989-05-26T00:00:00.000Z"],
    ["Iain M. Banks",      "Consider Phlebas",     471,  "1987-04-23T00:00:00.000Z"],
    ["Neal Stephenson",    "Snow Crash",           470,  "1992-06-01T00:00:00.000Z"],
    ["Frank Herbert",      "God Emperor of Dune",  454,  "1981-05-28T00:00:00.000Z"],
    ["Frank Herbert",      "Children of Dune",     408,  "1976-04-21T00:00:00.000Z"]
  ],
  "cursor" : "sDXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAEWODRMaXBUaVlRN21iTlRyWHZWYUdrdw==:BAFmBmF1dGhvcgFmBG5hbWUBZgpwYWdlX2NvdW50AWYMcmVsZWFzZV9kYXRl9f///w8="
}
```

注意，`columns` 对象只出现在第一页。

当结果中不再返回 `cursor` 时，表示已到达最后一页。与 Elasticsearch 的 scroll 类似，SQL 可能在 Elasticsearch 中保留状态以支持游标；与 scroll 不同，接收到最后一页就足以保证 Elasticsearch 中的状态被清除。

要提前清除状态，可以使用 clear cursor API：

```http
POST /_sql/close
{
  "cursor": "sDXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAEWYUpOYklQMHhRUEtld3RsNnFtYU1hQQ==:BAFmBGRhdGUBZgVsaWtlcwFzB21lc3NhZ2UBZgR1c2Vy9f///w8="
}
```

可能返回：

```json
{
  "succeeded" : true
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-pagination.html)
