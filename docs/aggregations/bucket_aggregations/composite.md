# 复合聚合（Composite aggregation）

:::warning 警告
`composite` 聚合开销较高。在生产环境部署 composite 聚合前，应先进行负载测试。
:::

`composite` 是一种多桶聚合，可从不同来源创建复合桶。

与其他多桶聚合不同，可使用 `composite` 聚合高效地分页遍历多层聚合中的**所有**桶。该聚合提供了一种流式获取某个聚合所有桶的方法，类似于 `scroll` 对文档的流式遍历。

复合桶由每个文档提取或创建的值组合构建，每个组合都被视为一个 composite 桶。

例如，给定文档：

```json
{"keyword":["foo","bar"],"number":[23,65,76]}
```

使用 `keyword` 和 `number` 作为聚合的 source 字段，会得到以下复合桶：

```json
{"keyword":"foo","number":23}
{"keyword":"foo","number":65}
{"keyword":"foo","number":76}
{"keyword":"bar","number":23}
{"keyword":"bar","number":65}
{"keyword":"bar","number":76}
```

## 值来源（Value sources）

`sources` 参数定义构建复合桶时使用的 source 字段。定义 `sources` 的顺序控制返回 key 的顺序。定义 `sources` 时必须使用唯一名称。

`sources` 参数可以是以下类型之一：

- `terms`
- `histogram`
- `date_histogram`
- `geotile_grid`

### Terms

`terms` value source 类似简单的 `terms` 聚合，其值提取方式与 `terms` 聚合相同。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"product":{"terms":{"field":"product"}}}]}}}}
```

与 `terms` 聚合一样，可以使用运行时字段（runtime field）为 composite 桶创建值。

```bash
GET /_search
{"runtime_mappings":{"day_of_week":{"type":"keyword","script":"""
        emit(doc['timestamp'].value.dayOfWeekEnum
          .getDisplayName(TextStyle.FULL,Locale.ENGLISH))"""}},"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"dow":{"terms":{"field":"day_of_week"}}}]}}}}
```

虽然类似，`terms` value source 不支持普通 `terms` 聚合的全部参数。其他受支持的 value source 参数请参阅[排序](#排序-order)与[缺失桶](#缺失桶-missing-bucket)。

### Histogram

`histogram` value source 可应用于数值字段，以在数值上构建固定大小的区间。`interval` 参数定义数值如何转换。

例如，`interval` 设为 `5` 时，值 `101` 会被转换为 `100`，作为 `100` 到 `105` 区间的 key。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"histo":{"histogram":{"field":"price","interval":5}}}]}}}}
```

与 `histogram` 聚合一样，可以使用运行时字段创建 composite 桶的值。

```bash
GET /_search
{"runtime_mappings":{"price.discounted":{"type":"double","script":"""double price = doc['price'].value;if(doc['product'].value =='mad max'){
          price *=0.8;}
        emit(price);"""}},"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"price":{"histogram":{"interval":5,"field":"price.discounted"}}}]}}}}
```

### Date histogram

`date_histogram` 类似 `histogram` value source，区别在于 interval 通过日期 / 时间表达式指定。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d"}}}]}}}}
```

上述示例按天创建 interval，并将所有 `timestamp` 值转换到其最近 interval 的开始。

可用 interval 表达式：

- `year`
- `quarter`
- `month`
- `week`
- `day`
- `hour`
- `minute`
- `second`

时间值也可以通过[时间单位](/rest_apis/api_convention/common_options#时间单位)支持的缩写指定。注意不支持小数时间值；例如 `1.5h` 可改为 `90m`。

#### Format

Elasticsearch 内部将日期表示为 64 位数字，即自 epoch 以来的毫秒时间戳。这些时间戳默认作为桶 key 返回。可以使用 `format` 参数返回格式化日期字符串。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d","format":"yyyy-MM-dd"}}}]}}}}
```

支持表达性日期格式模式。

#### Time Zone

日期时间在 Elasticsearch 中以 UTC 存储。默认情况下，所有分桶和取整也使用 UTC。可使用 `time_zone` 参数指定不同时区进行分桶。

时区可以指定为：

- ISO 8601 UTC 偏移，例如 `+01:00` 或 `-08:00`
- TZ 数据库中的时区 ID，例如 `America/Los_Angeles`

#### Offset

使用 `offset` 参数可按指定的正值 `+` 或负值 `-` 修改每个桶的起始值，例如 `1h` 表示一小时，`1d` 表示一天。

例如，使用 `day` interval 时，每个桶从午夜到午夜。设置 `offset` 为 `+6h` 后，每个桶从早上 6 点到次日早上 6 点。

```bash
PUT my-index-000001/_doc/1?refresh
{"date":"2015-10-01T05:30:00Z"}
```

```bash
PUT my-index-000001/_doc/2?refresh
{"date":"2015-10-01T06:30:00Z"}
```

```bash
GET my-index-000001/_search?size=0
{"aggs":{"my_buckets":{"composite":{"sources":[{"date":{"date_histogram":{"field":"date","calendar_interval":"day","offset":"+6h","format":"iso8601"}}}]}}}}
```

JSON 响应：

```json
{..."aggregations":{"my_buckets":{"after_key":{"date":"2015-10-01T06:00:00.000Z"},"buckets":[{"key":{"date":"2015-09-30T06:00:00.000Z"},"doc_count":1},{"key":{"date":"2015-10-01T06:00:00.000Z"},"doc_count":1}]}}}
```

上述请求不会创建从午夜开始的单个桶，而是将文档分组到从早上 6 点开始的桶中。

每个桶的起始 `offset` 在计算完 `time_zone` 调整后计算。

### GeoTile grid

`geotile_grid` value source 用于 `geo_point` 字段，将点分组到表示网格单元的桶中。结果网格可以是稀疏的，只包含有匹配数据的单元。

每个单元对应在线地图网站常用的地图瓦片。每个单元使用 `"{zoom}/{x}/{y}"` 格式标记，其中 `zoom` 等于用户指定的 precision。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"tile":{"geotile_grid":{"field":"location","precision":8}}}]}}}}
```

#### Precision

最高精度的 geotile 长度为 `29`，其单元覆盖面积小于 `10cm x 10cm`。这种精度特别适合复合聚合，因为每个瓦片不需要生成并加载到内存中。

precision 范围为 `0` 到 `29`（包含边界）。

#### 边界框过滤（Bounding box filtering）

`geotile_grid` source 可以选择性地限制到某个地理边界框，从而减少使用的瓦片范围。当只需要对某个地理区域进行高精度瓦片化时，这些边界很有用。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"tile":{"geotile_grid":{"field":"location","precision":22,"bounds":{"top_left":"POINT (4.9 52.4)","bottom_right":"POINT (5.0 52.3)"}}}}]}}}}
```

### 混合不同的值来源（Mixing different value sources）

`sources` 参数接受 value sources 数组。可以混合不同类型的 value source 来创建复合桶。

例如，使用 `date_histogram` 和 `terms` 两个 value source 创建复合桶。每个桶由两个值组成，一个对应每个 value source。允许任意类型组合，并保持数组中的顺序。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d"}}},{"product":{"terms":{"field":"product"}}}]}}}}
```

也可以组合多个 source：

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"shop":{"terms":{"field":"shop"}}},{"product":{"terms":{"field":"product"}}},{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d"}}}]}}}}
```

## 排序（Order）

默认情况下，composite 桶按其自然排序：值按升序排序。

当请求多个 value source 时，排序按 value source 逐个进行：先比较复合桶的第一个值，如果相等，再使用复合桶中的下一个值进行打破平局。

也就是说，复合桶 `[foo, 100]` 小于 `[foobar, 0]`，因为 `foo` 小于 `foobar`。

可以通过在 value source 定义中设置 `order` 为 `asc`（默认）或 `desc` 来定义每个 value source 的排序方向。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d","order":"desc"}}},{"product":{"terms":{"field":"product","order":"asc"}}}]}}}}
```

上述请求会在比较 `date_histogram` source 的值时使用降序，在比较 `terms` source 的值时使用升序。

## 缺失桶（Missing bucket）

默认情况下，缺少某个 source 值的文档会被忽略。可以通过设置 `missing_bucket` 为 `true` 将它们包含在响应中，默认值为 `false`。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"product_name":{"terms":{"field":"product","missing_bucket":true,"missing_order":"last"}}}]}}}}
```

上述示例中，`product_name` source 会为没有 `product` 值的文档发出显式 `null` 桶。该桶放在最后。

可以使用可选参数 `missing_order` 控制 `null` 桶的位置：

- `first`：放在最前
- `last`：放在最后
- 省略或 `default`：由 source 的 `order` 决定位置
  - `order` 为 `asc` 时，`null` 桶在第一位
  - `order` 为 `desc` 时，`null` 桶在最后一位

## Size

`size` 参数用于定义返回多少个复合桶。每个复合桶被视为单个桶，因此 `size: 10` 会返回由 value sources 创建的前 10 个复合桶。

响应中包含每个复合桶的值，这些值放在数组中，数组元素是从每个 value source 提取的值。

默认值为 `10`。

## 分页（Pagination）

如果复合桶数量太多或未知，无法在单个响应中返回，可以将检索拆分为多个请求。

由于复合桶是扁平的，请求的 `size` 正是响应中返回的复合桶数量，前提是至少有 `size` 个复合桶可返回。

如果要检索所有复合桶，建议使用较小的 `size`，例如 `100` 或 `1000`，然后使用 `after` 参数检索后续结果。

第一页：

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"size":2,"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d"}}},{"product":{"terms":{"field":"product"}}}]}}}}
```

返回：

```json
{..."aggregations":{"my_buckets":{"after_key":{"date":1494288000000,"product":"mad max"},"buckets":[{"key":{"date":1494201600000,"product":"rocky"},"doc_count":1},{"key":{"date":1494288000000,"product":"mad max"},"doc_count":2}]}}}
```

要获取下一组桶，需要重新发送相同聚合，并将 `after` 参数设为上一次响应中返回的 `after_key` 值。

下一页：

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"size":2,"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d","order":"desc"}}},{"product":{"terms":{"field":"product","order":"asc"}}}],"after":{"date":1494288000000,"product":"mad max"}}}}}
```

`after` 会将聚合限制为排序在提供值**之后**的桶。

`after_key` 通常是响应中最后一个桶的 key，但不保证一定如此。应始终使用返回的 `after_key`，不要从桶中自行推导。

## 提前终止（Early termination）

为获得最佳性能，应设置索引排序（index sort），使其匹配复合聚合中 source 顺序的部分或全部。

例如，以下索引排序：

```bash
PUT my-index-000001
{"settings":{"index":{"sort.field":["username","timestamp"],"sort.order":["asc","desc"]}},"mappings":{"properties":{"username":{"type":"keyword","doc_values":true},"timestamp":{"type":"date"}}}}
```

表示该索引先按 `username` 排序，再按 `timestamp` 排序：`username` 为升序 `asc`，`timestamp` 为降序 `desc`。

该索引排序可优化以下复合聚合：

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"user_name":{"terms":{"field":"user_name"}}}]}}}}
```

这里 `user_name` 是索引排序的前缀，且顺序匹配 `asc`。

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"user_name":{"terms":{"field":"user_name"}}},{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d","order":"desc"}}}]}}}}
```

这里 `user_name` 是索引排序的前缀，顺序匹配 `asc`；`timestamp` 也匹配前缀，顺序匹配 `desc`。

为了优化提前终止，建议在请求中将 `track_total_hits` 设置为 `false`。匹配请求的总命中数可在第一次请求中获取；每一页都计算该值成本较高。

```bash
GET /_search
{"size":0,"track_total_hits":false,"aggs":{"my_buckets":{"composite":{"sources":[{"user_name":{"terms":{"field":"user_name"}}},{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d","order":"desc"}}}]}}}}
```

source 顺序很重要。上面的示例中，如果交换 `user_name` 和 `timestamp`，会停用排序优化，因为该配置不再匹配索引排序规范。

如果 source 顺序对用例不重要，可遵循以下简单准则：

- 将基数最高的字段放在前面
- 确保字段顺序与索引排序顺序一致
- 将多值字段放在最后，因为它们不能用于提前终止

索引排序可能会降低索引速度。务必针对具体用例和数据集测试索引排序，确保满足需求。如果不合适，需要注意：当查询匹配所有文档（`match_all` 查询）时，复合聚合也会尝试在未排序索引上提前终止。

## 子聚合（Sub-aggregations）

与任何多桶聚合一样，`composite` 聚合可以包含子聚合。这些子聚合可用于在父聚合创建的每个复合桶上计算其他桶或统计信息。

例如，以下示例计算每个复合桶中某字段的平均值：

```bash
GET /_search
{"size":0,"aggs":{"my_buckets":{"composite":{"sources":[{"date":{"date_histogram":{"field":"timestamp","calendar_interval":"1d","order":"desc"}}},{"product":{"terms":{"field":"product"}}}],"aggregations":{"the_avg":{"avg":{"field":"price"}}}}}}
```

返回：

```json
{..."aggregations":{"my_buckets":{"after_key":{"date":1494201600000,"product":"rocky"},"buckets":[{"key":{"date":1494460800000,"product":"apocalypse now"},"doc_count":1,"the_avg":{"value":10.0}},{"key":{"date":1494374400000,"product":"mad max"},"doc_count":1,"the_avg":{"value":27.0}},{"key":{"date":1494288000000,"product":"mad max"},"doc_count":2,"the_avg":{"value":22.5}},{"key":{"date":1494201600000,"product":"rocky"},"doc_count":1,"the_avg":{"value":10.0}}]}}}
```

## 管道聚合（Pipeline aggregations）

`composite` 聚合当前不兼容管道聚合，并且在大多数情况下也没有意义。

例如，由于复合聚合的分页特性，一个逻辑分区（例如一天）可能分布在多个页面中。管道聚合只对最终桶列表进行后处理，因此类似 `derivative` 的聚合如果运行在某个 composite 页面上，可能得到不准确结果，因为它只考虑了该页面上的“部分”结果。

自包含于单个桶的管道聚合（例如 `bucket_selector`）未来可能得到支持。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-composite-aggregation.html)
