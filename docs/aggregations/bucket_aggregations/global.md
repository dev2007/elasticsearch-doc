# 全局聚合（Global aggregation）

全局聚合定义一个单桶，包含搜索执行上下文中的所有文档。该上下文由所搜索的索引和文档类型定义，但**不受**搜索查询本身影响。

全局聚合器只能作为顶层聚合器放置，因为将全局聚合器嵌入另一个桶聚合器中没有意义。

## 示例

```bash
POST /sales/_search?size=0
{
  "query": {
    "match": {
      "type": "t-shirt"
    }
  },
  "aggs": {
    "all_products": {
      "global": {},
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        }
      }
    },
    "t_shirts": {
      "avg": {
        "field": "price"
      }
    }
  }
}
```

- `global` 聚合的主体为空。
- 注册在此 `global` 聚合下的子聚合。

上述聚合演示了如何在搜索上下文中对所有文档计算聚合（本例为 `avg_price`），而不管查询条件如何（本例会计算目录中所有商品的平均价格，而不仅是“衬衫”的平均价格）。

响应：

```json
{
  ...
  "aggregations": {
    "all_products": {
      "doc_count": 7,
      "avg_price": {
        "value": 140.71428571428572
      }
    },
    "t_shirts": {
      "value": 128.33333333333334
    }
  }
}
```

- 参与聚合的文档数量（本例中为搜索上下文中的所有文档）。
- 索引中所有商品的平均价格。
- 所有 T-shirt 的平均价格。

如示例所示，查询匹配 `type: t-shirt`，但 `all_products` 下的 `avg_price` 子聚合仍会计算所有商品的平均价格，而不是只计算 T-shirt。相反，`t_shirts` 是不在 `global` 内的普通聚合，因此受查询影响，只计算匹配 T-shirt 的文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-global-aggregation.html)
