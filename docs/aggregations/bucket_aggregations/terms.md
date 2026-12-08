# 词条聚合（Terms aggregation）

一种基于多桶值来源（values source）的聚合，桶会动态构建，每个唯一值一个桶。

## 示例

```bash
GET /_search
{"aggs":{"genres":{"terms":{"field":"genre"}}}}
```

响应：

```json
{
  ...
  "aggregations": {
    "genres": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "electronic",
          "doc_count": 6
        },
        {
          "key": "rock",
          "doc_count": 3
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

- `doc_count_error_upper_bound`：每个 term 的文档计数误差的上界，见[文档计数误差](#文档计数误差)。
- `sum_other_doc_count`：当唯一 term 很多时，Elasticsearch 只返回 top terms，此值是所有未进入响应的桶的文档计数之和。
- top 桶列表，其中“top”的含义由[排序](#排序-order)定义。

`field` 可以是 Keyword、Numeric、`ip`、`boolean` 或 `binary` 类型。

默认情况下，不能在 `text` 字段上运行 `terms` 聚合，应改用 `keyword` 子字段。也可以在 `text` 字段上启用 `fielddata` 来为其分析后的 term 创建桶，但启用 `fielddata` 会显著增加内存使用。

## Size

默认情况下，`terms` 聚合返回文档数最多的十个 term。可使用 `size` 参数返回更多 term，上限为 `search.max_buckets` 限制。

如果数据包含 100 或 1000 个唯一 term，可以增大 `terms` 聚合的 `size` 将它们全部返回。如果有更多唯一 term 且需要全部返回，应改用[复合聚合](/aggregations/bucket_aggregations/composite)。

较大的 `size` 值会占用更多内存来计算，并使整个聚合更接近 `max_buckets` 限制。如果请求因 `max_buckets` 相关消息而失败，就说明设置过大了。

## 分片大小（Shard size）

为获得更准确的结果，`terms` 聚合会从每个分片获取多于 top `size` 的 term，即获取 top `shard_size` 个 term，默认值为 `size * 1.5 + 10`。

这是为了处理这样一种情况：某个 term 在一个分片上有很多文档，但在其他所有分片上都刚好低于 `size` 阈值。如果每个分片只返回 `size` 个 term，聚合对该 term 的文档计数就会不完整。因此 `terms` 返回更多 term，试图捕获缺失的 term。这有帮助，但仍有可能返回不完整的文档计数，只是需要一个各分片文档计数差异更大的 term 才会发生。

可以增大 `shard_size` 以更好地考虑这些差异，提升 top term 选择的准确性。增大 `shard_size` 比增大 `size` 成本低得多，但仍会在网络传输中占用更多字节，并在协调节点内存中驻留更久。

此指导仅适用于使用 `terms` 聚合默认排序 `order` 的情况。如果按文档数降序以外的任何方式排序，请参阅[排序](#排序-order)。

`shard_size` 不能小于 `size`，此时 Elasticsearch 会覆盖它并重置为等于 `size`。

## 文档计数误差（Document count error）

即使使用更大的 `shard_size`，`terms` 聚合的 `doc_count` 值也可能是近似的。因此，该聚合上的任何子聚合也可能是近似的。

`sum_other_doc_count` 是未进入 top `size` term 的文档数量。如果该值大于 `0`，可以确定 `terms` 聚合不得不丢弃一些桶，要么是因为它们在协调节点上放不进 `size`，要么是因为在数据节点上放不进 `shard_size`。

### 每个桶的文档计数误差

如果将 `show_term_doc_count_error` 参数设为 `true`，`terms` 聚合会包含 `doc_count_error_upper_bound`，它是每个分片返回的 `doc_count` 误差的上界，即每个分片上未能进入 `shard_size` 的最大桶的大小之和。

更具体地说，假设某个桶在一个分片上非常大，而在其他所有分片上刚好在 `shard_size` 之外。此时 `terms` 聚合会因为该桶很大而返回它，但会缺失那些该 term 低于 `shard_size` 阈值分片上许多文档的数据。`doc_count_error_upper_bound` 就是这些缺失文档的最大数量。

```bash
GET /_search
{"aggs":{"products":{"terms":{"field":"product","size":5,"show_term_doc_count_error":true}}}}
```

这些误差只有在 term 按文档数降序排序时才能以此方式计算。当聚合按 term 值本身（升序或降序）排序时，文档计数没有误差，因为如果某个分片没有返回出现在其他分片结果中的某个 term，那它索引中一定没有该 term。当聚合按子聚合排序或按文档数升序排序时，文档计数的误差无法确定，会给出 `-1` 表示这种情况。

## 排序（Order）

默认情况下，`terms` 聚合按文档数 `_count` 降序排序 term，这会产生 Elasticsearch 可以报告的[文档计数误差](#文档计数误差)上界。

可以使用 `order` 参数指定不同的排序顺序，但不建议这样做。很容易创建出只会返回错误结果的 term 排序，而且出错时并不明显。请仅在谨慎考虑后更改。

尤其要避免使用 `"order": { "_count": "asc" }`。如果需要查找稀有 term，应使用[稀有词条聚合](/aggregations/bucket_aggregations/rare_terms)。由于 `terms` 聚合[从分片获取 term](#分片大小-shard-size)的方式，按文档数升序排序常常产生不准确结果。

### 按 term 值排序

此时桶按实际 term 值排序，例如 keyword 按字典序、数字按数值大小。这种排序在升序和降序两个方向上都是安全的，会产生准确结果。

按 term 值字母升序排序的示例：

```bash
GET /_search
{"aggs":{"genres":{"terms":{"field":"genre","order":{"_key":"asc"}}}}}
```

### 按子聚合排序

由于 `terms` 聚合[从分片获取结果](#分片大小-shard-size)的方式，按子聚合排序通常会产生不正确的排序。

有两种情况下子聚合排序是安全且返回正确结果的：按最大值降序排序，或按最小值升序排序。这些方法有效是因为它们与子聚合的行为一致：如果要查找最大的最大值或最小的最小值，全局答案（来自合并的分片）必定包含在某个本地分片答案中。反之，最小的最大值和最大的最小值无法准确计算。

还要注意，在这些情况下排序是正确的，但文档计数和非排序用的子聚合仍可能有误差（且 Elasticsearch 不计算这些误差的边界）。

按单值指标子聚合（以聚合名称标识）排序：

```bash
GET /_search
{"aggs":{"genres":{"terms":{"field":"genre","order":{"max_play_count":"desc"}},"aggs":{"max_play_count":{"max":{"field":"play_count"}}}}}}
```

按多值指标子聚合（以聚合名称标识）排序：

```bash
GET /_search
{"aggs":{"genres":{"terms":{"field":"genre","order":{"playback_stats.max":"desc"}},"aggs":{"playback_stats":{"stats":{"field":"play_count"}}}}}}
```

管道聚合不能用于排序，因为管道聚合在所有其他聚合完成后的归约阶段运行。

也可以基于层次结构中“更深”的聚合排序桶。只要聚合路径是单桶类型就支持，路径中最后一个聚合可以是单桶聚合或指标聚合。如果是单桶类型，排序由桶中的文档数（即 `doc_count`）定义；如果是指标聚合，则适用上述相同规则（多值指标聚合时路径须指明要排序的指标名，单值指标聚合则按该值排序）。

路径必须按以下形式定义：

```text
AGG_SEPARATOR       = '>';
METRIC_SEPARATOR    = '.';
AGG_NAME            = <the name of the aggregation>;
METRIC              = <the name of the metric (in case of multi-value metrics aggregation)>;
PATH                = <AGG_NAME>[<AGG_SEPARATOR>,<AGG_NAME>]*[<METRIC_SEPARATOR>,<METRIC>];
```

```bash
GET /_search
{"aggs":{"countries":{"terms":{"field":"artist.country","order":{"rock>playback_stats.avg":"desc"}},"aggs":{"rock":{"filter":{"term":{"genre":"rock"}},"aggs":{"playback_stats":{"stats":{"field":"play_count"}}}}}}}}
```

上述请求会按摇滚歌曲的平均播放次数对艺术家的国家桶排序。

可以提供排序条件数组，使用多个条件排序桶：

```bash
GET /_search
{"aggs":{"countries":{"terms":{"field":"artist.country","order":[{"rock>playback_stats.avg":"desc"},{"_count":"desc"}]},"aggs":{"rock":{"filter":{"term":{"genre":"rock"}},"aggs":{"playback_stats":{"stats":{"field":"play_count"}}}}}}}}
```

上述请求先按摇滚歌曲平均播放次数、再按 `doc_count` 降序对艺术家的国家桶排序。如果两个桶在所有排序条件上取值相同，则使用桶的 term 值作为打破平局的依据，按字母升序排列，以避免桶排序的不确定性。

### 按计数升序排序

按文档数 `_count` 升序排序 term 会产生 Elasticsearch 无法准确报告的无界误差，因此强烈建议不要使用 `"order": { "_count": "asc" }`：

```bash
GET /_search
{"aggs":{"genres":{"terms":{"field":"genre","order":{"_count":"asc"}}}}}
```

## 最小文档数（Minimum document count）

可以使用 `min_doc_count` 选项只返回匹配超过配置命中数的 term：

```bash
GET /_search
{"aggs":{"tags":{"terms":{"field":"tags","min_doc_count":10}}}}
```

上述聚合只返回在 10 个 hit 或更多中发现的 tags，默认值为 `1`。

term 在分片级别收集和排序，然后在第二步与从其他分片收集的 term 合并。但分片没有全局文档计数信息。某个 term 是否加入候选列表仅取决于使用本地分片频率计算出的顺序。`min_doc_count` 条件只在合并所有分片的本地 term 统计之后应用。从某种意义上说，把 term 加入候选列表的决定是在并不十分确定它是否真能达到 `min_doc_count` 的情况下做出的。如果低频 term 占满了候选列表，可能导致许多（全局）高频 term 在最终结果中缺失。为避免这种情况，可以增大 `shard_size` 以允许分片上有更多候选 term，但这会增加内存消耗和网络流量。

### shard_min_doc_count

`shard_min_doc_count` 参数调节分片对某个 term 是否应加入候选列表的“确定性”，针对 `min_doc_count` 判断。只有当 term 在集合中的本地分片频率高于 `shard_min_doc_count` 时才会被考虑。

如果字典里有很多低频 term 且不关心它们（例如拼写错误），可以设置 `shard_min_doc_count` 在分片级别过滤那些即使合并本地计数后也大概率无法达到 `min_doc_count` 的候选 term。`shard_min_doc_count` 默认为 `0`，除非显式设置，否则没有效果。

将 `min_doc_count` 设为 `0` 也会返回未匹配任何 hit 的 term 的桶。但其中一些文档计数为零的 term 可能只属于已删除文档或其他类型的文档，因此不能保证 `match_all` 查询会为这些 term 找到正的文档计数。

当不按 `doc_count` 降序排序时，较高的 `min_doc_count` 可能返回少于 `size` 的桶数，因为从分片收集的数据不足。可通过增大 `shard_size` 找回缺失的桶。`shard_min_doc_count` 设置过高会导致 term 在分片级别被过滤掉，该值应远低于 `min_doc_count/#shards`。

## 脚本（Script）

如果文档中的数据与想要聚合的内容不完全匹配，可使用[运行时字段](/mapping/runtime)。例如，如果 "anthologies" 需要归入特殊类别，可运行：

```bash
GET /_search
{"size":0,"runtime_mappings":{"normalized_genre":{"type":"keyword","script":"""
        String genre = doc['genre'].value;
        if (doc['product'].value.startsWith('Anthology')) {
          emit(genre + ' anthology');
        } else {
          emit(genre);
        }
      """}},"aggs":{"genres":{"terms":{"field":"normalized_genre"}}}}
```

结果类似：

```json
{"aggregations":{"genres":{"doc_count_error_upper_bound":0,"sum_other_doc_count":0,"buckets":[{"key":"electronic","doc_count":4},{"key":"rock","doc_count":3},{"key":"electronic anthology","doc_count":2},{"key":"jazz","doc_count":2}]}},...}
```

这稍慢一些，因为运行时字段必须访问两个字段而非一个，并且不得不放弃一些只对非运行时 `keyword` 字段有效的优化。如果需要速度，可以索引 `normalized_genre` 字段。

## 过滤值（Filtering values）

可以过滤会创建桶的值，通过 `include` 和 `exclude` 参数实现，它们基于正则表达式字符串或精确值数组。此外，`include` 子句还可以使用 `partition` 表达式过滤。

### 用正则表达式过滤值

```bash
GET /_search
{"aggs":{"tags":{"terms":{"field":"tags","include":".*sport.*","exclude":"water_.*"}}}}
```

上例中，会为所有包含 `sport` 的 tags 创建桶，但以 `water_` 开头的除外（因此 `water_sports` 不会被聚合）。`include` 正则表达式决定哪些值“允许”被聚合，`exclude` 决定哪些值不应被聚合。两者同时定义时，`exclude` 具有优先级，即先评估 `include`，再评估 `exclude`。

语法与 regexp 查询相同，参阅[正则表达式语法](/query_dsl/regular_expression_syntax)。

### 用精确值过滤值

对于基于精确值的匹配，`include` 和 `exclude` 参数可以直接接受字符串数组，表示它们在索引中的 term 值。

```bash
GET /_search
{"aggs":{"JapaneseCars":{"terms":{"field":"make","include":["mazda","honda"]}},"ActiveCarManufacturers":{"terms":{"field":"make","exclude":["rover","jensen"]}}}}
```

### 用分区过滤值

有时唯一 term 太多，无法在单个请求 / 响应对中处理，这时将分析拆分为多个请求很有用。可以通过在查询时将字段值分组为若干分区，并在每个请求中只处理一个分区来实现。请看以下查找最近未登录账户的请求：

```bash
GET /_search
{"size":0,"aggs":{"expired_sessions":{"terms":{"field":"account_id","include":{"partition":0,"num_partitions":20},"size":10000,"order":{"last_access":"asc"}},"aggs":{"last_access":{"max":{"field":"access_date"}}}}}}
```

该请求为一部分客户账户查找最后一次登录日期，因为我们可能想让一些很久未出现的客户账户过期。`num_partitions` 设置请求将唯一的 `account_id` 均匀组织为 20 个分区（0 到 19），`partition` 设置过滤为只考虑落在分区 0 的 `account_id`。后续请求应依次请求分区 1、2 等，以完成过期账户分析。

注意，返回结果数量的 `size` 设置需要与 `num_partitions` 一起调整。对于这个账户过期示例，平衡 `size` 和 `num_partitions` 的过程如下：

1. 使用基数聚合估算唯一的 `account_id` 值总数
2. 为 `num_partitions` 选一个值，把第 1 步的数量拆成更易于管理的块
3. 为每个分区想要的响应数量选一个 `size` 值
4. 运行一次测试请求

如果出现 circuit breaker 错误，说明单个请求做得太多，必须增大 `num_partitions`。如果请求成功但日期排序测试响应中最后一个账户 ID 仍是我们可能想要过期的账户，说明可能遗漏了感兴趣的账户，设置得过低。此时必须增大 `size` 参数以返回每个分区更多结果（可能占用较多内存），或者增大 `num_partitions` 以减少每个请求考虑的账户数（可能因需要更多请求而增加整体处理时间）。

最终，这是在处理单个请求所需的 Elasticsearch 资源与客户端应用完成任务必须发出的请求量之间的平衡。

分区不能与 `exclude` 参数一起使用。

## 多字段词条聚合（Multi-field terms aggregation）

`terms` 聚合不支持从同一文档中的多个字段收集 term。原因是 `terms` 聚合不收集字符串 term 值本身，而是使用[全局 ordinals](#执行提示-execution-hint)生成字段中所有唯一值的列表。全局 ordinerals 带来重要的性能提升，而这在多个字段上无法实现。

有三种方法可对多个字段执行 `terms` 聚合：

- **脚本（Script）**：使用脚本从多个字段检索 term。这会禁用全局 ordinals 优化，比从单字段收集 term 慢，但让你能在查询时灵活实现。
- **`copy_to` 字段**：如果提前知道要从两个或更多字段收集 term，可在映射中使用 `copy_to` 在索引时创建一个包含两个字段值的新专用字段。可以对此单字段聚合，受益于全局 ordinals 优化。
- **`multi_terms` 聚合**：使用 multi_terms 聚合将多个字段的 term 组合成复合 key。这也会禁用全局 ordinals，比从单字段收集 term 慢，但比使用脚本更快、灵活性稍差。

## 收集模式（Collect mode）

对于唯一 term 很多而所需结果很少的字段，将子聚合的计算延迟到顶层父聚合被裁剪之后会更高效。通常，聚合树的所有分支在一次深度优先遍历中展开，之后才进行任何裁剪。某些场景下这非常浪费，并可能触及内存限制。

一个典型问题场景是：在电影数据库中查询 10 位最受欢迎的演员及其各自的 5 位最常合作的演员：

```bash
GET /_search
{"aggs":{"actors":{"terms":{"field":"actors","size":10},"aggs":{"costars":{"terms":{"field":"actors","size":5}}}}}}
```

即使演员数量相对较少且我们只要 50 个结果桶，计算过程中也会出现桶的组合爆炸：单个演员可产生 n² 个桶，其中 n 是演员数量。合理的做法是先确定 10 位最受欢迎的演员，然后只检查这 10 位演员的 top 合作演员。这种替代策略称为 `breadth_first` 收集模式，相对于 `depth_first` 模式。

`breadth_first` 是字段基数大于请求 size 或基数未知（例如数值字段或脚本）时的默认模式。可以覆盖默认启发式，直接在请求中提供收集模式：

```bash
GET /_search
{"aggs":{"actors":{"terms":{"field":"actors","size":10,"collect_mode":"breadth_first"},"aggs":{"costars":{"terms":{"field":"actors","size":5}}}}}}
```

可能的值为 `breadth_first` 和 `depth_first`。

使用 `breadth_first` 模式时，落入最上层桶的文档集会被缓存以供后续重放，因此存在内存开销，其大小与匹配文档数线性相关。注意，使用 `breadth_first` 设置时 `order` 参数仍可用于引用子聚合的数据，父聚合会理解该子聚合需要在其他子聚合之前先被调用。

需要访问使用 `breadth_first` 收集模式的聚合下评分信息的嵌套聚合（如 `top_hits`），需要在第二遍重放查询，但只针对属于 top 桶的文档。

## 执行提示（Execution hint）

词条聚合有不同的执行机制：

- 直接使用字段值按桶聚合数据（`map`）
- 使用字段的全局 ordinals 并为每个全局 ordinal 分配一个桶（`global_ordinals`）

Elasticsearch 会尝试设置合理的默认值，因此通常不需要配置。

`global_ordinals` 是 `keyword` 字段的默认选项，它使用全局 ordinals 动态分配桶，内存使用与聚合范围内文档的值数量线性相关。`map` 只应在很少文档匹配查询时考虑，否则基于 ordinals 的执行模式明显更快。默认情况下，`map` 只在脚本上做聚合时使用，因为脚本没有 ordinals。

```bash
GET /_search
{"aggs":{"tags":{"terms":{"field":"tags","execution_hint":"map"}}}}
```

可能的值为 `map`、`global_ordinals`。如果执行提示不适用，Elasticsearch 会忽略它，且这些提示不保证向后兼容。

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下会忽略它们，但也可以将它们视为具有某个值。

```bash
GET /_search
{"aggs":{"tags":{"terms":{"field":"tags","missing":"N/A"}}}}
```

`tags` 字段中没有值的文档会与值为 `N/A` 的文档落入同一个桶。

## 混合字段类型（Mixing field types）

跨多个索引聚合时，被聚合字段的类型在各索引中可能不同。有些类型彼此兼容（`integer` 与 `long`，或 `float` 与 `double`），但当类型是小数与非小数的混合时，词条聚合会将非小数提升为小数，这可能导致桶值精度损失。

### 故障排查：Failed trying to format bytes

跨多个索引运行词条聚合（或其他聚合，但实践中通常是词条）时，可能遇到以 "Failed trying to format bytes…" 开头的错误。这通常由两个索引对被聚合字段的映射类型不同引起。

**使用显式 `value_type`**：虽然最好修正映射，但如果某个索引中该字段未映射，可通过设置 `value_type` 参数将未映射字段强制转换为正确类型来规避此问题。

```bash
GET /_search
{"aggs":{"ip_addresses":{"terms":{"field":"destination_ip","missing":"0.0.0.0","value_type":"ip"}}}}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-terms-aggregation.html)
