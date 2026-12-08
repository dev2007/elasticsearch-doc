# 配置生命周期策略（Configure a lifecycle policy）

要让 ILM 管理索引，必须在 `index.lifecycle.name` 索引设置中指定有效策略。

要为滚动索引配置生命周期策略，需要创建策略并把它加入索引模板。要用策略管理不滚动的索引，可以在创建索引时指定生命周期策略，也可以直接把策略应用到现有索引。

ILM 策略存储在全局集群状态中，可以在创建快照时把 `include_global_state` 设为 `true`，从而将策略包含在快照中。恢复快照时会恢复全局状态中的所有策略，并覆盖名称相同的本地策略。

为 Beats 或 Logstash Elasticsearch 输出插件启用索引生命周期管理时，必要的策略和配置更改会自动应用。可以修改默认策略，但不需要显式配置策略或引导初始索引。

## 创建生命周期策略

在 Kibana 中打开菜单，进入「Stack Management > Index Lifecycle Policies」，点击「创建策略」，指定各生命周期阶段以及每个阶段要执行的动作。底层调用创建或更新策略 API。

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "25GB"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

- 索引达到 25GB 时滚动；
- 索引在滚动 30 天后删除。

参数说明：

- `my_policy`：生命周期策略名称。
- `policy.phases.hot.actions.rollover.max_primary_shard_size`：主分片达到 25GB 时滚动索引。
- `policy.phases.delete.min_age`：delete 阶段的最小存在时间为 30 天。
- `policy.phases.delete.actions.delete`：删除索引。

如果一个或多个分片包含 200000000 个或更多文档，rollover 动作会隐式强制滚动数据流或别名。通常分片在达到 25GB 之前很久就会达到 2 亿文档，但对于节省空间的数据集并非如此；超过 2 亿文档时搜索性能很可能会显著下降，这就是内置限制的原因。

## 用索引模板应用生命周期策略

要使用会触发 `rollover` 动作的策略，需要在用于创建新索引的索引模板中配置该策略。要指定策略名称和用于引用滚动索引的别名。

`index.lifecycle.rollover_alias` 只有在使用别名管理 ILM 时才需要，使用数据流时不需要。

```http
PUT _index_template/my_template
{
  "index_patterns": ["test-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "my_policy",
      "index.lifecycle.rollover_alias": "test-alias"
    }
  }
}
```

参数说明：

- `my_template`：索引模板名称。
- `index_patterns`：使用该模板的索引名模式，`test-*` 匹配所有以 `test-` 开头的新索引。
- `template.settings.number_of_shards`：主分片数。
- `template.settings.number_of_replicas`：副本分片数。
- `template.settings.index.lifecycle.name`：应用到新索引的生命周期策略。
- `template.settings.index.lifecycle.rollover_alias`：引用受生命周期策略管理索引的别名，别名方式必需，数据流不需要。

## 创建初始受管索引

如果不使用推荐的数据流，需要手动创建第一个受策略管理的索引并指定为写入索引。索引名必须匹配索引模板定义的模式并以数字结尾，滚动时该数字递增。

下例创建 `test-000001`，因为它匹配 `my_template` 的模式，Elasticsearch 会自动应用模板设置：

```http
PUT test-000001
{
  "aliases": {
    "test-alias": {
      "is_write_index": true
    }
  }
}
```

参数说明：

- `test-000001`：初始索引名，匹配 `test-*` 模式并以可供滚动递增的数字结尾。
- `aliases.test-alias`：引用滚动索引的别名。
- `aliases.test-alias.is_write_index`：把初始索引标记为别名 `test-alias` 的写入索引。

现在可以开始向生命周期策略中指定的滚动别名写入数据。使用示例策略 `my_policy` 时，初始索引超过 25GB 会触发 rollover，ILM 随后创建新索引并使其成为 `test-alias` 的写入索引。

## 手动应用生命周期策略

可以在创建索引时指定策略，也可以通过 Kibana Management 或更新设置 API 把策略应用到现有索引。应用策略后 ILM 立即开始管理该索引。

不要手动应用使用 `rollover` 动作的策略。这类策略必须通过索引模板应用，否则 rollover 创建新索引时策略不会被延续。

```http
PUT test-index
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "index.lifecycle.name": "my_policy"
  }
}
```

## 把策略应用到多个索引

可以在调用更新设置 API 时使用索引名通配符，把同一策略应用到多个索引。注意不要意外匹配到不想修改的索引：

```http
PUT mylogs-pre-ilm*/_settings
{
  "index": {
    "lifecycle": {
      "name": "mylogs_policy_existing"
    }
  }
}
```

## 切换生命周期策略

### 1. 移除现有策略

使用移除策略 API 删除现有策略。可以指定数据流或别名，以移除其所有索引的策略：

```http
POST logs-my_app-default/_ilm/remove
```

移除策略 API 会删除索引中的所有 ILM 元数据，且不考虑索引的生命周期状态，这可能让索引处于不希望的状态。例如 `forcemerge` 动作会在重新打开前临时关闭索引，此时移除策略可能让索引永久保持关闭状态。移除策略后，可用 get index API 检查索引状态，并用 open index API 重新打开关闭的索引：

```http
GET logs-my_app-default
POST logs-my_app-default/_open
```

### 2. 分配新策略

使用更新设置 API 分配新策略。不要在未移除现有策略的情况下直接分配新策略，这可能导致阶段执行静默失败。

```http
PUT logs-my_app-default/_settings
{
  "index": {
    "lifecycle": {
      "name": "new-lifecycle-policy"
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/set-up-lifecycle-policy.html)
