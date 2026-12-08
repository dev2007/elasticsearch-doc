# Rollup API 快速参考（Rollup API quick reference）

此功能自 8.11.0 起已弃用。Rollup 将在未来版本中移除，请迁移到降采样。

大多数 rollup 端点的基础路径是：

```text
/_rollup/
```

## `/job/`

- `PUT /_rollup/job/<job_id>`：创建 rollup 任务
- `GET /_rollup/job`：列出 rollup 任务
- `GET /_rollup/job/<job_id>`：获取 rollup 任务详情
- `POST /_rollup/job/<job_id>/_start`：启动 rollup 任务
- `POST /_rollup/job/<job_id>/_stop`：停止 rollup 任务
- `DELETE /_rollup/job/<job_id>`：删除 rollup 任务

## `/data/`

- `GET /_rollup/data/<index_pattern>/_rollup_caps`：获取 Rollup 能力
- `GET /<index_name>/_rollup/data/`：获取 Rollup 索引能力

## `/<index_name>/`

- `GET /<index_name>/_rollup_search`：搜索 rollup 数据

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/rollup-api-quickref.html)
