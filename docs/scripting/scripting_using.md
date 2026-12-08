# 如何编写脚本（How to write scripts）

在 Elasticsearch API 支持脚本的任何地方，语法都遵循相同模式：指定脚本语言、提供脚本逻辑（或源码），并添加传入脚本的参数：

```json
"script": {
  "lang":   "...",
  "source" | "id": "...",
  "params": { ... }
}
```

- `lang` 指定脚本所用语言，默认为 `painless`。
- `source`、`id` 指定脚本本身：内联脚本用 `source`，存储脚本用 `id`。
- `params` 指定作为变量传入脚本的命名参数。使用参数而非硬编码值可以减少编译时间。

## 编写第一个脚本

Painless 是 Elasticsearch 的默认脚本语言，安全、高性能，对稍有编程经验的人而言语法自然易懂。Painless 脚本由一个或多个语句组成，开头可选地包含一个或多个用户自定义函数。脚本必须至少包含一个语句。

Painless execute API 允许用简单的用户定义参数测试脚本并获取结果。先索引一个只有单个字段的文档：

```http
PUT my-index-000001/_doc/1
{
  "my_field": 5
}
```

然后构造一个操作该字段的脚本，并作为查询的一部分求值。以下查询使用搜索 API 的 `script_fields` 参数获取脚本求值结果：

```http
GET my-index-000001/_search
{
  "script_fields": {
    "my_doubled_field": {
      "script": {
        "source": "doc['my_field'].value * params['multiplier']",
        "params": {
          "multiplier": 2
        }
      }
    }
  }
}
```

脚本是 Elasticsearch 大多数 API 下定义脚本的标准 JSON 对象。该对象需要 `source` 来定义脚本本身。这个脚本没有指定语言，因此默认为 Painless。

## 在脚本中使用参数

Elasticsearch 第一次看到新脚本时会编译它，并把编译后的版本存入缓存。编译可能是很重的过程。不要把值硬编码在脚本里，而应把它们作为命名参数传入。

硬编码写法：

```json
"source": "return doc['my_field'].value * 2"
```

这种写法虽然可用，但很不灵活：要改变乘数必须修改脚本源码，而且每次乘数变化 Elasticsearch 都必须重新编译脚本。

参数化写法：

```json
"source": "doc['my_field'].value * params['multiplier']",
"params": {
  "multiplier": 2
}
```

使用命名参数既让脚本更灵活，也能减少脚本运行时的编译时间。现在修改乘数参数不需要 Elasticsearch 重新编译脚本。

默认情况下，每 5 分钟最多可编译 150 个脚本。对于 ingest 上下文，默认脚本编译速率不受限制。可通过设置调整：

```text
script.context.field.max_compilations_rate=100/10m
```

如果在短时间内编译了太多不同的脚本，Elasticsearch 会以 `circuit_breaking_exception` 错误拒绝新的动态脚本。

## 精简脚本

利用 Painless 原生的语法能力，可以减少脚本的冗长程度。先看一个简化前的脚本：

```http
GET my-index-000001/_search
{
  "script_fields": {
    "my_doubled_field": {
      "script": {
        "lang":   "painless",
        "source": "doc['my_field'].value * params.get('multiplier');",
        "params": {
          "multiplier": 2
        }
      }
    }
  }
}
```

精简后：

```http
GET my-index-000001/_search
{
  "script_fields": {
    "my_doubled_field": {
      "script": {
        "source": "field('my_field').get(null) * params['multiplier']",
        "params": {
          "multiplier": 2
        }
      }
    }
  }
}
```

改进包括：

- 去掉了 `lang` 声明，因为 Painless 是默认语言。
- 去掉了 `return` 关键字；Painless 在可能的情况下会自动使用最后一条语句作为结果。
- 用方括号 `[]` 访问 `Map`，取代 `get` 方法。
- 去掉了末尾分号；Painless 不要求块的最后一条语句带分号。

在 Elasticsearch 支持脚本的任何地方（例如创建运行时字段时）都可以使用这种简写语法。

## 存储与检索脚本

可以使用存储脚本 API 在集群状态中存储和检索脚本。存储脚本允许为评分、聚合、过滤、reindex 等操作引用共享脚本，而不必在每个查询里内联脚本。存储脚本还可以减小请求体大小；根据脚本大小和请求频率，这有助于降低延迟和数据传输成本。与普通脚本不同，存储脚本要求通过 `lang` 参数指定脚本语言。

### 创建存储脚本

以下请求创建名为 `calculate-score` 的存储脚本：

```http
POST _scripts/calculate-score
{
  "script": {
    "lang": "painless",
    "source": "Math.log(_score * 2) + params['my_modifier']"
  }
}
```

### 获取存储脚本

```http
GET _scripts/calculate-score
```

### 使用存储脚本

在查询的脚本声明中带上脚本 id：

```http
GET my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "match": {
          "message": "some message"
        }
      },
      "script": {
        "id": "calculate-score",
        "params": {
          "my_modifier": 2
        }
      }
    }
  }
}
```

### 删除存储脚本

```http
DELETE _scripts/calculate-score
```

## 用脚本更新文档

可以使用 update API 通过指定脚本更新文档。脚本可以更新、删除或跳过修改文档。update API 也支持传入部分文档，它会合并到现有文档中。

先索引一个简单文档：

```http
PUT my-index-000001/_doc/1
{
  "counter": 1,
  "tags": ["red"]
}
```

### 递增计数器

```http
POST my-index-000001/_update/1
{
  "script": {
    "source": "ctx._source.counter += params.count",
    "lang": "painless",
    "params": {
      "count": 4
    }
  }
}
```

### 添加标签

以下更新脚本向标签列表添加一个标签。因为这只是列表，即使标签已存在也会再次添加：

```http
POST my-index-000001/_update/1
{
  "script": {
    "source": "ctx._source.tags.add(params['tag'])",
    "lang": "painless",
    "params": {
      "tag": "blue"
    }
  }
}
```

### 移除标签

也可以从标签列表中移除标签。Painless 中可以使用 Java List 的 `remove` 方法，它接受要移除元素的索引。为避免运行时错误，需要先确认标签存在。如果列表中有重复标签，此脚本只移除一个：

```http
POST my-index-000001/_update/1
{
  "script": {
    "source": "if (ctx._source.tags.contains(params['tag'])) { ctx._source.tags.remove(ctx._source.tags.indexOf(params['tag'])) }",
    "lang": "painless",
    "params": {
      "tag": "blue"
    }
  }
}
```

### 添加字段

```http
POST my-index-000001/_update/1
{
  "script": "ctx._source.new_field = 'value_of_new_field'"
}
```

### 移除字段

```http
POST my-index-000001/_update/1
{
  "script": "ctx._source.remove('new_field')"
}
```

### 在脚本中更改更新操作

也可以不更新文档，而是在脚本内改变要执行的操作。例如，如果 `tags` 字段包含 `green` 则删除文档，否则不做任何操作（`noop`）：

```http
POST my-index-000001/_update/1
{
  "script": {
    "source": "if (ctx._source.tags.contains(params['tag'])) { ctx.op = 'delete' } else { ctx.op = 'none' }",
    "lang": "painless",
    "params": {
      "tag": "green"
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting-using.html)
