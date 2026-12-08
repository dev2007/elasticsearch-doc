# Downsample（降采样）

允许的阶段：hot、warm、cold。

对时间序列数据索引（TSDS）做聚合，并按配置的时间间隔为每个指标字段存储预先计算好的统计摘要（min、max、sum、value_count 和 avg）。例如，每 10 秒采样一次的指标索引可以降采样为按小时的索引：一小时内的所有文档被汇总为单个文档，存储在降采样索引中。

该动作对应 downsample API。

生成的降采样索引名为 `downsample-<原索引名>-<随机 uuid>`。如果 ILM 对数据流的一个后备索引执行降采样，降采样索引会成为同一数据流的后备索引，并删除源索引。

要在 hot 阶段使用 downsample 动作，必须存在 rollover 动作；如果没有配置 rollover，ILM 会拒绝该策略。

## 选项

- `fixed_interval`（必需，字符串）：数据降采样到的固定时间间隔。

## 示例

```http
PUT _ilm/policy/datastream_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_docs": 1
          },
          "downsample": {
            "fixed_interval": "1h"
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-downsample.html)
