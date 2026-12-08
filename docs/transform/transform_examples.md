# Transform 示例（Transform examples）

这些示例演示如何用 transform 从数据中获得有用的洞察，全部使用 Kibana 示例数据集。更详细的逐步示例参见 eCommerce 数据转换教程。

## 找出最佳客户

使用 eCommerce 订单示例数据，找出消费最多的客户。使用 `pivot` 类型，目标索引包含每个客户的订单数、订单总价、唯一商品数、每单平均价格和订购商品总量：

```http
POST _transform/_preview
{
  "source": {"index": "kibana_sample_data_ecommerce"},
  "dest": {"index": "sample_ecommerce_orders_by_customer"},
  "pivot": {
    "group_by": {
      "user": {"terms": {"field": "user"}},
      "customer_id": {"terms": {"field": "customer_id"}}
    },
    "aggregations": {
      "order_count": {"value_count": {"field": "order_id"}},
      "total_order_amt": {"sum": {"field": "taxful_total_price"}},
      "avg_amt_per_order": {"avg": {"field": "taxful_total_price"}},
      "avg_unique_products_per_order": {"avg": {"field": "total_unique_products"}},
      "total_unique_products": {"cardinality": {"field": "products.product_id"}}
    }
  }
}
```

- 目标索引，`_preview` 会忽略它。
- 选择了两个 `group_by` 字段，因此每个 `user` 与 `customer_id` 组合对应唯一一行。

预览 API 可提前看到带示例值的输出布局。该 transform 便于回答「哪些客户花费最多」「哪些客户每单花费最多」「哪些客户订购最频繁」等问题。

## 找出延误最多的航空公司

使用航班示例数据，先用查询过滤排除取消航班，然后按航空公司统计航班数、延误分钟总数和飞行分钟总数，最后用 `bucket_script` 计算延误占飞行时间的百分比：

```http
POST _transform/_preview
{
  "source": {
    "index": "kibana_sample_data_flights",
    "query": {
      "bool": {
        "filter": [{"term": {"Cancelled": false}}]
      }
    }
  },
  "dest": {"index": "sample_flight_delays_by_carrier"},
  "pivot": {
    "group_by": {
      "carrier": {"terms": {"field": "Carrier"}}
    },
    "aggregations": {
      "flights_count": {"value_count": {"field": "FlightNum"}},
      "delay_mins_total": {"sum": {"field": "FlightDelayMin"}},
      "flight_mins_total": {"sum": {"field": "FlightTimeMin"}},
      "delay_time_percentage": {
        "bucket_script": {
          "buckets_path": {
            "delay_time": "delay_mins_total.value",
            "flight_time": "flight_mins_total.value"
          },
          "script": "(params.delay_time / params.flight_time) * 100"
        }
      }
    }
  }
}
```

## 找出可疑客户端 IP

使用 Web 日志示例数据，把数据转换为以 `clientip` 为实体的索引，包含每个 IP 的字节数总和、不同 URL/代理/地理位置数量，以及用 filter 聚合统计不同 HTTP 响应类型：

```http
PUT _transform/suspicious_client_ips
{
  "source": {"index": "kibana_sample_data_logs"},
  "dest": {"index": "sample_weblogs_by_clientip"},
  "sync": {
    "time": {
      "field": "timestamp",
      "delay": "60s"
    }
  },
  "pivot": {
    "group_by": {
      "clientip": {"terms": {"field": "clientip"}}
    },
    "aggregations": {
      "url_dc": {"cardinality": {"field": "url.keyword"}},
      "bytes_sum": {"sum": {"field": "bytes"}},
      "geo.src_dc": {"cardinality": {"field": "geo.src"}},
      "agent_dc": {"cardinality": {"field": "agent.keyword"}},
      "geo.dest_dc": {"cardinality": {"field": "geo.dest"}},
      "responses.total": {"value_count": {"field": "timestamp"}},
      "success": {"filter": {"term": {"response": "200"}}},
      "error404": {"filter": {"term": {"response": "404"}}},
      "error5xx": {
        "filter": {
          "range": {
            "response": {"gte": 500, "lt": 600}
          }
        }
      },
      "timestamp.min": {"min": {"field": "timestamp"}},
      "timestamp.max": {"max": {"field": "timestamp"}},
      "timestamp.duration_ms": {
        "bucket_script": {
          "buckets_path": {
            "min_time": "timestamp.min.value",
            "max_time": "timestamp.max.value"
          },
          "script": "(params.max_time - params.min_time)"
        }
      }
    }
  }
}
```

`sync` 配置让 transform 持续运行，`delay: 60s` 应对最坏 60 秒的摄取延迟。创建后需要启动：

```http
POST _transform/suspicious_client_ips/_start
```

随后可搜索目标索引：

```http
GET sample_weblogs_by_clientip/_search
```

## 找出每个 IP 的最后一条日志事件

使用 Web 日志示例数据，以 `clientip` 为唯一键、`timestamp` 为排序字段，使用持续运行的 `latest` transform。还可以定义保留策略，只保留最近 30 天的文档：

```http
PUT _transform/last-log-from-clientip
{
  "source": {"index": ["kibana_sample_data_logs"]},
  "latest": {
    "unique_key": ["clientip"],
    "sort": "timestamp"
  },
  "frequency": "1m",
  "dest": {"index": "last-log-from-clientip"},
  "sync": {
    "time": {
      "field": "timestamp",
      "delay": "60s"
    }
  },
  "retention_policy": {
    "time": {
      "field": "timestamp",
      "max_age": "30d"
    }
  },
  "settings": {
    "max_page_search_size": 500
  }
}
```

创建后启动：

```http
POST _transform/last-log-from-clientip/_start
```

然后搜索 `last-log-from-clientip` 查看每个客户端 IP 的最新文档。

## 找出每小时向服务器发送字节最多的客户端 IP

使用 Web 日志示例数据，按时间字段做间隔一小时的 date histogram 分组，用 `max` 聚合得到 `bytes` 最大值，再用 `top_metrics` 返回发送字节最多的客户端 IP 及其地理位置：

```http
POST _transform/_preview
{
  "source": {"index": "kibana_sample_data_logs"},
  "pivot": {
    "group_by": {
      "timestamp": {
        "date_histogram": {
          "field": "timestamp",
          "fixed_interval": "1h"
        }
      }
    },
    "aggregations": {
      "bytes.max": {"max": {"field": "bytes"}},
      "top": {
        "top_metrics": {
          "metrics": [
            {"field": "clientip"},
            {"field": "geo.src"}
          ],
          "sort": {
            "bytes": "desc"
          }
        }
      }
    }
  }
}
```

## 按客户 ID 获取客户姓名和邮箱

使用 eCommerce 示例数据，按 `customer_id` 分组，用 `top_metrics` 按 `order_date` 降序返回 `email`、`customer_first_name.keyword` 和 `customer_last_name.keyword`：

```http
POST _transform/_preview
{
  "source": {"index": "kibana_sample_data_ecommerce"},
  "pivot": {
    "group_by": {
      "customer_id": {"terms": {"field": "customer_id"}}
    },
    "aggregations": {
      "last": {
        "top_metrics": {
          "metrics": [
            {"field": "email"},
            {"field": "customer_first_name.keyword"},
            {"field": "customer_last_name.keyword"}
          ],
          "sort": {
            "order_date": "desc"
          }
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-examples.html)
