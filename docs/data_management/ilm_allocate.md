# Allocate（分配）

允许的阶段：warm、cold。

更新索引设置，改变允许承载索引分片的节点以及副本数量。hot 阶段不允许使用 allocate 动作；索引的初始分配必须手动完成或通过索引模板完成。

可以把该动作配置为同时修改分配规则和副本数、只修改分配规则，或只修改副本数。

## 选项

必须指定副本数，或至少指定一个 `include`、`exclude`、`require` 选项。空的 allocate 动作无效。

- `number_of_replicas`（可选，整数）：要给索引设置的副本数。
- `total_shards_per_node`（可选，整数）：单个 Elasticsearch 节点上该索引的最大分片数。值 `-1` 表示无限制。
- `include`（可选，对象）：把索引分配给至少具有一个指定自定义属性的节点。
- `exclude`（可选，对象）：把索引分配给没有任何指定自定义属性的节点。
- `require`（可选，对象）：把索引分配给具有所有指定自定义属性的节点。

## 示例

下例中的 allocate 动作把索引副本数改为 2，任何单个节点上该索引的分片不超过 200 个，其他分配规则不变：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "allocate": {
            "number_of_replicas": 2,
            "total_shards_per_node": 200
          }
        }
      }
    }
  }
}
```

### 使用自定义属性把索引分配到节点

下例把索引分配给 `box_type` 为 `hot` 或 `warm` 的节点。要指定节点的 `box_type`，需在节点配置中设置自定义属性，例如在 `elasticsearch.yml` 中设置 `node.attr.box_type: hot`。

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "allocate": {
            "include": {
              "box_type": "hot,warm"
            }
          }
        }
      }
    }
  }
}
```

### 根据多个属性分配索引

下例根据 `box_type` 和 `storage` 节点属性分配索引：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "cold": {
        "actions": {
          "allocate": {
            "require": {
              "box_type": "cold",
              "storage": "high"
            }
          }
        }
      }
    }
  }
}
```

### 分配到特定节点并更新副本设置

下例把索引更新为每分片一个副本，并分配到 `box_type` 为 `cold` 的节点：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "allocate": {
            "number_of_replicas": 1,
            "require": {
              "box_type": "cold"
            }
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-allocate.html)
