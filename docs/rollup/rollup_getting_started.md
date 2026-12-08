# Rollup 入门（Getting started with rollups）

此功能自 8.11.0 起已弃用。Rollup 将在未来版本中移除，请迁移到降采样。从 8.15.0 起，在没有 rollup 使用记录的集群中调用 put job API 会失败，并提示 rollup 弃用和计划移除；集群需已有 rollup 任务或 rollup 索引才允许执行该 API。

要使用 Rollup，需要创建一个或多个「Rollup 任务」。这些任务在后台持续运行，对你指定的一个或多个索引做汇总，并把汇总文档放入另一个你选择的索引。

假设有一系列保存传感器数据的每日索引（`sensor-2017-01-01`、`sensor-2017-01-02` 等），样本文档如下：

```json
{"timestamp": 1516729294000, "temperature": 200, "voltage": 5.2, "node": "a"}
```

## 创建 rollup 任务

希望把这些文档汇总为每小时摘要，这样就可以按任意一小时或更长间隔生成报告和仪表板。任务示例：

```http
PUT _rollup/job/sensor
{
  "index_pattern": "sensor-*",
  "rollup_index": "sensor_rollup",
  "cron": "*/30 * * * * ?",
  "page_size": 1000,
  "groups": {
    "date_histogram": {
      "field": "timestamp",
      "fixed_interval": "60m"
    },
    "terms": {
      "fields": ["node"]
    }
  },
  "metrics": [
    {
      "field": "temperature",
      "metrics": ["min", "max", "sum"]
    },
    {
      "field": "voltage",
      "metrics": ["avg"]
    }
  ]
}
```

任务的 ID 为 `sensor`（URL 中 `PUT _rollup/job/sensor`），要汇总的索引模式为 `"sensor-*"`，汇总摘要保存在 `sensor_rollup` 索引。

`cron` 参数控制任务何时以及多久激活一次。任务触发时，会从上一次激活停止的地方继续汇总。配置为每 30 秒运行时，任务处理最近 30 秒写入 `sensor-*` 索引的数据；若配置为每天午夜运行，则处理最近 24 小时的数据。选择取决于你希望汇总多「实时」，以及是否希望持续处理或移到非高峰时段。

接着定义 `groups`，本质上是定义以后查询数据时希望透视的维度。本例的分组允许在 `timestamp` 字段上使用 `date_histogram` 聚合（按小时汇总），也允许在 `node` 字段上运行 terms 聚合。

**date histogram 间隔与 cron 计划**

任务的 cron 每 30 秒运行，但 date_histogram 按 60 分钟间隔汇总。两者关系如下：date_histogram 控制保存数据的粒度，数据按小时汇总，无法以更细粒度查询；cron 只控制进程何时查找新数据，每 30 秒检查是否有新的一小时数据并汇总，没有则继续休眠。

对大间隔（1h）配置很小的 cron（30s）通常没有意义，因为多数激活只会直接休眠，但也没有错误，任务会正确处理。

定义分组后，接着配置要收集的指标。默认每个组只收集 `doc_counts`。要让汇总有用，通常添加平均值、最小值、最大值等指标。本例中保存 `temperature` 字段的 min/max/sum 和 `voltage` 字段的 avg。

**平均值不可组合？**

用过 rollup 的人对平均值会谨慎。如果为 10 分钟间隔保存平均值，它通常对更大间隔无用：不能把六个 10 分钟平均值再平均得到小时平均值，平均值的平均值不等于总平均值。因此其他系统要么不提供平均能力，要么为多个间隔分别存储平均值。

Rollup 会保存所定义时间间隔的 `count` 和 `sum`，从而可以重建任意大于等于定义间隔的平均值。这以最小存储成本提供最大灵活性，也不需要担心平均值准确性（没有平均值的平均值）。

创建任务后返回：

```json
{"acknowledged": true}
```

## 启动任务

任务创建后处于非活动状态，需要启动才开始处理数据（这样可以在不删除配置的情况下临时暂停）。

```http
POST _rollup/job/sensor/_start
```

## 搜索汇总结果

任务运行并处理一些数据后，可以用 Rollup search 端点搜索。Rollup 的设计让你可以继续使用熟悉的 Query DSL 语法，只是运行在汇总数据上。

例如：

```http
GET sensor_rollup/_rollup_search
{
  "size": 0,
  "aggregations": {
    "max_temperature": {
      "max": {
        "field": "temperature"
      }
    }
  }
}
```

这是计算 `temperature` 最大值的简单聚合，但发送到 `sensor_rollup` 索引而非原始 `sensor-*` 索引，并使用 `_rollup_search` 端点；其他语法与预期完全一致。结果与普通聚合响应类似：

```json
{
  "took": 102,
  "timed_out": false,
  "terminated_early": false,
  "_shards": ...,
  "hits": {
    "total": {"value": 0, "relation": "eq"},
    "max_score": 0.0,
    "hits": []
  },
  "aggregations": {
    "max_temperature": {"value": 202.0}
  }
}
```

唯一显著区别是 Rollup 搜索结果的 `hits` 为零，因为不再真正搜索原始实时数据。

这里有几个要点：数据虽按小时间隔汇总并按节点名分区，但运行的查询只是计算所有文档的最大温度；任务中配置的 `groups` 不是查询的必需元素，只是可以分区的额外维度。其次，请求和响应语法与正常 DSL 几乎相同，易于集成到仪表板和应用。

还可以用定义的分组字段构造更复杂的查询：

```http
GET sensor_rollup/_rollup_search
{
  "size": 0,
  "aggregations": {
    "timeline": {
      "date_histogram": {
        "field": "timestamp",
        "fixed_interval": "7d"
      },
      "aggs": {
        "nodes": {
          "terms": {
            "field": "node"
          },
          "aggs": {
            "max_temperature": {
              "max": {
                "field": "temperature"
              }
            },
            "avg_voltage": {
              "avg": {
                "field": "voltage"
              }
            }
          }
        }
      }
    }
  }
}
```

注意这里 date_histogram 使用 `7d` 间隔而非 `60m`。

## 结论

本快速入门简要概述了 Rollup 的核心功能。设置 Rollup 时还有更多提示和注意事项，详见本节其余内容；也可以浏览 REST API 快速参考了解可用能力。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/rollup-getting-started.html)
