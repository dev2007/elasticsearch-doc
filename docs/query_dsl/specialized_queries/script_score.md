# Script score 查询（Script score query）

`script_score` 查询使用[脚本](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting.html)为返回的文档提供自定义评分。

例如，当评分函数开销很大，而你只需要为一组经过过滤的文档计算评分时，`script_score` 查询就非常有用。

## 示例

下面的 `script_score` 查询为返回的每个文档赋予一个等于 `my-int` 字段值除以 `10` 的评分。

```bash
GET /_search
{
  "query": {
    "script_score": {
      "query": {
        "match": { "message": "elasticsearch" }
      },
      "script": {
        "source": "doc['my-int'].value / 10 "
      }
    }
  }
}
```

## `script_score` 的顶层参数

- `query`

  （必需，查询对象）用于返回文档的查询。

- `script`

  （必需，脚本对象）用于计算 `query` 返回文档评分的脚本。

- `min_score`

  （可选，浮点数）评分低于该浮点数的文档将被排除在搜索结果之外。

- `boost`

  （可选，浮点数）脚本生成的文档评分会乘以 `boost` 得到最终评分，默认为 `1.0`。

:::warning 警告
`script_score` 查询的最终相关性评分不能为负数。为支持某些搜索优化，Lucene 要求评分必须为正数或 `0`。
:::

## 在脚本中使用相关性评分

在脚本中可以访问 `_score` 变量，它代表文档当前的相关性评分。

## 在脚本中使用词项统计信息

在脚本中可以访问 `_termStats` 变量，它提供有关 `script_score` 查询子查询所用词项的统计信息。

## 预定义函数

可以在脚本中使用任何可用的 [painless 函数](https://www.elastic.co/guide/en/elasticsearch/painless/8.18/painless-contexts.html)，也可以使用以下预定义函数来自定义评分：

- 饱和函数（Saturation）
- Sigmoid 函数
- 随机评分函数
- 数值字段的衰减函数
- 地理字段的衰减函数
- 日期字段的衰减函数
- 向量字段的函数

建议优先使用这些预定义函数，而不是自己编写实现，因为它们利用了 Elasticsearch 内部机制的高效性。

### 饱和函数

```text
saturation(value,k) = value/(k + value)
```

```json
"script": { "source": "saturation(doc['my-int'].value, 1)" }
```

### Sigmoid 函数

```text
sigmoid(value, k, a) = value^a/ (k^a + value^a)
```

```json
"script": { "source": "sigmoid(doc['my-int'].value, 2, 1)" }
```

### 随机评分函数

`random_score` 函数生成从 0 到（但不包括）1 之间均匀分布的评分。

`randomScore` 函数的语法为 `randomScore(<seed>, <fieldName>)`，其中 `seed` 是必需的整数参数，`fieldName` 是可选的字符串参数。

```json
"script": { "source": "randomScore(100, '_seq_no')" }
```

如果省略 `fieldName` 参数，则使用 Lucene 内部文档 id 作为随机性来源。这非常高效，但不幸的是不可复现，因为文档可能因合并而被重新编号。

```json
"script": { "source": "randomScore(100)" }
```

同一分片内且该字段值相同的文档会得到相同的评分，因此通常希望使用一个在分片内对所有文档都唯一的字段。较好的默认选择是 `_seq_no` 字段，其唯一缺点是：文档更新时 `_seq_no` 的值也会随之更新，评分因此发生变化。

### 数值字段的衰减函数

```text
double decayNumericLinear(double origin, double scale, double offset, double decay, double docValue)
```

```text
double decayNumericExp(double origin, double scale, double offset, double decay, double docValue)
```

```text
double decayNumericGauss(double origin, double scale, double offset, double decay, double docValue)
```

```json
"script": {
  "source": "decayNumericLinear(params.origin, params.scale, params.offset, params.decay, doc['dval'].value)",
  "params": { "origin": 20, "scale": 10, "decay": 0.5, "offset": 0 }
}
```

使用 `params` 可以让脚本即使参数变化也只需编译一次。

### 地理字段的衰减函数

```text
double decayGeoLinear(String originStr, String scaleStr, String offsetStr, double decay, GeoPoint docValue)
```

```text
double decayGeoExp(String originStr, String scaleStr, String offsetStr, double decay, GeoPoint docValue)
```

```text
double decayGeoGauss(String originStr, String scaleStr, String offsetStr, double decay, GeoPoint docValue)
```

```json
"script": {
  "source": "decayGeoExp(params.origin, params.scale, params.offset, params.decay, doc['location'].value)",
  "params": { "origin": "40, -70.12", "scale": "200km", "offset": "0km", "decay": 0.2 }
}
```

### 日期字段的衰减函数

```text
double decayDateLinear(String originStr, String scaleStr, String offsetStr, double decay, JodaCompatibleZonedDateTime docValueDate)
```

```text
double decayDateExp(String originStr, String scaleStr, String offsetStr, double decay, JodaCompatibleZonedDateTime docValueDate)
```

```text
double decayDateGauss(String originStr, String scaleStr, String offsetStr, double decay, JodaCompatibleZonedDateTime docValueDate)
```

```json
"script": {
  "source": "decayDateGauss(params.origin, params.scale, params.offset, params.decay, doc['date'].value)",
  "params": { "origin": "2008-01-01T01:00:00Z", "scale": "1h", "offset": "0", "decay": 0.5 }
}
```

日期衰减函数只支持默认格式和默认时区的日期，也不支持使用 `now` 进行计算。

## 允许执行开销大的查询

如果 `search.allow_expensive_queries` 设为 `false`，script score 查询将不会执行。

## 更快的替代方案

`script_score` 查询会为每个匹配的文档（命中项）计算评分。有更快的替代查询类型可以高效跳过不具备竞争力的命中：

- 如果要基于某些静态字段提升文档，使用 [rank_feature](./rank_feature) 查询。
- 如果要提升更接近某个日期或地理点的文档，使用 [distance_feature](./distance_feature) 查询。

## 从 function score 查询迁移

由于 `script_score` 查询更简单，官方建议用它替代 `function_score` 查询。

可以用 `script_score` 查询实现 `function_score` 查询的以下函数：

- `script_score`
- `weight`
- `random_score`
- `field_value_factor`
- `decay` 函数

### `script_score`

Function score 查询中 `script_score` 里写的内容可以直接复制到 Script score 查询中，无需修改。

### `weight`

`weight` 函数可以用下面的脚本在 Script score 查询中实现：

```json
"script": { "source": "params.weight * _score", "params": { "weight": 2 } }
```

### `random_score`

使用随机评分函数章节中描述的 `randomScore` 函数。

### `field_value_factor`

`field_value_factor` 函数可以很容易地用脚本实现：

```json
"script": {
  "source": "Math.log10(doc['field'].value * params.factor)",
  "params": { "factor": 5 }
}
```

要检查文档是否缺少某个值，可以用 `doc['field'].size() == 0`。例如，下面的脚本在文档没有 `field` 字段时使用值 `1`：

```json
"script": {
  "source": "Math.log10((doc['field'].size() == 0 ? 1 : doc['field'].value()) * params.factor)",
  "params": { "factor": 5 }
}
```

下表列出了 `field_value_factor` 的修饰符如何用脚本实现：

| 修饰符 | Script score 中的实现 |
|:--|:--|
| `none` | - |
| `log` | `Math.log10(doc['f'].value)` |
| `log1p` | `Math.log10(doc['f'].value + 1)` |
| `log2p` | `Math.log10(doc['f'].value + 2)` |
| `ln` | `Math.log(doc['f'].value)` |
| `ln1p` | `Math.log(doc['f'].value + 1)` |
| `ln2p` | `Math.log(doc['f'].value + 2)` |
| `square` | `Math.pow(doc['f'].value, 2)` |
| `sqrt` | `Math.sqrt(doc['f'].value)` |
| `reciprocal` | `1.0 / doc['f'].value` |

### `decay` 函数

`script_score` 查询提供了等价的衰减函数，可在脚本中直接使用。

## 向量字段的函数

向量函数计算时会线性扫描所有匹配的文档，因此查询时间会随匹配文档数量线性增长。建议使用 `query` 参数限制匹配文档的数量。

可用的向量函数和向量访问方法如下：

1. `cosineSimilarity`：计算余弦相似度。
2. `dotProduct`：计算点积。
3. `l1norm`：计算 L1 距离（曼哈顿距离）。
4. `hamming`：计算汉明距离。
5. `l2norm`：计算 L2 距离（欧几里得距离）。
6. `doc[<field>].vectorValue`：以浮点数数组形式返回向量的值。
7. `doc[<field>].magnitude`：返回向量的模。

`bit` 向量不支持 `cosineSimilarity` 函数。

访问密集向量的推荐方式是使用 `cosineSimilarity`、`dotProduct`、`l1norm` 或 `l2norm` 函数。但请注意，每个脚本中这些函数只应调用一次。例如，不要在循环中用这些函数计算文档向量与多个其他向量之间的相似度。如果需要这种功能，应通过直接访问向量值自行实现这些函数。

创建一个带 `dense_vector` 映射的索引，并写入几个文档：

```bash
PUT /my-index-000001
{
  "mappings": {
    "properties": {
      "my_dense_vector": {
        "type": "dense_vector",
        "index": false,
        "dims": 3
      },
      "my_byte_dense_vector": {
        "type": "dense_vector",
        "index": false,
        "dims": 3,
        "element_type": "byte"
      },
      "status": {
        "type": "keyword"
      }
    }
  }
}
```

```bash
PUT /my-index-000001/_doc/1
{
  "my_dense_vector": [0.5, 10, 6],
  "my_byte_dense_vector": [0, 10, 6],
  "status": "published"
}
```

```bash
PUT /my-index-000001/_doc/2
{
  "my_dense_vector": [-0.5, 10, 10],
  "my_byte_dense_vector": [0, 10, 10],
  "status": "published"
}
```

```bash
POST /my-index-000001/_refresh
```

### 余弦相似度

`cosineSimilarity` 函数计算给定查询向量与文档向量之间的余弦相似度。

```bash
GET /my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "bool": {
          "filter": {
            "term": { "status": "published" }
          }
        }
      },
      "script": {
        "source": "cosineSimilarity(params.query_vector, 'my_dense_vector') + 1.0",
        "params": {
          "query_vector": [4, 3.4, -0.2]
        }
      }
    }
  }
}
```

示例说明：

- 提供过滤器可限制对其计算脚本评分的文档数量。
- 脚本在余弦相似度上加 `1.0`，防止评分为负数。
- 要利用脚本优化，应把查询向量作为脚本参数提供。
- 如果文档的密集向量字段与查询向量的维数不同，将抛出错误。

### 点积

`dotProduct` 函数计算给定查询向量与文档向量之间的点积。

```bash
GET /my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "bool": {
          "filter": {
            "term": { "status": "published" }
          }
        }
      },
      "script": {
        "source": """
          double value = dotProduct(params.query_vector, 'my_dense_vector');
          return sigmoid(1, Math.E, -value);
        """,
        "params": {
          "query_vector": [4, 3.4, -0.2]
        }
      }
    }
  }
}
```

使用标准的 sigmoid 函数可防止评分为负。

### L1 距离（曼哈顿距离）

`l1norm` 函数计算给定查询向量与文档向量之间的 L1 距离（曼哈顿距离）。

```bash
GET /my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "bool": {
          "filter": {
            "term": { "status": "published" }
          }
        }
      },
      "script": {
        "source": "1 / (1 + l1norm(params.queryVector, 'my_dense_vector'))",
        "params": {
          "queryVector": [4, 3.4, -0.2]
        }
      }
    }
  }
}
```

与表示相似度的 `cosineSimilarity` 不同，这里的 `l1norm` 和下面的 `l2norm` 表示的是距离或差异，也就是说向量越相似，这两个函数产生的评分越低。由于需要相似向量获得更高评分，代码中对 `l1norm` 和 `l2norm` 的输出做了倒置。另外，为避免文档向量与查询向量完全一致时除数为 0，在分母中加了 `1`。

### 汉明距离

`hamming` 函数计算给定查询向量与文档向量之间的汉明距离，仅适用于 byte 和 bit 向量。

```bash
GET /my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "bool": {
          "filter": {
            "term": { "status": "published" }
          }
        }
      },
      "script": {
        "source": "(24 - hamming(params.queryVector, 'my_byte_dense_vector')) / 24",
        "params": {
          "queryVector": [4, 3, 0]
        }
      }
    }
  }
}
```

计算汉明距离后按位数归一化，可得到 0 到 1 之间的评分。

### L2 距离（欧几里得距离）

`l2norm` 函数计算给定查询向量与文档向量之间的 L2 距离（欧几里得距离）。

```bash
GET /my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "bool": {
          "filter": {
            "term": { "status": "published" }
          }
        }
      },
      "script": {
        "source": "1 / (1 + l2norm(params.queryVector, 'my_dense_vector'))",
        "params": {
          "queryVector": [4, 3.4, -0.2]
        }
      }
    }
  }
}
```

### 检查缺失值

如果文档在要执行向量函数的向量字段上没有值，将抛出错误。

可以用 `doc['my_vector'].size() == 0` 检查文档在 `my_vector` 字段上是否有值。完整脚本可以写成：

```json
"source": "doc['my_vector'].size() == 0 ? 0 : cosineSimilarity(params.queryVector, 'my_vector')"
```

### 直接访问向量

可以通过以下函数直接访问向量值：

- `doc[<field>].vectorValue`：以浮点数数组形式返回向量的值。

  对于 `bit` 向量，返回的是 `float[]`，其中每个元素代表 8 个比特位。

- `doc[<field>].magnitude`：以浮点数形式返回向量的模（7.5 之前版本创建的向量不存储模，因此每次调用都会重新计算）。

  对于 `bit` 向量，该值就是所有值为 `1` 的比特位之和的平方根。

下面的脚本用这两个函数实现了余弦相似度：

```bash
GET /my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "bool": {
          "filter": {
            "term": { "status": "published" }
          }
        }
      },
      "script": {
        "source": """
          float[] v = doc['my_dense_vector'].vectorValue;
          float vm = doc['my_dense_vector'].magnitude;
          float dotProduct = 0;
          for (int i = 0; i < v.length; i++) {
            dotProduct += v[i] * params.queryVector[i];
          }
          return dotProduct / (vm * (float) params.queryVectorMag);
        """,
        "params": {
          "queryVector": [4, 3.4, -0.2],
          "queryVectorMag": 5.25357
        }
      }
    }
  }
}
```

### Bit 向量与向量函数

使用 `bit` 向量时，并非所有向量函数都可用。支持的函数有：

- `hamming`：计算汉明距离，即两个向量按位异或之和。
- `l1norm`：计算 L1 距离，也就是 `hamming` 距离。
- `l2norm`：计算 L2 距离，即 `hamming` 距离的平方根。
- `dotProduct`：计算点积。比较两个 `bit` 向量时，是两个向量按位与之和。如果提供的是具有 `dims` 个元素的 `float[]` 或 `byte[]` 作为查询向量，则 `dotProduct` 是使用存储的 `bit` 向量作为掩码对浮点值求和。

把 `floats` 和 `bytes` 与 `bit` 向量比较时，`bit` 向量按大端序作为掩码处理。例如，`bit` 向量为 `10100001`（即单字节值 `161`），与数组 `[1, 2, 3, 4, 5, 6, 7, 8]` 比较，`dotProduct` 为 `1 + 3 + 8 = 16`。

下面是使用 bit 向量计算点积的示例：

```bash
PUT /my-index-bit-vectors
{
  "mappings": {
    "properties": {
      "my_dense_vector": {
        "type": "dense_vector",
        "index": false,
        "element_type": "bit",
        "dims": 40
      }
    }
  }
}
```

```bash
PUT /my-index-bit-vectors/_doc/1
{
  "my_dense_vector": [8, 5, -15, 1, -7]
}
```

```bash
PUT /my-index-bit-vectors/_doc/2
{
  "my_dense_vector": [-1, 115, -3, 4, -128]
}
```

```bash
PUT /my-index-bit-vectors/_doc/3
{
  "my_dense_vector": [2, 18, -5, 0, -124]
}
```

```bash
POST /my-index-bit-vectors/_refresh
```

示例说明：

- `dims` 是 bit 向量的维数或位数。
- 该向量表示 5 个字节，即 `5 * 8 = 40` 位，与配置的维数一致。

```bash
GET /my-index-bit-vectors/_search
{
  "query": {
    "script_score": {
      "query": { "match_all": {} },
      "script": {
        "source": "dotProduct(params.query_vector, 'my_dense_vector')",
        "params": {
          "query_vector": [8, 5, -15, 1, -7]
        }
      }
    }
  }
}
```

该向量是 40 位，因此会与存储的向量执行按位 `&` 运算。

```bash
GET /my-index-bit-vectors/_search
{
  "query": {
    "script_score": {
      "query": { "match_all": {} },
      "script": {
        "source": "dotProduct(params.query_vector, 'my_dense_vector')",
        "params": {
          "query_vector": [0.23, 1.45, 3.67, 4.89, -0.56, 2.34, 3.21, 1.78, -2.45, 0.98, -0.12, 3.45, 4.56, 2.78, 1.23, 0.67, 3.89, 4.12, -2.34, 1.56, 0.78, 3.21, 4.12, 2.45, -1.67, 0.34, -3.45, 4.56, -2.78, 1.23, -0.67, 3.89, -4.34, 2.12, -1.56, 0.78, -3.21, 4.45, 2.12, 1.67]
        }
      }
    }
  }
}
```

该向量是 40 个独立维度，因此会使用存储的 `bit` 向量作为掩码对浮点值求和。

目前 `bit` 向量不支持 `cosineSimilarity` 函数。

## Explain 请求

使用 [explain 请求](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-explain.html) 可以查看评分各部分的解释。`script_score` 查询可以通过设置 `explanation` 参数添加自己的解释：

```bash
GET /my-index-000001/_explain/0
{
  "query": {
    "script_score": {
      "query": {
        "match": { "message": "elasticsearch" }
      },
      "script": {
        "source": """
          long count = doc['count'].value;
          double normalizedCount = count / 10;
          if (explanation != null) {
            explanation.set('normalized count = count / 10 = ' + count + ' / 10 = ' + normalizedCount);
          }
          return normalizedCount;
        """
      }
    }
  }
}
```

在普通的 `_search` 请求中 `explanation` 为 `null`，因此做条件判断是最佳实践。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-script-score-query.html)
