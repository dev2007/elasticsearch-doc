# Rollover（滚动动作）

允许的阶段：hot。

当现有索引满足指定滚动条件时，把目标滚动到新索引。

索引滚动时，前一个索引的存在时间会更新为滚动时间。索引生命周期管理的 `min_age` 阶段计算使用这个日期，而不是索引的 `creation_date`。

如果在跟随索引上使用 rollover 动作，策略执行会等待主索引滚动（或以其他方式标记为完成），然后用 unfollow 动作把跟随索引转换为普通索引。

滚动目标可以是数据流或索引别名。目标是数据流时，新索引成为数据流的写入索引，代数递增。

要用索引别名滚动，别名及其写入索引必须满足：

- 索引名匹配模式 `^.*-\d+$`，例如 `my-index-000001`；
- `index.lifecycle.rollover_alias` 配置为要滚动的别名；
- 索引是该别名的写入索引。

例如 `my-index-000001` 有别名 `my_data`，需要如下配置：

```http
PUT my-index-000001
{
  "settings": {
    "index.lifecycle.name": "my_policy",
    "index.lifecycle.rollover_alias": "my_data"
  },
  "aliases": {
    "my_data": {
      "is_write_index": true
    }
  }
}
```

## 选项

rollover 动作必须至少指定一个 `max_*` 条件，可以包含零个或多个 `min_*` 条件。空的 rollover 动作无效。当任一 `max_*` 条件满足且所有 `min_*` 条件都满足时，索引会滚动；但默认情况下空索引不会滚动。

- `max_age`（可选，时间单位）：自索引创建起达到最大经过时间后触发滚动。经过时间始终从索引创建时间算起，即使配置了自定义起始日期。
- `max_docs`（可选，整数）：达到指定最大文档数后触发滚动。自上次 refresh 以来添加的文档不计入文档数，副本分片中的文档不计入。
- `max_size`（可选，字节单位）：索引达到指定大小时触发滚动，这是索引中所有主分片的总大小，副本不计入。可用 `_cat indices` 查看当前索引大小，`pri.store.size` 显示所有主分片的合计大小。
- `max_primary_shard_size`（可选，字节单位）：索引中最大主分片达到指定大小时触发滚动。可用 `_cat shards` 查看，`store` 显示分片大小，`prirep` 指示主分片（`p`）还是副本（`r`）。
- `max_primary_shard_docs`（可选，整数）：索引中最大主分片达到指定文档数时触发滚动，副本不计入。可用 `_cat shards` 的 `docs` 查看每个分片的文档数。
- `min_age`（可选，时间单位）：在达到自索引创建起的最小经过时间前阻止滚动。
- `min_docs`（可选，整数）：在达到指定最小文档数前阻止滚动。
- `min_size`（可选，字节单位）：在索引达到指定大小前阻止滚动。
- `min_primary_shard_size`（可选，字节单位）：在最大主分片达到指定大小前阻止滚动。
- `min_primary_shard_docs`（可选，整数）：在最大主分片达到指定文档数前阻止滚动。

空索引不会被滚动，即使它设置了会触发滚动的 `max_age`。策略可以通过添加 `"min_docs": 0` 条件显式选择滚动空索引，也可以在集群范围内把 `indices.lifecycle.rollover.only_if_has_documents` 设为 `false`。

如果一个或多个分片包含 200000000 个或更多文档，滚动动作会隐式强制滚动数据流或别名。通常分片在达到 50GB 之前很久就会达到 2 亿文档，但对于节省空间的数据集并非如此；超过 2 亿文档时搜索性能很可能会显著下降，这就是内置限制的原因。

## 示例

### 按最大主分片大小滚动

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb"
          }
        }
      }
    }
  }
}
```

### 按索引大小滚动

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "100gb"
          }
        }
      }
    }
  }
}
```

### 按文档数滚动

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_docs": 100000000
          }
        }
      }
    }
  }
}
```

### 按最大主分片的文档数滚动

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_docs": 10000000
          }
        }
      }
    }
  }
}
```

### 按索引存在时间滚动

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d"
          }
        }
      }
    }
  }
}
```

### 使用多个条件滚动

指定多个条件时，任一 `max_*` 条件且所有 `min_*` 条件满足时索引滚动。下例在索引至少 7 天或至少 100GB 时滚动，但要求索引至少有 1000 个文档：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d",
            "max_size": "100gb",
            "min_docs": 1000
          }
        }
      }
    }
  }
}
```

### 保持分片大小的同时滚动

下例在主分片至少 50GB 或索引至少 30 天时滚动，但要求主分片至少 1GB，以避免为低容量索引创建许多小分片：

```http
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "30d",
            "min_primary_shard_size": "1gb"
          }
        }
      }
    }
  }
}
```

## 滚动条件会阻塞阶段转换

rollover 动作只有在某个条件满足时才会完成，这意味着滚动成功前任何后续阶段都会被阻塞。例如，下例的策略在索引滚动一天后删除它，而不是在索引创建一天后删除：

```http
PUT /_ilm/policy/rollover_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "50gb"
          }
        }
      },
      "delete": {
        "min_age": "1d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-rollover.html)
