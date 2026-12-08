# 教程：自定义内置 ILM 策略（Customize built-in ILM policies）

Elasticsearch 提供以下供 Elastic Agent 使用的内置 ILM 策略：

- `logs@lifecycle`
- `metrics@lifecycle`
- `synthetics@lifecycle`

本教程以使用 `logs-*-*` 索引模式的日志数据流为例，自定义 `logs@lifecycle` 策略。

## 场景

期望的生命周期行为：

1. 写入索引的主分片大小达到 50GB 或存在 30 天时滚动。
2. 滚动后索引在 hot tier 保留 30 天。
3. 滚动 30 天后：移到 warm tier、把副本数设为 1、强制合并为 1 个段。
4. 滚动 90 天后删除索引。

## 前置条件

- 一个包含 hot 和 warm 数据层的集群；
- 已安装并配置 Elastic Agent 向 Elasticsearch 发送日志。

## 复制策略

不要直接编辑受管策略。在 Kibana 中开启「包含受管系统策略」，选择 `logs@lifecycle`，另存为新策略（例如 `logs-custom`）。

可以先查看原策略：

```http
GET _ilm/policy/logs@lifecycle
```

然后使用新策略名调用 `PUT _ilm/policy/...`，不要覆盖 `logs@lifecycle`。

## 修改策略

在副本中设置滚动、warm 阶段和 delete 阶段。由于受管策略的副本可能仍被标记为受管，需要把 `_meta.managed` 设为 `false`。

```http
PUT _ilm/policy/logs-custom
{
  "policy": {
    "_meta": {
      "managed": false,
      "description": "Custom logs lifecycle policy"
    },
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "30d"
          }
        }
      },
      "warm": {
        "min_age": "30d",
        "actions": {
          "allocate": {
            "number_of_replicas": 1
          },
          "forcemerge": {
            "max_num_segments": 1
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

- hot 阶段：主分片大小达到 50gb 或存在 30 天时滚动。
- warm 阶段：滚动 30 天后进入，副本数设为 1，强制合并为 1 个段。
- delete 阶段：滚动 90 天后删除。

## 应用策略

要把自定义策略应用到 Elastic Agent 的日志索引，创建 `logs@custom` 组件模板；受管的 `logs` 索引模板会自动引用该组件模板。

```http
PUT _component_template/logs@custom
{
  "template": {
    "settings": {
      "index": {
        "lifecycle": {
          "name": "logs-custom"
        }
      }
    }
  }
}
```

然后验证 `logs` 索引模板包含该自定义组件模板：

```http
GET _index_template/logs
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/example-using-index-lifecycle-policy.html)
