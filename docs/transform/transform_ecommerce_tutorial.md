# 教程：转换 eCommerce 示例数据（Transforming the eCommerce sample data）

本教程使用 Kibana 的 eCommerce 示例数据集，演示如何创建 pivot transform 和 latest transform。

## 预览 pivot transform

按 `customer_id` 分组，只过滤 EUR 货币订单，并汇总订单数量、无税总价、最大数量和唯一订单数：

```http
POST _transform/_preview
{
  "source": {
    "index": "kibana_sample_data_ecommerce",
    "query": {
      "bool": {
        "filter": {
          "term": {
            "currency": "EUR"
          }
        }
      }
    }
  },
  "pivot": {
    "group_by": {
      "customer_id": {
        "terms": {
          "field": "customer_id"
        }
      }
    },
    "aggregations": {
      "total_quantity.sum": {
        "sum": {
          "field": "total_quantity"
        }
      },
      "taxless_total_price.sum": {
        "sum": {
          "field": "taxless_total_price"
        }
      },
      "total_quantity.max": {
        "max": {
          "field": "total_quantity"
        }
      },
      "order_id.cardinality": {
        "cardinality": {
          "field": "order_id"
        }
      }
    }
  }
}
```

预览结果类似：

```json
{
  "preview": [
    {
      "total_quantity": {"max": 2, "sum": 118.0},
      "taxless_total_price": {"sum": 3946.9765625},
      "customer_id": "10",
      "order_id": {"cardinality": 59}
    }
  ],
  "generated_dest_index": {
    "mappings": {
      "properties": {
        "total_quantity.sum": {"type": "double"},
        "total_quantity": {"type": "object"},
        "taxless_total_price.sum": {"type": "double"},
        "order_id.cardinality": {"type": "long"},
        "customer_id": {"type": "keyword"},
        "total_quantity.max": {"type": "integer"},
        "order_id": {"type": "object"}
      }
    },
    "settings": {
      "index": {
        "number_of_shards": "1",
        "auto_expand_replicas": "0-1"
      }
    },
    "aliases": {}
  }
}
```

`generated_dest_index` 显示 transform 推导出的目标索引映射和设置。

## 创建 transform

可以先用创建索引 API 按推导结果显式创建目标索引，再创建 transform：

```http
PUT /ecommerce-customers
{
  "mappings": {
    "properties": {
      "total_quantity.sum": {"type": "double"},
      "total_quantity": {"type": "object"},
      "taxless_total_price.sum": {"type": "double"},
      "order_id.cardinality": {"type": "long"},
      "customer_id": {"type": "keyword"},
      "total_quantity.max": {"type": "integer"},
      "order_id": {"type": "object"}
    }
  }
}
```

```http
PUT _transform/ecommerce-customer-transform
{
  "source": {
    "index": ["kibana_sample_data_ecommerce"],
    "query": {
      "bool": {
        "filter": {
          "term": {
            "currency": "EUR"
          }
        }
      }
    }
  },
  "pivot": {
    "group_by": {
      "customer_id": {
        "terms": {
          "field": "customer_id"
        }
      }
    },
    "aggregations": {
      "total_quantity.sum": {"sum": {"field": "total_quantity"}},
      "taxless_total_price.sum": {"sum": {"field": "taxless_total_price"}},
      "total_quantity.max": {"max": {"field": "total_quantity"}},
      "order_id.cardinality": {"cardinality": {"field": "order_id"}}
    }
  },
  "dest": {
    "index": "ecommerce-customers"
  },
  "retention_policy": {
    "time": {
      "field": "order_date",
      "max_age": "60d"
    }
  }
}
```

## 启动 transform

```http
POST _transform/ecommerce-customer-transform/_start
```

## 预览 latest transform

latest transform 可按唯一键保留最新文档。下例按国家和区域分组，按 `order_date` 排序：

```http
POST _transform/_preview
{
  "source": {
    "index": "kibana_sample_data_ecommerce",
    "query": {
      "bool": {
        "filter": {
          "term": {
            "currency": "EUR"
          }
        }
      }
    }
  },
  "latest": {
    "unique_key": [
      "geoip.country_iso_code",
      "geoip.region_name"
    ],
    "sort": "order_date"
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ecommerce-transforms.html)
