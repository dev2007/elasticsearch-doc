# Migrate（迁移）

允许的阶段：warm、cold。

通过更新 `index.routing.allocation.include._tier_preference` 索引设置，把索引移动到与当前阶段对应的数据层。ILM 会自动在 warm 和 cold 阶段注入 migrate 动作。要阻止自动迁移，可以显式加入 migrate 动作并把 `enabled` 选项设为 `false`。

如果 cold 阶段定义了 searchable snapshot 动作，cold 阶段不会自动注入 migrate 动作，因为受管索引会直接使用同一套 `_tier_preference` 机制挂载到目标层。

warm 阶段中，migrate 动作把 `index.routing.allocation.include._tier_preference` 设为 `data_warm,data_hot`，把索引移到 warm tier 的节点；如果没有 warm 节点，则回退到 hot tier。

cold 阶段中，migrate 动作把该设置设为 `data_cold,data_warm,data_hot`，把索引移到 cold tier；如果没有 cold 节点则回退到 warm tier，如果也没有 warm 节点则回退到 hot tier。

frozen 阶段不允许使用 migrate 动作。frozen 阶段直接使用 `data_frozen` 的 tier 首选项挂载可搜索快照，把索引移到 frozen tier 的节点。

hot 阶段也不允许使用 migrate 动作。初始索引分配是自动完成的，也可以手动或通过索引模板配置。

## 选项

- `enabled`（可选，布尔值）：控制 ILM 是否在该阶段自动迁移索引，默认 `true`。

## 示例

下例的策略指定了 allocate 动作，在 ILM 把索引迁移到 warm 节点前先减少副本数。显式指定 migrate 动作并非必需——除非禁用迁移，ILM 会自动执行它。

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "migrate": {},
          "allocate": {
            "number_of_replicas": 1
          }
        }
      }
    }
  }
}
```

## 禁用自动迁移

下例中 migrate 动作被禁用，allocate 动作把索引分配给 `rack_id` 为 one 或 two 的节点：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "migrate": {
            "enabled": false
          },
          "allocate": {
            "include": {
              "rack_id": "one,two"
            }
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-migrate.html)
