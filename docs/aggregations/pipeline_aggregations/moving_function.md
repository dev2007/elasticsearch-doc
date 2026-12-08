# 移动函数聚合（Moving function aggregation）

给定一组有序数据，`moving_fn` 管道聚合会滑动一个窗口，并在每个数据窗口上执行用户指定的自定义脚本。为方便使用，Elastic 预定义了若干常见函数，例如 min、max、moving averages 等。

独立形式示例：

```json
{
  "moving_fn": {
    "buckets_path": "the_sum",
    "window": 10,
    "script": "MovingFunctions.min(values)"
  }
}
```

## 参数

- `buckets_path`

  （必需，字符串）指标值的路径。

- `window`

  （必需，整数）在 histogram 上滑动的窗口大小。

- `script`

  （必需）每个数据窗口执行的脚本。

- `gap_policy`

  （可选，字符串）数据中存在空缺时使用的策略，默认 `skip`。

- `shift`

  （可选，整数）窗口位置的偏移量，默认 `0`。

### shift 参数说明

默认情况下，`shift = 0`，提供给计算的是**当前 bucket 之前的最后 `n` 个值**，不包括当前 bucket。

- `shift = 1`：将当前 bucket 包含在窗口中。
- `shift = window / 2`：中心对齐，即当前 bucket 前后各有约 `n / 2` 个值。
- `shift = window`：右对齐，即使用当前 bucket 之后的 `n` 个值。

如果窗口任一侧超出数据序列边界，窗口会收缩，只包含可用值。

## 基本用法

`moving_fn` 聚合必须嵌入在 `histogram` 或 `date_histogram` 聚合中。可先定义 histogram / date_histogram，再在其中定义数值指标（例如 `sum`），最后将 `moving_fn` 作为同类子聚合嵌入，并通过 `buckets_path` 指向该指标。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movfn": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.unweightedAvg(values)"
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
  "took": 11,
  "timed_out": false,
  "_shards": ...,
  "hits": ...,
  "aggregations": {
    "my_date_histo": {
      "buckets": [
        {
          "key_as_string": "2015/01/01 00:00:00",
          "key": 1420070400000,
          "doc_count": 3,
          "the_sum": {
            "value": 550.0
          },
          "the_movfn": {
            "value": null
          }
        },
        {
          "key_as_string": "2015/02/01 00:00:00",
          "key": 1422748800000,
          "doc_count": 2,
          "the_sum": {
            "value": 60.0
          },
          "the_movfn": {
            "value": 550.0
          }
        },
        {
          "key_as_string": "2015/03/01 00:00:00",
          "key": 1425168000000,
          "doc_count": 2,
          "the_sum": {
            "value": 375.0
          },
          "the_movfn": {
            "value": 305.0
          }
        }
      ]
    }
  }
}
```

## 自定义脚本

`moving_fn` 允许指定任意脚本来定义自定义逻辑。脚本在每次收集到新的数据窗口时调用。

- 窗口中的值通过 `values` 变量传入。
- 脚本必须返回一个 `double`。
- 不允许返回 `null`。
- 允许返回 `NaN` 和 `+/- Inf`。

示例：返回窗口中的第一个值；如果没有值则返回 `Double.NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "return values.length > 0 ? values[0] : Double.NaN"
          }
        }
      }
    }
  }
}
```

## 内置函数

内置函数位于 `MovingFunctions` 命名空间中，例如 `MovingFunctions.max()`。可用函数：

- `max()`
- `min()`
- `sum()`
- `stdDev()`
- `unweightedAvg()`
- `linearWeightedAvg()`
- `ewma()`
- `holt()`
- `holtWinters()`

### max

返回窗口中的最大值。`null` 与 `NaN` 会被忽略；只基于真实值计算。若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_moving_max": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.max(values)"
          }
        }
      }
    }
  }
}
```

### min

返回窗口中的最小值。`null` 与 `NaN` 会被忽略；只基于真实值计算。若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_moving_min": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.min(values)"
          }
        }
      }
    }
  }
}
```

### sum

返回窗口中值的总和。`null` 与 `NaN` 会被忽略；只基于真实值计算。若窗口为空，或所有值都是 `null` / `NaN`，返回 `0.0`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_moving_sum": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.sum(values)"
          }
        }
      }
    }
  }
}
```

### stdDev

接受一组值和平均值，返回窗口内值的标准差。`null` 与 `NaN` 会被忽略；只基于真实值计算。若窗口为空，或所有值都是 `null` / `NaN`，返回 `0.0`。

`avg` 参数必须提供，因为窗口可以使用不同的平均值计算方式，例如简单平均、线性加权平均等。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_moving_sum": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.stdDev(values, MovingFunctions.unweightedAvg(values))"
          }
        }
      }
    }
  }
}
```

### unweightedAvg

计算窗口中所有值的总和再除以窗口大小，即简单算术平均。

- 不进行时间相关加权。
- 简单移动平均会相对真实数据产生“滞后”。
- `null` 与 `NaN` 会被忽略。
- 平均值只基于非 `null`、非 `NaN` 的值数量计算。
- 若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.unweightedAvg(values)"
          }
        }
      }
    }
  }
}
```

### linearWeightedAvg

对窗口中的数据点赋予线性权重：窗口开头较早的数据点贡献较小，较新的数据点贡献更大。线性加权可以减少相对于数据均值的滞后。

若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.linearWeightedAvg(values)"
          }
        }
      }
    }
  }
}
```

### ewma

`ewma`，即 single-exponential，与线性加权平均类似，但较早的数据点是以指数方式降低重要性，而不是线性方式。

参数：

- `alpha`：指数衰减速度。
  - 较小值：衰减慢，平滑更强，使用窗口中更大范围的数据。
  - 较大值：衰减快，较旧值影响更小，更贴近数据变化但平滑较弱。

`null` 与 `NaN` 会被忽略；只基于非 `null`、非 `NaN` 值计算。若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.ewma(values, 0.3)"
          }
        }
      }
    }
  }
}
```

### holt

`holt`，即 double exponential，在单指数平滑基础上加入第二个指数项，用于跟踪数据趋势。适用于具有线性趋势的数据。

内部计算两个值：

- `level`：类似 `ewma` 的指数加权视图。
- `trend`：平滑后数据的斜率或趋势，也是指数加权的。

参数：

- `alpha`：level decay value。
- `beta`：trend decay value。

实践中：

- `alpha` 行为类似 `ewma` 中的 alpha：小值更平滑、滞后更大；大值更贴近数据、滞后更小。
- `beta` 较小时强调长期趋势，较大时强调短期趋势。

`null` 与 `NaN` 会被忽略；若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "MovingFunctions.holt(values, 0.3, 0.1)"
          }
        }
      }
    }
  }
}
```

### holtWinters

`holtWinters`，即 triple exponential，在 Holt 双指数平滑基础上加入第三个指数项，用于跟踪季节性。

它基于三个组件平滑数据：`level`、`trend`、`seasonality`。level 与 trend 的计算与 `holt` 相同，季节性计算查看当前点和一个周期之前点之间的差异。

参数：

- `alpha`：level decay value
- `beta`：trend decay value
- `gamma`：seasonality decay value
- `period`：数据的周期性
- `multiplicative`：是否使用 multiplicative Holt-Winters，`false` 表示 additive

`null` 与 `NaN` 会被忽略；若窗口为空，或所有值都是 `null` / `NaN`，返回 `NaN`。

```bash
POST /_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1M"
      },
      "aggs": {
        "the_sum": {
          "sum": {
            "field": "price"
          }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 10,
            "script": "if (values.length > 5*2) {MovingFunctions.holtWinters(values, 0.3, 0.1, 0.1, 5, false)}"
          }
        }
      }
    }
  }
}
```

Holt-Winters 限制：

- 需要手动指定数据的 `period`，例如每 7 天有周期趋势则 `period = 7`，每月趋势可设 `period = 30`；当前没有周期性自动检测。
- Holt-Winters 需要两个周期的数据来 bootstrap 算法，`window` 必须至少是 `period` 的两倍，否则会抛出异常。
- Holt-Winters 不会对前 `2 * period` 个桶输出结果，因为当前算法不执行 backcast。示例脚本中的 `if (values.length > 5*2)` 用于确保已有两个周期的数据后再调用。
- Multiplicative Holt-Winters 会用季节值除以每个数据点，如果数据为零或存在空缺，可能导致除以零。为避免该问题，`mult` Holt-Winters 会给所有值增加一个非常小的 padding：`1*10^-10`。如果数据非零，或者希望在遇到零时看到 `NaN`，可通过 `pad: false` 禁用该行为。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-pipeline-movfn-aggregation.html)
