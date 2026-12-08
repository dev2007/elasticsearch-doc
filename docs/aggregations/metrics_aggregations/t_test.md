# t 检验聚合（T-test aggregation）

`t_test` 指标聚合会对从聚合文档中提取的数值执行统计假设检验。在该检验中，原假设成立时，检验统计量服从 Student’s t 分布。

实际用途：判断两个总体均值之间的差异是否具有统计显著性，而不是偶然产生的。

## 语法

孤立形式如下：

```json
{
  "t_test": {
    "a": "value_before",
    "b": "value_after",
    "type": "paired"
  }
}
```

假设记录了节点升级前后的启动时间，可以用 t-test 判断升级是否对节点启动时间产生了有意义的影响。

## 示例 1：配对 t-test

```bash
GET node_upgrade/_search
{
  "size": 0,
  "aggs": {
    "startup_time_ttest": {
      "t_test": {
        "a": {
          "field": "startup_time_before"
        },
        "b": {
          "field": "startup_time_after"
        },
        "type": "paired"
      }
    }
  }
}
```

- `startup_time_before` 和 `startup_time_after` 必须是数值字段。
- 因为数据来自同一批节点，所以使用 `paired`，即配对 t-test。

响应节选：

```json
{
  ...
  "aggregations": {
    "startup_time_ttest": {
      "value": 0.1914368843365979
    }
  }
}
```

`value` 是 p-value，即概率值：在原假设正确（总体均值没有差异）的前提下，得到至少与当前聚合结果一样极端的结果的概率。p-value 越小，原假设越可能不正确，总体均值越可能确实不同。

## T-test 类型

`t_test` 聚合支持配对和未配对的两样本 t-test。测试类型通过 `type` 参数指定：

| `type` 取值 | 含义 |
|:--|:--|
| `paired` | 执行配对 t-test |
| `homoscedastic` | 执行双样本等方差 t-test |
| `heteroscedastic` | 执行双样本不等方差 t-test，这是默认值 |

## 示例 2：使用过滤器执行未配对 t-test

如果想比较升级前启动时间在两组不同节点之间的差异，可以对同一个字段 `startup_time_before` 使用不同过滤器：

```bash
GET node_upgrade/_search
{
  "size": 0,
  "aggs": {
    "startup_time_ttest": {
      "t_test": {
        "a": {
          "field": "startup_time_before",
          "filter": {
            "term": {
              "group": "A"
            }
          }
        },
        "b": {
          "field": "startup_time_before",
          "filter": {
            "term": {
              "group": "B"
            }
          }
        },
        "type": "heteroscedastic"
      }
    }
  }
}
```

- 任何能够区分两组的 query 都可以作为过滤器。
- 这里 `a` 和 `b` 使用同一个字段，通过不同 filters 区分两组。
- 因为数据来自不同节点，不能使用 paired t-test。

响应节选：

```json
{
  ...
  "aggregations": {
    "startup_time_ttest": {
      "value": 0.2981858007281437
    }
  }
}
```

两个总体不必位于同一个索引中。如果数据集位于不同索引，可以对 `_index` 字段使用 term filter 来选择不同总体。

## 脚本 / 运行时字段

如果需要在不是现成字段的值上运行 `t_test`，应使用运行时字段。例如，将升级前加载时间减去一个调整值：

```bash
GET node_upgrade/_search
{
  "size": 0,
  "runtime_mappings": {
    "startup_time_before.adjusted": {
      "type": "long",
      "script": {
        "source": "emit(doc['startup_time_before'].value - params.adjustment)",
        "params": {
          "adjustment": 10
        }
      }
    }
  },
  "aggs": {
    "startup_time_ttest": {
      "t_test": {
        "a": {
          "field": "startup_time_before.adjusted"
        },
        "b": {
          "field": "startup_time_after"
        },
        "type": "paired"
      }
    }
  }
}
```

## 返回值

`t_test` 聚合返回测试结果的 p-value：

```json
{
  "aggregations": {
    "<聚合名称>": {
      "value": "<p-value>"
    }
  }
}
```

- `value` 是 p-value，表示在原假设正确的前提下，得到当前结果或更极端结果的概率。
- p-value 越小，越倾向于认为总体均值存在显著差异。

## 参数

- `a`

  （必需，对象）第一组样本配置。可包含 `field`（数值字段名）和可选的 `filter`（用于筛选样本组的查询）。

- `b`

  （必需，对象）第二组样本配置，结构与 `a` 类似。

- `a.field` / `b.field`

  （必需，字符串）用于提取样本值的数值字段名，也可以使用运行时字段。

- `a.filter` / `b.filter`

  （可选，查询对象）用于从记录中筛选不同样本组的查询过滤器。任意能够区分两组的 query 都可使用。

- `type`

  （可选，字符串）指定 t-test 类型，取值为 `paired`、`homoscedastic`、`heteroscedastic`，默认 `heteroscedastic`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-metrics-ttest-aggregation.html)
