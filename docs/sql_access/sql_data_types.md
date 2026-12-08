# 数据类型（Data Types）

| Elasticsearch 类型 | Elasticsearch SQL 类型 | SQL 类型 | SQL 精度 |
|---|---|---|---|
| **核心类型** | | | |
| null | null | NULL | 0 |
| boolean | boolean | BOOLEAN | 1 |
| byte | byte | TINYINT | 3 |
| short | short | SMALLINT | 5 |
| integer | integer | INTEGER | 10 |
| long | long | BIGINT | 19 |
| unsigned_long（技术预览） | unsigned_long | BIGINT | 20 |
| double | double | DOUBLE | 15 |
| float | float | REAL | 7 |
| half_float | half_float | FLOAT | 3 |
| scaled_float | scaled_float | DOUBLE | 15 |
| keyword 类型族 | keyword | VARCHAR | 32,766 |
| text | text | VARCHAR | 2,147,483,647 |
| binary | binary | VARBINARY | 2,147,483,647 |
| date | datetime | TIMESTAMP | 29 |
| ip | ip | VARCHAR | 39 |
| version | version | VARCHAR | 32,766 |
| **复杂类型** | | | |
| object | object | STRUCT | 0 |
| nested | nested | STRUCT | 0 |
| **不支持的类型** | | | |
| 上面未提及的类型 | unsupported | OTHER | 0 |

大多数 Elasticsearch 数据类型都可用于 Elasticsearch SQL，如上表所示。可以看到，除 `date` 类型映射为 Elasticsearch SQL 中的 `datetime` 外，所有 Elasticsearch 数据类型都映射为 Elasticsearch SQL 中同名的类型。这样是为了避免与 ANSI SQL 类型 `DATE`（仅日期）和 `TIME`（仅时间）混淆；这两个类型在 Elasticsearch SQL 查询中也受支持（通过 `CAST`/`CONVERT` 使用），但并不对应 Elasticsearch 中的实际映射。

显然，Elasticsearch 中的类型并不都能在 SQL 中找到对应类型，反之亦然。因此 Elasticsearch SQL 更倾向于使用前者的类型特性，因为 Elasticsearch 才是底层存储。

除上述类型外，Elasticsearch SQL 还支持运行时特有的 SQL 类型，这些类型在 Elasticsearch 中没有对应类型。此类类型无法从 Elasticsearch 加载（因为它不认识它们），但可以在 Elasticsearch SQL 的查询或其结果中使用。

下表列出这些类型：

| SQL 类型 | SQL 精度 |
|---|---:|
| date | 29 |
| time | 18 |
| interval_year | 7 |
| interval_month | 7 |
| interval_day | 23 |
| interval_hour | 23 |
| interval_minute | 23 |
| interval_second | 23 |
| interval_year_to_month | 7 |
| interval_day_to_hour | 23 |
| interval_day_to_minute | 23 |
| interval_day_to_second | 23 |
| interval_hour_to_minute | 23 |
| interval_hour_to_second | 23 |
| interval_minute_to_second | 23 |
| geo_point | 52 |
| geo_shape | 2,147,483,647 |
| shape | 2,147,483,647 |

## SQL 与多字段（multi-fields）

Elasticsearch 的一个核心概念是 analyzed 字段，即经过解析以便有效索引的全文本值。这类字段类型为 `text`，不用于排序或聚合，因为其实际值取决于所使用的分析器，因此 Elasticsearch 还提供了 `keyword` 类型来存储精确值。

大多数情况下（也是默认做法）是字符串同时使用两种类型。Elasticsearch 通过多字段（multi-fields）支持这一点，即以多种方式索引同一个字符串，例如同时作为 `text` 用于搜索、作为 `keyword` 用于排序和聚合。

由于 SQL 需要精确值，当遇到 `text` 字段时，Elasticsearch SQL 会寻找可用于比较、排序和聚合的精确多字段。它会查找第一个未规范化的 `keyword` 字段，并将其作为原始字段的精确值。

考虑以下字符串映射：

```json
{
  "first_name": {
    "type": "text",
    "fields": {
      "raw": {
        "type": "keyword"
      }
    }
  }
}
```

以下 SQL 查询：

```sql
SELECT first_name FROM index WHERE first_name = 'John'
```

等同于：

```sql
SELECT first_name FROM index WHERE first_name.raw = 'John'
```

因为 Elasticsearch SQL 会自动选用 `raw` 多字段进行精确匹配。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-data-types.html)
