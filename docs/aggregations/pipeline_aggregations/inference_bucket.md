# 推理桶聚合（Inference bucket aggregation）

`inference bucket` 聚合是一个父级管道聚合，用于加载预训练模型，并对父级桶聚合收集到的结果字段执行推理。

要使用 `inference bucket` 聚合，需要具备与使用 **get trained models API** 相同的安全权限。

## 语法

```json
{
  "inference": {
    "model_id": "a_model_for_inference",
    "inference_config": {
      "regression_config": {
        "num_top_feature_importance_values": 2
      }
    },
    "buckets_path": {
      "avg_cost": "avg_agg",
      "max_cost": "max_agg"
    }
  }
}
```

- `model_id`：训练模型的唯一标识符或别名。
- `inference_config`：可选配置，用于覆盖模型的默认设置。
- `buckets_path`：将 `avg_agg` 的值映射到模型输入字段 `avg_cost`。

## 参数

- `model_id`

  （必需，字符串）训练模型的 ID 或别名。

- `inference_config`

  （可选，对象）包含推理类型及其选项，支持 `regression`（回归）和 `classification`（分类）两种类型。

- `buckets_path`

  （必需，对象）定义输入聚合的路径，并将聚合名称映射到模型期望的字段名称。

### inference_config 配置选项

`inference_config` 通常不需要设置，因为预训练模型自带合理默认值。

回归模型配置：

| 参数 | 类型 | 描述 | 默认值 |
|:--|:--|:--|:--|
| `num_top_feature_importance_values` | integer | 每个文档返回的最大特征重要性值数量 | `0`，表示不计算特征重要性 |

分类模型配置：

| 参数 | 类型 | 描述 | 默认值 |
|:--|:--|:--|:--|
| `num_top_classes` | integer | 返回的顶级类别预测数量 | `0` |
| `num_top_feature_importance_values` | integer | 每个文档返回的最大特征重要性值数量 | `0` |
| `prediction_field_type` | string | 写入预测字段的类型，有效值为 `string`、`number`、`boolean`。提供 `boolean` 时，`1.0` 转为 `true`，`0.0` 转为 `false` | — |

## 示例

以下示例按 `client_ip` 聚合 Web 日志，并通过指标聚合和桶子聚合提取多个特征，作为推理聚合的输入。该推理聚合配置了一个用于识别可疑客户端 IP 的训练模型。

```bash
GET kibana_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "client_ip": {
      "composite": {
        "sources": [
          {
            "client_ip": {
              "terms": {
                "field": "clientip"
              }
            }
          }
        ]
      },
      "aggs": {
        "url_dc": {
          "cardinality": {
            "field": "url.keyword"
          }
        },
        "bytes_sum": {
          "sum": {
            "field": "bytes"
          }
        },
        "geo_src_dc": {
          "cardinality": {
            "field": "geo.src"
          }
        },
        "geo_dest_dc": {
          "cardinality": {
            "field": "geo.dest"
          }
        },
        "responses_total": {
          "value_count": {
            "field": "timestamp"
          }
        },
        "success": {
          "filter": {
            "term": {
              "response": "200"
            }
          }
        },
        "error404": {
          "filter": {
            "term": {
              "response": "404"
            }
          }
        },
        "error503": {
          "filter": {
            "term": {
              "response": "503"
            }
          }
        },
        "malicious_client_ip": {
          "inference": {
            "model_id": "malicious_clients_model",
            "buckets_path": {
              "response_count": "responses_total",
              "url_dc": "url_dc",
              "bytes_sum": "bytes_sum",
              "geo_src_dc": "geo_src_dc",
              "geo_dest_dc": "geo_dest_dc",
              "success": "success._count",
              "error404": "error404._count",
              "error503": "error503._count"
            }
          }
        }
      }
    }
  }
}
```

- `client_ip`：composite 桶聚合，按 `client_ip` 聚合数据。
- `aggs`：一组指标聚合和桶子聚合。
- `malicious_client_ip`：推理桶聚合，指定训练模型，并将聚合名称映射到模型输入字段。

## 限制

- 该聚合是父级管道聚合，对父级桶聚合收集到的字段执行推理。
- 必须指定 `model_id` 和 `buckets_path`。
- 使用该聚合需要具备与 get trained models API 相同的安全权限。
- 支持的推理模型类型为 `regression` 和 `classification`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-inference-bucket-aggregation.html)
