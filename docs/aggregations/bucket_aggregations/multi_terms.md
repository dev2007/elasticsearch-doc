# 多词条聚合（Multi terms aggregation）

`multi terms` 是一种基于多桶值来源的聚合，其中桶会动态构建：每个唯一的值组合对应一个桶。

`multi terms` 聚合与 `terms` 聚合非常相似，但在大多数情况下它会比 `terms` 聚合更慢，并且消耗更多内存。因此，如果同一组字段经常被使用，更高效的方式是为这些字段索引一个组合键作为单独字段，并在该字段上使用 `terms` 聚合。

`multi_term` 聚合在需要按复合键的文档数量或指标聚合排序并获取 Top N 结果时最有用。如果不需要排序，并且预期检索所有值，则使用嵌套 `terms` 聚合或 `composite` 聚合会更快、更节省内存。

## 示例

```bash
GET /products/_search
{
  "aggs": {
    "genres_and_products": {
      "multi_terms": {
        "terms": [{
          "field": "genre"
        }, {
          "field": "product"
        }]
      }
    }
  }
}
```

`multi_terms` 聚合可以处理与 `terms` 聚合相同的字段类型，并支持大多数 `terms` 聚合参数。

响应：

```json
{
  ...
  "aggregations" : {
    "genres_and_products" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : [
            "rock",
            "Product A"
          ],
          "key_as_string" : "rock|Product A",
          "doc_count" : 2
        },
        {
          "key" : [
            "electronic",
            "Product B"
          ],
          "key_as_string" : "electronic|Product B",
          "doc_count" : 1
        },
        {
          "key" : [
            "jazz",
            "Product B"
          ],
          "key_as_string" : "jazz|Product B",
          "doc_count" : 1
        },
        {
          "key" : [
            "rock",
            "Product B"
          ],
          "key_as_string" : "rock|Product B",
          "doc_count" : 1
        }
      ]
    }
  }
}
```

- `doc_count_error_upper_bound`：每个 term 文档计数误差的上界。
- `sum_other_doc_count`：当唯一 term 很多时，Elasticsearch 只返回 top terms；该值是未返回桶的文档计数总和。
- `buckets`：top 桶列表。
- `key`：值数组，顺序与聚合参数 `terms` 中表达式的顺序一致。

默认情况下，`multi_terms` 聚合返回按 `doc_count` 排序的 top 10 term 桶。可以通过 `size` 参数更改此默认行为。

## 参数

- `terms`

  （必需，数组）指定组成复合键的字段列表，例如 `[{"field": "genre"}, {"field": "product"}]`。返回的 `key` 数组顺序与 `terms` 中字段顺序一致；每个项可包含 `field`，也可设置 `missing`。

- `size`

  （可选，整数）定义从整体 term 列表中返回多少个 term 桶，默认 `10`。

- `shard_size`

  （可选，整数）请求值越高结果越准确，但计算最终结果也更昂贵。默认值为 `size * 1.5 + 10`。

- `show_term_doc_count_error`

  （可选，布尔值）按 term 计算文档计数误差，默认 `false`。

- `order`

  （可选）指定桶的排序方式，默认按每个桶中的文档数排序。文档数相同时，以桶的 terms 值作为打破平局的依据。

- `min_doc_count`

  （可选，整数）桶被返回所需的最小文档数，默认 `1`。

- `shard_min_doc_count`

  （可选，整数）桶在每个分片上被返回所需的最小文档数，默认等于 `min_doc_count`。

- `collect_mode`

  （可选，字符串）指定数据收集策略，支持 `depth_first` 和 `breadth_first`，默认 `breadth_first`。

## 脚本（Script）

使用运行时字段生成 terms：

```bash
GET /products/_search
{
  "runtime_mappings": {
    "genre.length": {
      "type": "long",
      "script": "emit(doc['genre'].value.length())"
    }
  },
  "aggs": {
    "genres_and_products": {
      "multi_terms": {
        "terms": [
          {
            "field": "genre.length"
          },
          {
            "field": "product"
          }
        ]
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations" : {
    "genres_and_products" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : [
            4,
            "Product A"
          ],
          "key_as_string" : "4|Product A",
          "doc_count" : 2
        },
        {
          "key" : [
            4,
            "Product B"
          ],
          "key_as_string" : "4|Product B",
          "doc_count" : 2
        },
        {
          "key" : [
            10,
            "Product B"
          ],
          "key_as_string" : "10|Product B",
          "doc_count" : 1
        }
      ]
    }
  }
}
```

## 缺失值（Missing value）

`missing` 参数定义如何处理缺少值的文档。默认情况下，如果任一 key 组件缺失，整个文档都会被忽略。也可以使用 `missing` 参数将这些文档视为具有某个值。

```bash
GET /products/_search
{
  "aggs": {
    "genres_and_products": {
      "multi_terms": {
        "terms": [
          {
            "field": "genre"
          },
          {
            "field": "product",
            "missing": "Product Z"
          }
        ]
      }
    }
  }
}
```

响应：

```json
{
   ...
   "aggregations" : {
    "genres_and_products" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : [
            "rock",
            "Product A"
          ],
          "key_as_string" : "rock|Product A",
          "doc_count" : 2
        },
        {
          "key" : [
            "electronic",
            "Product B"
          ],
          "key_as_string" : "electronic|Product B",
          "doc_count" : 1
        },
        {
          "key" : [
            "electronic",
            "Product Z"
          ],
          "key_as_string" : "electronic|Product Z",
          "doc_count" : 1
        },
        {
          "key" : [
            "jazz",
            "Product B"
          ],
          "key_as_string" : "jazz|Product B",
          "doc_count" : 1
        },
        {
          "key" : [
            "rock",
            "Product B"
          ],
          "key_as_string" : "rock|Product B",
          "doc_count" : 1
        }
      ]
    }
  }
}
```

没有 `product` 字段值的文档会与具有 `Product Z` 值的文档落入同一个桶。

## 混合字段类型（Mixing field types）

当跨多个索引进行聚合时，被聚合字段的类型在所有索引中可能并不相同。某些类型彼此兼容，例如 `integer` 和 `long`、`float` 和 `double`。但是，当类型混合了十进制数和非十进制数时，`terms` 聚合会将非十进制数提升为十进制数，这可能导致桶值精度损失。

## 子聚合与排序示例

与大多数桶聚合一样，`multi_term` 支持子聚合，并支持按指标子聚合对桶进行排序。

```bash
GET /products/_search
{
  "aggs": {
    "genres_and_products": {
      "multi_terms": {
        "terms": [
          {
            "field": "genre"
          },
          {
            "field": "product"
          }
        ],
        "order": {
          "total_quantity": "desc"
        }
      },
      "aggs": {
        "total_quantity": {
          "sum": {
            "field": "quantity"
          }
        }
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations" : {
    "genres_and_products" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : [
            "jazz",
            "Product B"
          ],
          "key_as_string" : "jazz|Product B",
          "doc_count" : 1,
          "total_quantity" : {
            "value" : 10.0
          }
        },
        {
          "key" : [
            "rock",
            "Product A"
          ],
          "key_as_string" : "rock|Product A",
          "doc_count" : 2,
          "total_quantity" : {
            "value" : 9.0
          }
        },
        {
          "key" : [
            "electronic",
            "Product B"
          ],
          "key_as_string" : "electronic|Product B",
          "doc_count" : 1,
          "total_quantity" : {
            "value" : 3.0
          }
        },
        {
          "key" : [
            "rock",
            "Product B"
          ],
          "key_as_string" : "rock|Product B",
          "doc_count" : 1,
          "total_quantity" : {
            "value" : 1.0
          }
        }
      ]
    }
  }
}
```

## 限制

- `multi_terms` 通常比 `terms` 聚合更慢，并消耗更多内存。
- 如果同一组字段频繁使用，建议索引一个组合键字段并在该字段上使用 `terms` 聚合。
- 如果需要按复合键的文档数量或指标聚合排序并获取 Top N，`multi_terms` 更有用；如果不需要排序且预期返回所有值，嵌套 `terms` 聚合或 `composite` 聚合更快、更节省内存。
- 只能处理与 `terms` 聚合相同的字段类型，且仅支持大多数 `terms` 聚合参数。
- 默认情况下，任一 key 组件缺失时整个文档会被忽略；可通过 `missing` 改变行为。
- 跨索引聚合时混合字段类型可能导致精度损失。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-multi-terms-aggregation.html)
