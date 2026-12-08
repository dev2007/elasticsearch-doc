# 教程：使用 ILM 自动滚动（Automate rollover with ILM）

可以使用 ILM 为带时间戳的数据自动执行滚动和生命周期管理。对于只追加的时间序列数据，建议使用数据流：写操作进入当前写入索引，读操作搜索所有后备索引。

## 用数据流管理时间序列数据

步骤：创建生命周期策略，创建定义数据流并应用 ILM 的索引模板，然后验证生命周期进度。Beats 和 Logstash 的 Elasticsearch 输出可以自动设置生命周期策略。

### 创建生命周期策略

示例策略包含一个 hot 阶段：当 `max_primary_shard_size` 达到 50GB 或 `max_age` 达到 30 天时滚动；还包含一个 `min_age` 为 90 天的 delete 阶段。`min_age` 相对于滚动时间，而非索引创建时间，默认值为 `0ms`。

```http
PUT _ilm/policy/timeseries_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50GB",
            "max_age": "30d"
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

### 创建索引模板以创建数据流并应用生命周期策略

当文档写入 `timeseries` 时，该模板生效。`data_stream` 定义创建数据流，`index.lifecycle.name` 应用 `timeseries_policy`。

```http
PUT _index_template/timeseries_template
{
  "index_patterns": ["timeseries"],
  "data_stream": {},
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "timeseries_policy"
    }
  }
}
```

### 创建数据流

向 `timeseries` 写入文档会创建数据流及其第一个后备索引，例如 `.ds-timeseries-2099.03.08-000001`。文档包含 `"@timestamp": "1591890611"`。滚动时会创建第二个后备索引 `.ds-timeseries-2099.03.08-000002` 并成为写入索引。

```http
POST timeseries/_doc
{
  "message": "logged the request",
  "@timestamp": "1591890611"
}
```

### 检查生命周期进度

使用 ILM explain API 查看阶段、动作、步骤、时间、策略，以及错误或阻塞进度：

```http
GET .ds-timeseries-*/_ilm/explain
```

## 不使用数据流管理时间序列数据

数据流是只追加的。如果经常发送多个具有相同 `_id` 的文档并期望「后写覆盖」，可以改用带写入索引的索引别名。同一个生命周期策略可以复用。

### 创建索引模板以应用生命周期策略

该模板应用于匹配 `timeseries-*` 的索引，设置生命周期策略和滚动别名 `timeseries`（使用 rollover 动作时必须配置）。

```http
PUT _index_template/timeseries_template
{
  "index_patterns": ["timeseries-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "timeseries_policy",
      "index.lifecycle.rollover_alias": "timeseries"
    }
  }
}
```

### 用写入索引别名引导初始时间序列索引

创建初始索引 `timeseries-000001` 并把它设为 `timeseries` 别名的写入索引。索引名必须匹配模板模式并以数字结尾；滚动时数字递增，例如变为 `timeseries-000002`。

```http
PUT timeseries-000001
{
  "aliases": {
    "timeseries": {
      "is_write_index": true
    }
  }
}
```

### 检查生命周期进度

对别名方式同样使用 ILM explain API，目标改为 `timeseries-*`：

```http
GET timeseries-*/_ilm/explain
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/getting-started-index-lifecycle-management.html)
