# 稀有词条聚合（Rare terms aggregation）

`rare_terms` 是一种基于多桶值来源（values source）的聚合，用于查找“稀有”词条，也就是位于分布长尾、出现频率不高的 term。

概念上，它类似于按 `_count` 升序排序的 `terms` 聚合。但是，如 `terms` 聚合文档所述，对 `terms` 聚合按 count 升序排序会产生无界误差。因此不应使用这种方式，而应使用 `rare_terms` 聚合。

## 语法

`rare_terms` 聚合单独使用时结构如下：

```json
{
  "rare_terms": {
    "field": "the_field",
    "max_doc_count": 1
  }
}
```

### 参数

| 参数 | 描述 | 是否必需 | 默认值 |
|:--|:--|:--|:--|
| `field` | 要查找稀有词条的字段 | 必需 | — |
| `max_doc_count` | 一个 term 最多可以出现在多少个文档中 | 可选 | `1` |
| `precision` | 内部 CuckooFilter 的精度。精度越小，近似效果越好，但内存占用越高。不能小于 `0.00001` | 可选 | `0.001` |
| `include` | 应包含在聚合中的 terms | 可选 | — |
| `exclude` | 应从聚合中排除的 terms | 可选 | — |
| `missing` | 当文档没有聚合字段时应使用的值 | 可选 | — |

示例：

```bash
GET /_search
{
  "aggs": {
    "genres": {
      "rare_terms": {
        "field": "genre"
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
    "genres": {
      "buckets": [
        {
          "key": "swing",
          "doc_count": 1
        }
      ]
    }
  }
}
```

在该示例中，只会看到 `swing` 桶，因为它是唯一一个只出现在 1 个文档中的 term。

如果将 `max_doc_count` 增大到 `2`，会看到更多桶：

```bash
GET /_search
{
  "aggs": {
    "genres": {
      "rare_terms": {
        "field": "genre",
        "max_doc_count": 2
      }
    }
  }
}
```

此时会显示 `jazz` term，它的 `doc_count` 为 `2`：

```json
{
  ...
  "aggregations": {
    "genres": {
      "buckets": [
        {
          "key": "swing",
          "doc_count": 1
        },
        {
          "key": "jazz",
          "doc_count": 2
        }
      ]
    }
  }
}
```

## 最大文档数（Maximum document count）

`max_doc_count` 参数用于控制一个 term 被认为是稀有词条时，其文档计数的上限。

与 `terms` 聚合不同，`rare_terms` 聚合没有类似 `terms` 聚合的 `size` 限制。也就是说，只要 term 满足 `max_doc_count` 条件，就会被返回。

这种设计是为了避免 `terms` 聚合中按 count 升序排序时出现的排序问题。不过，这也意味着如果 `max_doc_count` 设置不当，可能会返回大量结果。为了降低该风险，`max_doc_count` 的最大值为 `100`。

## 最大桶数限制（Max bucket limit）

由于工作机制的原因，`rare_terms` 聚合相比其他聚合更容易触发 `search.max_buckets` 软限制。

`max_buckets` 软限制是在每个分片收集结果时按分片评估的。一个 term 在某个分片上可能是“稀有”的，但在所有分片结果合并后可能就不再稀有。这意味着单个分片往往会收集比最终真正稀有词条更多的桶，因为它只有本地视图。

最终，这些桶会在协调节点上被裁剪为正确的、更小的稀有词条列表。但某个分片可能在此之前就已经触发了 `max_buckets` 软限制并导致请求中止。

当聚合字段中可能存在大量稀有词条时，可能需要：

- 提高 `max_buckets` 软限制；
- 通过过滤返回更少的稀有值，例如缩小时间范围、按 category 过滤等；
- 重新评估“稀有”的定义，例如：如果一个值出现 100000 次，它是否还算稀有？

## 文档计数是近似值

确定数据集中稀有词条的朴素方式是：将所有值放入 map，访问每个文档时递增计数，最后返回底部 `n` 行。但这种方式即使对于中等规模数据集也无法良好扩展。

类似 `terms` 聚合的分片方式（只保留每个分片的“top n”值）也不适用，因为该问题属于长尾场景：如果不从所有分片收集所有值，就不可能找到“top n bottom values”。

因此，稀有词条聚合使用了一种不同的近似算法：

1. 某个值第一次出现时，将其放入 map。
2. 该 term 每次再次出现时，递增 map 中的计数器。
3. 如果计数器大于 `max_doc_count` 阈值，则该 term 会从 map 中移除，并放入 CuckooFilter。
4. 每次遇到 term 时都会查询 CuckooFilter。如果值已在 filter 中，则说明它已经超过阈值，直接跳过。

执行结束后，map 中的值就是低于 `max_doc_count` 阈值的稀有词条。随后，该 map 和 CuckooFilter 会与所有其他分片的结果合并。如果某些 term 超过阈值，或者出现在其他分片的 CuckooFilter 中，则会从合并列表中移除。最终 map 会作为稀有词条返回给用户。

CuckooFilter 可能产生假阳性（false positive），即它们可能错误地表示某个值存在于集合中，而实际上并不存在。由于这里使用 CuckooFilter 来判断某个 term 是否已经超过阈值，假阳性会错误地认为一个 term 是 common，从而将其排除在最终桶列表之外。因此，实际上该聚合表现出假阴性（false-negative）行为，因为 filter 的使用方式与人们通常理解近似集合成员草图的方式相反。

CuckooFilter 详见论文：

> Fan, Bin, et al. "Cuckoo filter: Practically better than bloom." Proceedings of the 10th ACM International on Conference on emerging Networking Experiments and Technologies. ACM, 2014.  
> https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf

## 精度（Precision）

虽然内部 CuckooFilter 本质上是近似结构，但可以通过 `precision` 参数控制假阴性率。该参数允许用户在更多运行时内存和更高准确性之间进行权衡。

- 默认精度：`0.001`
- 最小精度（即最准确且内存开销最大）：`0.00001`

文档中的图表说明：

- X 轴表示聚合看到的不同值数量；
- Y 轴表示百分比误差；
- 每条线表示一种“稀有”条件，范围从 1 个稀有项到 100000 个稀有项；
- 例如橙色的 `"10"` 线表示 10 个值是稀有的，即 `doc_count == 1`，这些值存在于 1 到 2000 万个不同值中，其余值的 `doc_count > 1`。

图表分别展示 precision `0.01`、precision `0.001`（默认值）、precision `0.0001`。

默认精度 `0.001` 在测试条件下能保持低于 `2.5%` 的误差，并且随着不同值数量增加，准确性以可控的线性方式缓慢下降。

默认精度 `0.001` 的内存配置为：

```text
1.748⁻⁶ * n bytes
```

其中 `n` 是聚合看到的不同值数量。可以粗略估计：2000 万个唯一值大约占用 30MB 内存。

无论选择哪种精度，内存使用都与不同值数量成线性关系；精度只影响内存配置曲线的斜率。

作为对比，一个等价的 `terms` 聚合如果有 2000 万个桶，大约需要：

```text
20m * 69b == ~1.38gb
```

其中 69 字节是对空桶成本非常乐观的估计，远低于 circuit breaker 所考虑的成本。因此，虽然 `rare_terms` 聚合相对较重，但它仍然比等价的 `terms` 聚合小几个数量级。

## 过滤值（Filtering values）

可以通过 `include` 和 `exclude` 参数过滤会创建桶的值。这两个参数可以基于正则表达式字符串或精确值数组。此外，`include` 子句还可以使用 `partition` 表达式进行过滤。

### 用正则表达式过滤值

```bash
GET /_search
{
  "aggs": {
    "genres": {
      "rare_terms": {
        "field": "genre",
        "include": "swi*",
        "exclude": "electro*"
      }
    }
  }
}
```

在上述示例中，会为所有以 `swi` 开头的 tags 创建桶，但以 `electro` 开头的除外。因此，`swing` 会被聚合，但 `electro_swing` 不会被聚合。

`include` 正则表达式决定哪些值被允许参与聚合，`exclude` 决定哪些值不应被聚合。当两者同时定义时，`exclude` 具有优先级，也就是说，先评估 `include`，然后再评估 `exclude`。

正则表达式语法与 regexp 查询相同，参阅[正则表达式语法](/query_dsl/regular_expression_syntax)。

### 用精确值过滤值

如果基于精确值匹配，`include` 和 `exclude` 参数可以直接接受字符串数组，这些字符串表示它们在索引中的 term 值。

```bash
GET /_search
{
  "aggs": {
    "genres": {
      "rare_terms": {
        "field": "genre",
        "include": ["swing", "rock"],
        "exclude": ["jazz"]
      }
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义缺少值的文档应如何处理。默认情况下，这类文档会被忽略。也可以将它们视为具有某个指定值。

```bash
GET /_search
{
  "aggs": {
    "genres": {
      "rare_terms": {
        "field": "genre",
        "missing": "N/A"
      }
    }
  }
}
```

没有该字段值的文档会与值为 `N/A` 的文档落入同一个桶中。

## 嵌套、RareTerms 与评分子聚合

稀有词条聚合必须以 `breadth_first` 模式运行，因为它需要在文档计数阈值被突破时裁剪 terms。

这一要求意味着稀有词条聚合与某些需要 `depth_first` 模式的聚合组合不兼容。特别是，`nested` 聚合内部的评分子聚合会强制整个聚合树以 `depth_first` 模式运行。由于稀有词条聚合无法处理 `depth_first`，这会抛出异常。

具体示例：如果 `rare_terms` 聚合是 `nested` 聚合的子聚合，并且 `rare_terms` 的某个子聚合需要文档分数（例如 `top_hits` 聚合），则会抛出异常。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-rare-terms-aggregation.html)
