# 基数聚合（Cardinality aggregation）

一种单值指标聚合，用于计算不同值（distinct values）的**近似计数**。

假设正在索引商店销售数据，并希望统计匹配查询的唯一已售产品数量：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "type_count": {
      "cardinality": {
        "field": "type"
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "type_count": {
      "value": 3
    }
  }
}
```

## 精度控制（Precision control）

该聚合支持 `precision_threshold` 选项：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "type_count": {
      "cardinality": {
        "field": "type",
        "precision_threshold": 100
      }
    }
  }
}
```

`precision_threshold` 允许用内存换取准确性，并定义一个唯一计数阈值：低于该值时计数预期接近准确，高于该值后计数可能变得更加模糊。

- 最大支持值：`40000`
- 超过 `40000` 的阈值与设置为 `40000` 效果相同
- 默认值：`3000`
- 对于阈值 `c`，实现大约需要 `c * 8` 字节

## 计数是近似值

计算精确计数需要将值加载到 hash set 中并返回其大小。对于高基数的集合和 / 或较大的值，这种方式无法良好扩展，因为所需内存以及 per-shard sets 在节点间通信所需的资源会过多地消耗集群资源。

该基数聚合基于 **HyperLogLog++** 算法，该算法基于值的哈希进行计数，并具有以下特性：

- 可配置精度，用于在内存与准确性之间权衡
- 对低基数集合具有很好的准确性
- 固定内存使用：无论有数十个还是数十亿个唯一值，内存使用只取决于配置的精度

对于所有 3 个阈值，计数在配置的阈值之前都是准确的。虽然不保证一定如此，但这很可能是实际情况。实际准确性取决于具体数据集。一般来说，大多数数据集会表现出持续良好的准确性。

即使阈值低至 `100`，在计数数百万项时误差仍然很低，约为 `1-6%`。HyperLogLog++ 算法依赖哈希值中的前导零（leading zeros），因此数据集中哈希值的具体分布会影响准确性。

## 预计算哈希（Pre-computed hashes）

对于高基数的字符串字段，将字段值的哈希存储在索引中，然后对该字段运行基数聚合，可能更快。可以通过以下方式完成：

- 客户端提供 hash 值
- 使用 `mapper-murmur3` 插件让 Elasticsearch 计算 hash 值

预计算哈希通常只在非常大和 / 或高基数字段上有用，因为它能节省 CPU 和内存。

对于数值字段，hashing 非常快，且存储原始值所需内存与存储 hash 相同或更少。对于低基数字符串字段也是如此，尤其是它们具有优化机制，可确保每个 segment 中每个唯一值最多计算一次 hash。

## 脚本（Script）

如果需要计算两个字段组合的基数，可以创建一个运行时字段将二者组合，然后对该运行时字段做聚合：

```bash
POST /sales/_search?size=0
{
  "runtime_mappings": {
    "type_and_promoted": {
      "type": "keyword",
      "script": "emit(doc['type'].value + ' ' + doc['promoted'].value)"
    }
  },
  "aggs": {
    "type_promoted_count": {
      "cardinality": {
        "field": "type_and_promoted"
      }
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义缺少值的文档应如何处理。默认情况下缺少值的文档会被忽略，也可以将它们视为具有某个值。

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "tag_cardinality": {
      "cardinality": {
        "field": "tag",
        "missing": "N/A"
      }
    }
  }
}
```

缺少 `tag` 字段值的文档将与具有值 `N/A` 的文档落入同一处理逻辑中。

## 执行提示（Execution hint）

基数聚合可以通过不同机制运行：

- `direct`：直接使用字段值
- `global_ordinals`：使用字段的全局 ordinals，并在 shard 完成后解析这些值
- `segment_ordinals`：使用 segment ordinal values，并在每个 segment 后解析这些值

还有两种基于启发式的模式，会让 Elasticsearch 使用索引状态相关数据选择合适执行方法：

- `save_time_heuristic`：`save_time_heuristic` 是 Elasticsearch 8.4 及之后版本的默认模式
- `save_memory_heuristic`：Elasticsearch 8.3 及更早版本的默认模式

未指定时，Elasticsearch 会应用启发式方法来选择合适模式。对于某些数据（例如 non-ordinal fields），`direct` 是唯一选项，此时 hint 会被忽略。通常不需要设置该值。

## 参数

- `field`

  （必需，字符串）要进行 distinct 计数的字段，例如 `type`、`tag`，以及运行时字段 `type_and_promoted`。

- `precision_threshold`

  （可选，整数）控制精度与内存权衡。低于阈值的计数预计接近准确，高于阈值后可能更模糊。默认 `3000`，最大 `40000`，约需 `c * 8` 字节。

- `missing`

  （可选）定义缺少字段值的文档如何处理。默认忽略，可指定一个值（例如 `"N/A"`）让缺失值文档按该值处理。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-cardinality-aggregation.html)
