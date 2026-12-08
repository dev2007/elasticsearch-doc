# 嵌套聚合（Nested aggregation）

`nested` 是一种特殊的单桶聚合，用于对嵌套文档（nested documents）进行聚合。

例如，假设有一个 `products` 索引，每个 product 包含一个 resellers 列表，每个 reseller 都有自己的产品价格。

## 示例

创建映射：

```bash
PUT /products
{
  "mappings": {
    "properties": {
      "resellers": {
        "type": "nested",
        "properties": {
          "reseller": {
            "type": "keyword"
          },
          "price": {
            "type": "double"
          }
        }
      }
    }
  }
}
```

`resellers` 是一个包含嵌套文档的数组。

添加一个包含两个 resellers 的 product（这里对 `name` 字段使用动态映射）：

```bash
PUT /products/_doc/0?refresh
{
  "name": "LED TV",
  "resellers": [
    {
      "reseller": "companyA",
      "price": 350
    },
    {
      "reseller": "companyB",
      "price": 500
    }
  ]
}
```

下面的请求返回某 product 可以购买的最低价格：

```bash
GET /products/_search?size=0
{
  "query": {
    "match": {
      "name": "led tv"
    }
  },
  "aggs": {
    "resellers": {
      "nested": {
        "path": "resellers"
      },
      "aggs": {
        "min_price": {
          "min": {
            "field": "resellers.price"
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
  ...,
  "aggregations": {
    "resellers": {
      "doc_count": 2,
      "min_price": {
        "value": 350.0
      }
    }
  }
}
```

`nested` 聚合需要指定顶层文档中嵌套文档的 `path`。指定 `path` 后，可以在这些嵌套文档上定义任意类型的聚合。本例中的 `path` 为 `resellers`，子聚合 `min_price` 对 `resellers.price` 执行 `min` 聚合。

## 使用 filter 子聚合筛选特定 reseller

可以使用 `filter` 子聚合返回特定 reseller 的结果：

```bash
GET /products/_search?size=0
{
  "query": {
    "match": {
      "name": "led tv"
    }
  },
  "aggs": {
    "resellers": {
      "nested": {
        "path": "resellers"
      },
      "aggs": {
        "filter_reseller": {
          "filter": {
            "bool": {
              "filter": [
                {
                  "term": {
                    "resellers.reseller": "companyB"
                  }
                }
              ]
            }
          },
          "aggs": {
            "min_price": {
              "min": {
                "field": "resellers.price"
              }
            }
          }
        }
      }
    }
  }
}
```

搜索返回：

```json
{
  ...,
  "aggregations": {
    "resellers": {
      "doc_count": 2,
      "filter_reseller": {
        "doc_count": 1,
        "min_price": {
          "value": 500.0
        }
      }
    }
  }
}
```

## 参数

- `path`

  （必需，字符串）指定嵌套文档在顶层文档中的路径，例如 `"path": "resellers"`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-nested-aggregation.html)
