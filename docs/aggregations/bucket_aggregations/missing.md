# 缺失值聚合（Missing aggregation）

一种基于字段数据的单桶聚合，创建一个桶，包含当前文档集上下文中所有缺少某字段值的文档（实际上是缺少该字段，或字段值被设置为配置的 NULL 值）。该聚合器通常会与其他基于字段数据的桶聚合（例如范围聚合）配合使用，用于返回那些因缺少字段值而无法被放入其他任何桶的所有文档的信息。

## 示例

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "products_without_a_price": {
      "missing": {
        "field": "price"
      }
    }
  }
}
```

上例中，我们得到没有价格的产品总数。

响应：

```json
{
  ...
  "aggregations": {
    "products_without_a_price": {
      "doc_count": 0
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要检查缺失值的字段名。示例中使用 `"price"`，用于统计没有价格字段值的产品数量。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-missing-aggregation.html)
