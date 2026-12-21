# ES|QL 查询入门（Getting started with ES|QL queries）

本页是帮助你开始使用 ES|QL 的教程。

## 前提条件

本教程中的示例使用来自虚构组织的 web 服务器日志样例数据。按以下步骤创建并填充样例索引：

```console
PUT sample_data
{
  "mappings": {
    "properties": {
      "client_ip": { "type": "ip" },
      "message": { "type": "keyword" }
    }
  }
}

PUT sample_data/_bulk
{"index":{}}
{"@timestamp":"2023-10-23T12:15:03.360Z","client_ip":"172.21.2.162","message":"Connected to 10.1.0.3","event_duration":3450233}
{"index":{}}
{"@timestamp":"2023-10-23T12:27:28.948Z","client_ip":"172.21.2.113","message":"Connected to 10.1.0.2","event_duration":2764889}
{"index":{}}
{"@timestamp":"2023-10-23T13:33:34.937Z","client_ip":"172.21.0.5","message":"Disconnected","event_duration":1232382}
{"index":{}}
{"@timestamp":"2023-10-23T13:51:54.732Z","client_ip":"172.21.3.15","message":"Connection error","event_duration":725448}
{"index":{}}
{"@timestamp":"2023-10-23T13:52:55.015Z","client_ip":"172.21.3.15","message":"Connection error","event_duration":8268153}
{"index":{}}
{"@timestamp":"2023-10-23T13:53:55.832Z","client_ip":"172.21.3.15","message":"Connection error","event_duration":5033755}
{"index":{}}
{"@timestamp":"2023-10-23T13:55:01.543Z","client_ip":"172.21.3.15","message":"Connected to 10.1.0.1","event_duration":1756467}
```

## 运行 ES|QL 查询

ES|QL 查询 API 请求的一般结构：

```console
POST /_query?format=txt
{
  "query": """

  """
}
```

例如，要从 `sample_data` 索引检索数据：

```console
POST /_query?format=txt
{
  "query": """
    FROM sample_data
  """
}
```

## 你的第一个 ES|QL 查询

查询以 `FROM` 命令开头，后跟要读取的索引名称：

```esql
FROM sample_data
```

ES|QL 关键字与命令不区分大小写，因此 `from sample_data` 等价。

## 处理命令

把命令通过管道（`|`）依次连接即可对数据逐步处理：

```esql
FROM sample_data
| LIMIT 3
```

也可以写在单行：

```esql
FROM sample_data | LIMIT 3
```

### 排序

用 `SORT` 命令按一列或多列排序：

```esql
FROM sample_data
| SORT @timestamp DESC
```

### 查询数据

用 `WHERE` 命令构造条件查询：

```esql
FROM sample_data
| WHERE event_duration > 5000000
```

对字符串可用通配符等运算符：

```esql
FROM sample_data
| WHERE message LIKE "Connected*"
```

## 链式处理命令

多个处理命令可以依次链接：

```esql
FROM sample_data
| SORT @timestamp DESC
| LIMIT 3
```

## 计算值

用 `EVAL` 命令计算并追加新列：

```esql
FROM sample_data
| EVAL duration_ms = event_duration / 1000000.0
```

`EVAL` 可以引用自身前面定义的列，还可以对值取整：

```esql
FROM sample_data
| EVAL duration_ms = ROUND(event_duration / 1000000.0, 1)
```

## 计算统计

用 `STATS` 命令按列聚合计算统计值：

```esql
FROM sample_data
| STATS median_duration = MEDIAN(event_duration)
```

可以一次计算多个统计值：

```esql
FROM sample_data
| STATS median_duration = MEDIAN(event_duration), max_duration = MAX(event_duration)
```

用 `BY` 子句按客户 IP 分组计算中位时长：

```esql
FROM sample_data
| STATS median_duration = MEDIAN(event_duration) BY client_ip
```

## 访问列

含特殊字符的列名需要用反引号引用。例如 `EVAL` 定义的表达式列：

```esql
FROM sample_data
| EVAL event_duration/1000000.0
```

统计该列时：

```esql
FROM sample_data
| EVAL event_duration/1000000.0
| STATS MEDIAN(`event_duration/1000000.0`)
```

## 创建直方图

用 `BUCKET` 函数把时间戳分组到等宽的时间桶：

```esql
FROM sample_data
| STATS c = COUNT(*) BY bucket = BUCKET(@timestamp, 24, "2023-10-23T00:00:00Z", "2023-10-23T23:59:59Z")
```

结合 `KEEP` 与 `STATS` 绘制每小时的中位时长直方图：

```esql
FROM sample_data
| KEEP @timestamp, event_duration
| STATS median_duration = MEDIAN(event_duration) BY bucket = BUCKET(@timestamp, 24, "2023-10-23T00:00:00Z", "2023-10-23T23:59:59Z")
```

## 数据充实

创建充实策略所需索引与策略：

```console
PUT clientips
{
  "mappings": {
    "properties": {
      "client_ip": { "type": "keyword" },
      "env": { "type": "keyword" }
    }
  }
}

PUT clientips/_bulk
{"index":{}}
{"client_ip":"172.21.0.5","env":"Development"}
{"index":{}}
{"client_ip":"172.21.2.113","env":"QA"}
{"index":{}}
{"client_ip":"172.21.2.162","env":"QA"}
{"index":{}}
{"client_ip":"172.21.3.15","env":"Production"}
{"index":{}}
{"client_ip":"172.21.3.16","env":"Production"}

PUT /_enrich/policy/clientip_policy
{
  "match": {
    "indices": "clientips",
    "match_field": "client_ip",
    "enrich_fields": ["env"]
  }
}

PUT /_enrich/policy/clientip_policy/_execute?wait_for_completion=false
```

用 `ENRICH` 命令把充实索引的数据与日志数据合并：

```esql
FROM sample_data
| KEEP @timestamp, client_ip, event_duration
| EVAL client_ip = TO_STRING(client_ip)
| ENRICH clientip_policy ON client_ip WITH env
```

按环境计算中位时长的统计值：

```esql
FROM sample_data
| KEEP @timestamp, client_ip, event_duration
| EVAL client_ip = TO_STRING(client_ip)
| ENRICH clientip_policy ON client_ip WITH env
| STATS median_duration = MEDIAN(event_duration) BY env
```

## 数据处理

ES|QL 支持 `DISSECT` 与 `GROK` 命令从非结构化字符串（如日志行）提取结构化字段：

```esql
FROM sample_data
| DISSECT message "Connected to %{server_ip}"
```

结合 `STATS` 统计各服务器 IP 的连接数：

```esql
FROM sample_data
| WHERE STARTS_WITH(message, "Connected to")
| DISSECT message "Connected to %{server_ip}"
| STATS COUNT(*) BY server_ip
```

## 了解更多

参见 ES|QL reference 与 Using ES|QL 文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-getting-started.html)
