# Painless execute API（Painless 执行 API）

> **技术预览**：此功能处于技术预览阶段，未来版本可能会更改或移除。Elastic 会尽力修复问题，但技术预览中的功能不受官方 GA 功能的支持 SLA 约束。

Painless 执行 API 运行一个脚本并返回结果。

使用此 API 构建和测试脚本，例如为运行时字段定义脚本时。此 API 几乎不需要依赖项，如果你没有向集群写入文档所需的权限，它尤其有用。

该 API 使用多个上下文（context），控制脚本的执行方式、运行时可用的变量以及返回类型。

每个上下文都需要一个脚本，其他参数取决于脚本使用的上下文。

## 请求

```text
POST /_scripts/painless/_execute
```

## 请求体

### `script`（必需，对象）

要执行的 Painless 脚本。

`script` 的属性：

- **`emit`**（必需）— 接受脚本求值的值。脚本可以多次调用 `emit` 方法以发出多个值。
  - `emit` 方法仅适用于运行时字段上下文中的脚本。
  - `emit` 方法不接受 null 值。如果引用的字段没有值，不要调用此方法。

`emit` 的签名（取决于字段类型）：

| 字段类型 | 签名 |
|---|---|
| boolean | `emit(boolean)` |
| date | `emit(long)` |
| double | `emit(double)` |
| geo_point | `emit(double lat, double lon)` |
| ip | `emit(String)` |
| long | `emit(long)` |
| keyword | `emit(String)` |

### `context`（可选，字符串）

脚本应运行的上下文。未指定时默认 `painless_test`。

- `painless_test` — 未指定其他上下文时的默认上下文。参见测试上下文。
- `filter` — 把脚本当作在 script 查询中运行。参见过滤上下文。
- `score` — 把脚本当作在 `function_score` 查询的 `script_score` 函数中运行。参见评分上下文。

**字段上下文**（字段上下文中结果的排序不作保证）：

- `boolean_field` — 布尔字段上下文，脚本返回 true 或 false。
- `date_field` — 日期字段上下文，`emit` 接受 long 值，脚本返回排序后的日期列表。
- `double_field` — double 数值字段上下文，脚本返回排序后的 double 值列表。
- `geo_point_field` — 地理点字段上下文，`emit` 接受两个 double 参数（纬度和经度），脚本返回 GeoJSON 格式的地理点坐标对象。
- `ip_field` — ip 字段上下文，脚本返回排序后的 IP 地址列表。
- `keyword_field` — keyword 字段上下文，脚本返回排序后的字符串值列表。
- `long_field` — long 数值字段上下文，脚本返回排序后的 long 值列表。
- `composite_field` — 复合运行时字段上下文，脚本返回值映射。

### `context_setup`（必需，对象）

上下文的附加参数。除 `painless_test`（未提供 `context` 时的默认值）外，所有上下文都需要此参数。

`context_setup` 的属性：

- **`document`**（必需，字符串）— 临时在内存中索引并可从脚本访问的文档。
- **`index`**（必需，字符串）— 包含与被索引文档兼容的映射的索引。可以通过在索引前加远程集群别名来指定远程索引，例如 `remote1:my_index` 表示要在 `remote1` 集群上的 `my_index` 索引执行脚本。如果已配置到该远程集群的连接，请求会转发到 `remote1` 集群。
  - **注意**：此端点的索引表达式不接受通配符。表达式 `*:myindex` 会返回 `No such remote cluster` 错误，表达式 `logs*` 或 `remote1:logs*` 会返回 `index not found` 错误。
- **`params`**（Map，只读）— 指定作为变量传入脚本的命名参数。
- **`query`**（可选，对象）— 仅在 `score` 作为脚本上下文时适用。用于指定计算评分的查询。查询子句除了决定文档是否匹配，还会在 `_score` 元数据字段中计算相关性评分。

## 测试上下文

`painless_test` 上下文不带附加参数运行脚本。唯一可用的变量是 `params`，可用于访问用户定义的值。脚本结果总是转换为字符串。

由于默认上下文是 `painless_test`，无需指定 context 或 `context_setup`。

### 请求

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": "params.count / params.total",
    "params": {
      "count": 100.0,
      "total": 1000.0
    }
  }
}
```

### 响应

```json
{
  "result": "0.1"
}
```

## 过滤上下文

`filter` 上下文把脚本当作在 script 查询中运行。出于测试目的，必须提供一个文档，使其临时在内存中索引并可从脚本访问。更准确地说，该文档的 `_source`、存储字段和 doc values 对被测试的脚本可用。

### 请求

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": "doc['field'].value.length() <= params.max_length",
    "params": {
      "max_length": 4
    }
  },
  "context": "filter",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "field": "four"
    }
  }
}
```

### 响应

```json
{
  "result": true
}
```

## 评分上下文

`score` 上下文把脚本当作在 `function_score` 查询的 `script_score` 函数中运行。

### 请求

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": "doc['rank'].value / params.max_rank",
    "params": {
      "max_rank": 5.0
    }
  },
  "context": "score",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "rank": 4
    }
  }
}
```

### 响应

```json
{
  "result": 0.8
}
```

## 字段上下文

字段上下文把脚本当作在搜索查询的 `runtime_mappings` 部分中运行。可以用字段上下文测试不同字段类型的脚本，然后把它们用于任何支持的位置（例如运行时字段）。

根据要返回的数据类型选择字段上下文。

### boolean_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      emit(doc['release_date'].value.year < 1972);
    """
  },
  "context": "boolean_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "name": "Dune",
      "author": "Frank Herbert",
      "release_date": "1965-06-01",
      "page_count": 604
    }
  }
}
```

由于《沙丘》出版于 1965 年，结果返回 true：

```json
{
  "result": [ true ]
}
```

### date_field

以下脚本基于出版日期和作者的写作速度估算作者开始写书的日期（假设每页平均写作 8 小时，即 28800000 毫秒）：

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      String author = doc['author'].value;
      long pageTime = 28800000;
      if (author == 'Robert A. Heinlein') {
        pageTime /= 2;
      } else if (author == 'Alastair Reynolds') {
        pageTime *= 2;
      }
      emit(doc['release_date'].value.toInstant().toEpochMilli() - pageTime * doc['page_count'].value);
    """
  },
  "context": "date_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "name": "Revelation Space",
      "author": "Alastair Reynolds",
      "release_date": "2000-03-15",
      "page_count": 585
    }
  }
}
```

### double_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      if (doc['model_number'].value.equals('QVKC92Q'))
      {emit(1.7 * params._source['measures']['voltage']);}
      else{emit(params._source['measures']['voltage']);}
    """
  },
  "context": "double_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "@timestamp": 1516470094000,
      "model_number": "QVKC92Q",
      "measures": {
        "voltage": 5.6
      }
    }
  }
}
```

### geo_point_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      emit(doc['lat'].value, doc['lon'].value);
    """
  },
  "context": "geo_point_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "lat": 41.12,
      "lon": -71.34
    }
  }
}
```

> **注意**：geo_point 字段的 `emit` 函数接受两个参数，顺序为纬度在前、经度在后，但输出的 GeoJSON 格式坐标顺序为 `[ lon, lat ]`。

### ip_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      String clientip=grok('%{COMMONAPACHELOG}').extract(doc["message"].value)?.clientip;
      if (clientip != null) emit(clientip);
    """
  },
  "context": "ip_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "message": "40.135.0.0 - - [30/Apr/2020:14:30:17 -0500] \"GET /images/hm_bg.jpg HTTP/1.0\" 200 24736"
    }
  }
}
```

### keyword_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      emit(doc['@timestamp'].value.dayOfWeekEnum.getDisplayName(TextStyle.FULL, Locale.ENGLISH));
    """
  },
  "context": "keyword_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "@timestamp": "2020-04-30T14:31:43-05:00"
    }
  }
}
```

### long_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": """
      emit(doc['measures.end'].value - doc['measures.start'].value);
    """
  },
  "context": "long_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "measures": {
        "voltage": "4.0",
        "start": "400",
        "end": "8625309"
      }
    }
  }
}
```

### composite_field

```http
POST /_scripts/painless/_execute
{
  "script": {
    "source": "emit(grok(\"%{COMMONAPACHELOG}\").extract(doc[\"message\"].value));"
  },
  "context": "composite_field",
  "context_setup": {
    "index": "my-index-000001",
    "document": {
      "timestamp": "2020-04-30T14:31:27 -0500",
      "message": "252.0.0.0 - - [30/Apr/2020:14:31:27 -0500] \"GET /images/hm_bg.jpg HTTP/1.0\" 200 24736"
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/painless/8.18/painless-execute-api.html)
