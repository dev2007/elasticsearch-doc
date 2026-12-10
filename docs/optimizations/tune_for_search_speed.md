# 搜索速度调优（Tune for search speed）

## 给文件系统缓存分配内存

Elasticsearch 高度依赖文件系统缓存来加快搜索。通常应确保至少一半可用内存分配给文件系统缓存，让 Elasticsearch 把索引的热点区域保留在物理内存中。

## 在 Linux 上使用适度的预读值避免页缓存抖动

搜索会产生大量随机读 I/O。当底层块设备的预读（readahead）值很大时，可能产生大量不必要的读 I/O，尤其当文件通过内存映射访问时（参见存储类型）。

大多数 Linux 发行版对单个普通设备使用合理的 128KiB 预读值，但使用软件 RAID、LVM 或 dm-crypt 时，承载 Elasticsearch `path.data` 的结果块设备的预读值可能非常大（几 MiB 量级）。这通常会导致严重的页（文件系统）缓存抖动，对搜索（或更新）性能产生不利影响。

可以用 `lsblk -o NAME,RA,MOUNTPOINT,TYPE,SIZE` 检查当前值（KiB）。查阅发行版文档了解如何修改该值（例如用 udev 规则跨重启持久化，或用 `blockdev --setra` 作为临时设置）。建议预读值为 128KiB。

`blockdev` 期望以 512 字节扇区为单位，而 `lsblk` 以 KiB 报告。例如把 `/dev/nvme0n1` 的预读临时设为 128KiB，执行 `blockdev --setra 256 /dev/nvme0n1`。

## 使用更快的硬件

如果搜索受 I/O 限制，考虑增大文件系统缓存（见上文）或使用更快的存储。每次搜索涉及跨多个文件的顺序与随机读混合，且每个分片上可能并发运行多个搜索，因此 SSD 往往优于机械磁盘。

如果搜索受 CPU 限制，考虑使用数量更多、速度更快的 CPU。

## 本地存储与远程存储

直连（本地）存储通常优于远程存储，因为它更易于良好配置并避免通信开销。

某些远程存储表现很差，尤其是在 Elasticsearch 施加的那种负载下。不过经过仔细调优，有时使用远程存储也能达到可接受的性能。在确定采用某种存储架构之前，用真实工作负载对系统做基准测试。如果无法达到预期性能，与存储系统供应商一起定位问题。

## 文档建模

文档建模应使搜索时操作尽可能廉价。

特别要避免 join。`nested` 会让查询慢几倍，父子关系会让查询慢数百倍。因此如果通过反规范化文档可以在不用 join 的情况下回答同样的问题，就能获得显著提速。

## 尽可能少的搜索字段

`query_string` 或 `multi_match` 查询针对的字段越多，速度越慢。提升多字段搜索速度的常见技巧是索引时把这些字段的值复制到单个字段，搜索时使用该字段。这可以通过映射的 `copy_to` 指令自动化，无需修改文档源。以下是一个电影索引示例，通过把 `name` 和 `plot` 都索引到 `name_and_plot` 字段来优化同时搜索电影名和情节的查询：

```http
PUT movies
{
  "mappings": {
    "properties": {
      "name_and_plot": {
        "type": "text"
      },
      "name": {
        "type": "text",
        "copy_to": "name_and_plot"
      },
      "plot": {
        "type": "text",
        "copy_to": "name_and_plot"
      }
    }
  }
}
```

## 预索引数据

应利用查询中的模式来优化数据索引方式。例如所有文档都有 `price` 字段且大多数查询对固定范围列表运行 range 聚合，可以在索引时把范围预索引并使用 terms 聚合来加速该聚合。

例如文档如下：

```http
PUT index/_doc/1
{
  "designation": "spoon",
  "price": 13
}
```

搜索请求如下：

```http
GET index/_search
{
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 10 },
          { "from": 10, "to": 100 },
          { "from": 100 }
        ]
      }
    }
  }
}
```

可以在索引时为文档增加 `price_range` 字段（映射为 `keyword`）来充实文档：

```http
PUT index
{
  "mappings": {
    "properties": {
      "price_range": {
        "type": "keyword"
      }
    }
  }
}

PUT index/_doc/1
{
  "designation": "spoon",
  "price": 13,
  "price_range": "10-100"
}
```

然后搜索请求聚合这个新字段，而不是对 price 字段运行 range 聚合：

```http
GET index/_search
{
  "aggs": {
    "price_ranges": {
      "terms": {
        "field": "price_range"
      }
    }
  }
}
```

## 考虑把标识符映射为 keyword

并非所有数值数据都应映射为数值字段类型。Elasticsearch 对 `integer`、`long` 等数值字段针对 range 查询做了优化，而 `keyword` 字段更适合 `term` 和其他词条级查询。

ISBN 或产品 ID 等标识符很少用于 range 查询，但经常通过词条级查询检索。

在以下情况考虑把数值标识符映射为 `keyword`：

- 不打算用 range 查询搜索标识符数据。
- 快速检索很重要。对 `keyword` 字段的 `term` 查询通常比数值字段的 `term` 查询更快。

如果不确定用哪种，可以使用 multi-field 同时映射为 `keyword` 和数值类型。

## 避免脚本

尽量避免基于脚本的排序、聚合中的脚本以及 `script_score` 查询。参见「脚本、缓存与搜索速度」。

## 搜索取整后的日期

对日期字段使用 `now` 的查询通常不可缓存，因为匹配的范围一直在变。但改用取整后的日期在用户体验上通常可以接受，并能更好地利用查询缓存。

例如以下查询：

```http
PUT index/_doc/1
{
  "my_date": "2016-05-11T16:30:55.328Z"
}

GET index/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "range": {
          "my_date": {
            "gte": "now-1h",
            "lte": "now"
          }
        }
      }
    }
  }
}
```

可以替换为：

```http
GET index/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "range": {
          "my_date": {
            "gte": "now-1h/m",
            "lte": "now/m"
          }
        }
      }
    }
  }
}
```

这里按分钟取整：如果当前时间是 16:31:29，range 查询会匹配 `my_date` 字段值在 15:31:00 到 16:31:59 之间的所有文档。如果多个用户在同一分钟运行包含该范围的查询，查询缓存可以帮上忙。取整间隔越长，查询缓存能帮的越多，但注意过于激进的取整也可能损害用户体验。

把范围拆成大的可缓存部分和小的不可缓存部分以利用查询缓存的做法看似诱人，如下所示：

```http
GET index/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "bool": {
          "should": [
            {
              "range": {
                "my_date": {
                  "gte": "now-1h",
                  "lte": "now-1h/m"
                }
              }
            },
            {
              "range": {
                "my_date": {
                  "gt": "now-1h/m",
                  "lt": "now/m"
                }
              }
            },
            {
              "range": {
                "my_date": {
                  "gte": "now/m",
                  "lte": "now"
                }
              }
            }
          ]
        }
      }
    }
  }
}
```

但这种做法在某些情况下可能让查询更慢，因为 `bool` 查询引入的开销可能抵消更好利用查询缓存带来的收益。

## 强制合并只读索引

只读索引可以从合并到单个段中受益。基于时间的索引通常如此：只有当前时间段的索引接收新文档，较旧的索引是只读的。强制合并到单段的分片可以使用更简单、更高效的数据结构执行搜索。

不要对仍在写入或将来会写入的索引执行强制合并。应依赖自动后台合并进程按需执行合并，保持索引平稳运行。如果继续向强制合并过的索引写入，其性能可能大幅恶化。

## 预热全局序数

全局序数（global ordinals）是用于优化聚合性能的数据结构。它们被惰性计算并作为 field data 缓存的一部分存储在 JVM 堆中。对大量用于桶聚合的字段，可以告诉 Elasticsearch 在收到请求之前构建并缓存全局序数。要谨慎操作，因为这会增加堆使用并可能使刷新耗时更长。可通过设置 `eager_global_ordinals` 映射参数在现有映射上动态更新该选项：

```http
PUT index
{
  "mappings": {
    "properties": {
      "foo": {
        "type": "keyword",
        "eager_global_ordinals": true
      }
    }
  }
}
```

## 预热文件系统缓存

运行 Elasticsearch 的机器重启后，文件系统缓存为空，操作系统把索引热点区域加载到内存需要一些时间，之后搜索操作才变快。可以使用 `index.store.preload` 设置显式告诉操作系统按文件扩展名优先加载哪些文件到内存。

在太多索引或太多文件上急切地把数据加载到文件系统缓存，如果缓存不足以容纳所有数据，反而会让搜索变慢。请谨慎使用。

## 使用索引排序加速合取

索引排序可用于加速合取（conjunction），代价是索引稍慢。更多信息参见索引排序文档。

## 使用 preference 优化缓存利用

有多种缓存可以提升搜索性能，例如文件系统缓存、请求缓存和查询缓存。但所有这些缓存都在节点级维护，意味着如果连续运行相同请求、有 1 个或更多副本并使用默认轮询路由算法，两个请求会到达不同的分片副本，节点级缓存无法发挥作用。

搜索应用的用户常常接连运行相似请求（例如分析索引的更小子集），使用标识当前用户或会话的 preference 值有助于优化缓存利用。

## 副本有助于吞吐，但不总是

除提升韧性外，副本还有助于吞吐。例如单分片索引和三个节点时，需要把副本数设为 2，总共 3 份分片副本以利用所有节点。

假设有 2 分片索引和两个节点。一种情况副本数为 0，每个节点持有一个分片；另一种情况副本数为 1，每个节点有两个分片。哪种设置的搜索性能更好？通常每个节点分片总数较少的设置表现更好，原因是它给每个分片更大的可用文件系统缓存份额，而文件系统缓存可能是 Elasticsearch 的第一性能要素。同时注意没有副本的设置在单节点故障时会受影响，因此吞吐与可用性之间存在权衡。

那么正确的副本数是多少？如果集群有 `num_nodes` 个节点、总共 `num_primaries` 个主分片，且希望最多能应对 `max_failures` 个节点同时故障，则正确的副本数为 `max(max_failures, ceil(num_nodes / num_primaries) - 1)`。

## 用搜索性能分析器调优查询

Profile API 提供查询和聚合的每个组件如何影响请求处理时间的详细信息。

Kibana 的 Search Profiler 让浏览和分析性能分析结果变得容易，帮助你洞察如何调优查询以提升性能并降低负载。

由于 Profile API 本身给查询带来显著开销，这些信息最适合用于理解各查询组件的相对成本，而非实际处理时间的可靠度量。

## 用 index_phrases 加快短语查询

`text` 字段有 `index_phrases` 选项，索引 2-shingle，并被查询解析器自动用于执行不带 slop 的短语查询。如果用例涉及大量短语查询，这可以显著加快查询。

## 用 index_prefixes 加快前缀查询

`text` 字段有 `index_prefixes` 选项，索引所有词条的前缀，并被查询解析器自动用于执行前缀查询。如果用例涉及大量前缀查询，这可以显著加快查询。

## 使用 constant_keyword 加速过滤

一般规则是过滤器的成本主要是匹配文档数的函数。假设有一个包含自行车的索引，其中自行车数量庞大，很多搜索执行 `cycle_type: bicycle` 过滤。这个非常常见的过滤器也很昂贵，因为它匹配大多数文档。有一个简单的避免方法：把自行车移到单独的索引，通过搜索该索引来过滤自行车，而不是在查询中添加过滤器。

遗憾的是这会让客户端逻辑变复杂，这正是 `constant_keyword` 的用武之地。在包含自行车的索引上把 `cycle_type` 映射为值为 `bicycle` 的 `constant_keyword`，客户端可以继续运行与在单体索引上完全相同的查询，Elasticsearch 会在自行车索引上正确处理：如果值为 `bicycle` 则忽略 `cycle_type` 过滤器，否则不返回任何命中。

映射如下：

```http
PUT bicycles
{
  "mappings": {
    "properties": {
      "cycle_type": {
        "type": "constant_keyword",
        "value": "bicycle"
      },
      "name": {
        "type": "text"
      }
    }
  }
}

PUT other_cycles
{
  "mappings": {
    "properties": {
      "cycle_type": {
        "type": "keyword"
      },
      "name": {
        "type": "text"
      }
    }
  }
}
```

索引被拆成两个：一个只含自行车，另一个含其他两轮/三轮车等。搜索时需要同时搜索两个索引，但无需修改查询：

```http
GET bicycles,other_cycles/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "description": "dutch"
        }
      },
      "filter": {
        "term": {
          "cycle_type": "bicycle"
        }
      }
    }
  }
}
```

在 `bicycles` 索引上，Elasticsearch 会直接忽略 `cycle_type` 过滤器，把搜索请求改写为：

```http
GET bicycles,other_cycles/_search
{
  "query": {
    "match": {
      "description": "dutch"
    }
  }
}
```

在 `other_cycles` 索引上，Elasticsearch 会很快发现词条字典中不存在 `bicycle`，返回无命中的响应。

通过把常见值放入专用索引使查询更廉价，这是强大的方法。这个思路还可以跨多个字段组合：例如如果跟踪每辆车的颜色，且自行车索引中黑色自行车占多数，可以再拆分为 `bicycles-black` 和 `bicycles-other-colors` 索引。

`constant_keyword` 并非此优化的硬性要求：也可以更新客户端逻辑根据过滤器把查询路由到相关索引。但 `constant_keyword` 以极小开销让这一切透明化，并把搜索请求与索引拓扑解耦。

## 默认搜索超时

默认情况下搜索请求不会超时。可以使用 `search.default_search_timeout` 设置超时。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/tune-for-search-speed.html)
