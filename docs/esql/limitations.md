# ES|QL 限制（ES|QL limitations）

## 结果集大小限制

默认情况下，ES|QL 查询最多返回 1000 行。可以使用 `LIMIT` 命令将行数增加到最多 10,000 行。无论 `LIMIT` 命令的值如何，查询都不会返回超过 10,000 行。

此限制仅适用于查询检索到的行数。查询和聚合都在完整数据集上运行。

要克服这一限制：

- 通过修改查询使其只返回相关数据，来减小结果集大小。使用 `WHERE` 选择数据的较小子集。
- 把查询后的处理移到查询本身中进行。可以使用 ES|QL `STATS` 命令在查询中聚合数据。

默认和最大限制可以通过以下动态集群设置更改：

- `esql.query.result_truncation_default_size`
- `esql.query.result_truncation_max_size`

## 字段类型

### 支持的类型

ES|QL 目前支持以下字段类型：

- `alias`
- `boolean`
- `date`
- `date_nanos`（技术预览）
  - 以下函数尚不支持 date nanos：`bucket`、`date_format`、`date_parse`、`date_diff`、`date_extract`
  - 可以使用 `to_datetime` 转换为毫秒日期，以使用这些不受支持的函数
- `double`（`float`、`half_float`、`scaled_float` 均表示为 `double`）
- `ip`
- `keyword` 族，包括 `keyword`、`constant_keyword` 和 `wildcard`
- `int`（`short` 和 `byte` 表示为 `int`）
- `long`
- `null`
- `text`
- `unsigned_long` [预览]
  > 此功能处于技术预览阶段，可能会在未来的版本中更改或删除。Elastic 会努力修复任何问题，但技术预览中的功能不受官方 GA 功能的支持 SLA 约束。
- `version`
- 空间类型
  - `geo_point`
  - `geo_shape`
  - `point`
  - `shape`

### 不支持的类型

ES|QL 尚不支持以下字段类型：

- TSDB 指标
  - `counter`
  - `position`
  - `aggregate_metric_double`
- 日期/时间
  - `date_range`
- 其他类型
  - `binary`
  - `completion`
  - `dense_vector`
  - `double_range`
  - `flattened`
  - `float_range`
  - `histogram`
  - `integer_range`
  - `ip_range`
  - `long_range`
  - `nested`
  - `rank_feature`
  - `rank_features`
  - `search_as_you_type`

查询不支持类型的列会返回错误。如果查询中没有显式使用不支持类型的列，则该列会以 null 值返回，但嵌套字段除外。嵌套字段根本不会返回。

### 支持类型的限制

某些字段类型并非在所有上下文中都受支持：

- 空间类型在 `SORT` 处理命令中不受支持。将以下类型的列指定为排序参数会导致错误：
  - `geo_point`
  - `geo_shape`
  - `cartesian_point`
  - `cartesian_shape`

此外，查询多个索引时，同一个字段可能被映射为多种类型。这些字段不能直接在查询中使用，也不能在结果中返回，除非显式转换为单一类型。

## _source 可用性

ES|QL 不支持禁用了 `_source` 字段的配置。

ES|QL 对 synthetic `_source` 的支持目前处于实验阶段 [预览]。
> 此功能处于技术预览阶段，可能会在未来的版本中更改或删除。Elastic 会努力修复任何问题，但技术预览中的功能不受官方 GA 功能的支持 SLA 约束。

## 全文搜索

ES|QL 对全文搜索的支持目前处于技术预览阶段 [预览]。
> 此功能处于技术预览阶段，可能会在未来的版本中更改或删除。Elastic 会努力修复任何问题，但技术预览中的功能不受官方 GA 功能的支持 SLA 约束。

全文搜索的一个限制是，必须在 `FROM` 源命令之后、且离它足够近的位置，在 `WHERE` 命令中直接使用搜索函数（如 `MATCH`）。否则，查询将因验证错误而失败。另一个限制是，包含全文搜索函数的 `WHERE` 命令不能再使用析取（`OR`）。

由于 ES|QL 处理文本值的方式，对 text 字段的查询类似于对 keyword 字段的查询：区分大小写且需要匹配完整字符串。

例如，写入一个值为 `Elasticsearch query language` 的 `text` 类型字段后，下面的 `WHERE` 子句不会匹配，因为 `LIKE` 运算符区分大小写：

```esql
| WHERE field LIKE "elasticsearch query language"
```

下面的 `WHERE` 子句同样不会匹配，因为 `LIKE` 运算符尝试匹配整个字符串：

```esql
| WHERE field LIKE "Elasticsearch"
```

作为变通方法，可以使用通配符和正则表达式。例如：

```esql
| WHERE field RLIKE "[Ee]lasticsearch.*"
```

## text 字段的行为类似于 keyword 字段

虽然 ES|QL 支持 `text` 字段，但 ES|QL 并不像 Search API 那样处理这些字段。ES|QL 查询不会查询或聚合已分析的字符串（analyzed string）。相反，ES|QL 查询会尝试获取 text 字段 `keyword` 族类型的子字段，并对该子字段进行查询/聚合。如果无法检索关键字子字段，ES|QL 会从文档的 `_source` 中获取字符串。如果无法检索 `_source`（例如使用合成源时），则返回 `null`。

请注意，ES|QL 对 keyword 子字段的检索可能会产生意想不到的后果。对 text 字段的 ES|QL 查询区分大小写。此外，子字段可能已使用规范化器（normalizer）进行映射，该规范化器可以转换原始字符串；或者子字段可能已使用 `ignore_above` 进行映射，这会截断字符串。这些映射操作均不会应用于 ES|QL 查询，这可能导致误报或漏报。

为避免这些问题，最佳实践是明确所查询的字段，查询关键字子字段而不是 text 字段。

## 不支持时间序列数据流

ES|QL 不支持查询时间序列数据流（TSDS）。

## 日期运算限制

当最左边的表达式是日期时间时，日期运算表达式可以正常工作，例如：

```esql
now() + 1 year - 2hour  + ...
```

但使用括号或将日期时间放在右边尚不总是受支持。例如，以下表达式会失败：

```esql
1year + 2hour + now()
now() + (1year + 2hour)
```

日期运算不允许两个日期时间相减，例如：

```esql
now() - 2023-10-26
```

## ENRICH 限制

虽然支持全部三种 enrich 策略类型，但有一些限制需要注意：

- `geo_match` enrich 策略类型只支持 `intersects` 空间关系。
- `ENRICH` 命令中的 `match_field` 必须是正确的类型。例如，如果 enrich 策略的类型是 `geo_match`，则 `ENRICH` 命令中的 `match_field` 必须是 `geo_point` 或 `geo_shape` 类型。同样，range enrich 策略要求 `match_field` 的类型为 `integer`、`long`、`date` 或 `ip`，取决于原始 enrich 索引中 range 字段的类型。
- 不过，当 `match_field` 的类型为 `KEYWORD` 时，range 策略的此约束会放宽。在这种情况下，字段值将在查询执行期间逐行解析。如果任何值解析失败，该行的输出值将被设置为 `null`，会产生相应的警告，并且查询会继续执行。

## DISSECT 限制

`DISSECT` 命令不支持引用键（reference keys）。

## GROK 限制

`GROK` 命令不支持配置自定义模式或多个模式。`GROK` 命令不受 Grok watchdog 设置的约束。

## 多值限制

ES|QL 支持多值字段，但除非另有说明，函数作用于多值字段时会返回 `null`。可以通过多值函数将字段转换为单值来绕过此限制。

## 时区支持

ES|QL 只支持 `UTC` 时区。

## Kibana 限制

- Discover 处于 ES|QL 模式时，用于过滤数据的用户界面不可用。要过滤数据，请改为编写使用 `WHERE` 命令的查询。
- Discover 最多显示 10,000 行。此限制仅适用于查询检索到并在 Discover 中显示的行数。查询和聚合都在完整数据集上运行。
- Discover 最多显示 50 列。如果查询返回超过 50 列，Discover 只显示前 50 列。
- 从 Discover 导出 CSV 最多 10,000 行。此限制仅适用于查询检索到并在 Discover 中显示的行数。查询和聚合都在完整数据集上运行。
- 在不加任何过滤的情况下一次查询大量索引可能导致 Kibana 出现如下错误：`[esql] > Unexpected error from Elasticsearch: The content length (536885793) is bigger than the maximum allowed string (536870888). The response from ES|QL is too long. Use DROP or KEEP to limit the number of fields returned.`

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-limitations.html)
