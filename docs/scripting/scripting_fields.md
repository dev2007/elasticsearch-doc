# 访问文档字段和特殊变量（Accessing document fields and special variables）

根据脚本的使用位置，它可以访问某些特殊变量和文档字段。

## 更新脚本

用于 update、update-by-query 或 reindex API 的脚本可以访问 `ctx` 变量，它暴露：

- `ctx._source`：访问文档的 `_source` 字段。
- `ctx.op`：要对文档执行的操作，可为 `index` 或 `delete`。
- `ctx._index` 等：访问文档元数据字段，其中一些可能是只读的。

这些脚本无法访问 `doc` 变量，必须使用 `ctx` 访问它们所操作的文档。

## 搜索与聚合脚本

除了对每个搜索命中执行一次的 script fields 外，搜索和聚合中使用的脚本会对每个可能匹配查询或聚合的文档执行一次。根据文档数量，这可能意味着数百万甚至数十亿次执行，因此脚本必须很快。

字段值可以通过 doc values、`_source` 字段或 stored fields 访问。

## 在脚本中访问文档评分

用于 `function_score` 查询、基于脚本的排序或聚合的脚本可以访问 `_score` 变量，它表示文档当前的相关性评分。

下例在 `function_score` 查询中用脚本修改每个文档的相关性评分 `_score`：

```http
PUT my-index-000001/_doc/1?refresh
{
  "text": "quick brown fox",
  "popularity": 1
}

PUT my-index-000001/_doc/2?refresh
{
  "text": "quick fox",
  "popularity": 5
}

GET my-index-000001/_search
{
  "query": {
    "function_score": {
      "query": {
        "match": {
          "text": "quick brown fox"
        }
      },
      "script_score": {
        "script": {
          "lang": "expression",
          "source": "_score * doc['popularity']"
        }
      }
    }
  }
}
```

## 在脚本中访问词条统计

用于 `script_score` 查询的脚本可以访问 `_termStats` 变量，它提供子查询中词条的相关统计信息。

下例在 `script_score` 查询中用 `_termStats` 获取 `text` 字段中 quick、brown 和 fox 这些词条的平均词频：

```http
PUT my-index-000001/_doc/1?refresh
{
  "text": "quick brown fox"
}

PUT my-index-000001/_doc/2?refresh
{
  "text": "quick fox"
}

GET my-index-000001/_search
{
  "query": {
    "script_score": {
      "query": {
        "match": {
          "text": "quick brown fox"
        }
      },
      "script": {
        "source": "_termStats.termFreq().getAverage()"
      }
    }
  }
}
```

子查询用于推断要考虑词条统计的字段和词条；脚本用 `_termStats` 计算查询中各词条的平均值。

`_termStats` 提供以下函数：

- `uniqueTermsCount`：返回查询中不同词条的总数，对所有文档都相同。
- `matchedTermsCount`：返回当前文档中匹配的查询词条数量。
- `docFreq`：查询词条的文档频率统计，表示每个词条出现在多少文档中，对所有文档都相同。
- `totalTermFreq`：词条在整个语料库中的总频率，对所有文档都相同。
- `termFreq`：查询词条在当前文档中的频率，即该词条在该文档中出现的次数。

`docFreq`、`termFreq` 和 `totalTermFreq` 返回表示子查询所有词条统计信息的对象，支持以下方法：

- `getAverage()`：返回该指标的平均值。
- `getMin()`：返回该指标的最小值。
- `getMax()`：返回该指标的最大值。
- `getSum()`：返回该指标的总和。
- `getCount()`：返回参与该指标计算的词条数。

`_termStats` 变量仅在使用 Painless 脚本语言时可用。

## Doc values

从脚本访问字段值最快、最高效的方式是使用 `doc['field_name']` 语法，它从 doc values 中取字段值。doc values 是一种列式字段值存储，除 analyzed text 字段外默认在所有字段上启用。

```http
PUT my-index-000001/_doc/1?refresh
{
  "cost_price": 100
}

GET my-index-000001/_search
{
  "script_fields": {
    "sales_price": {
      "script": {
        "lang": "expression",
        "source": "doc['cost_price'] * markup",
        "params": {
          "markup": 0.2
        }
      }
    }
  }
}
```

Doc values 只能返回「简单」字段值，如数字、日期、地理点、词条等；如果字段是多值的，则返回这些值的数组。它不能返回 JSON 对象。

### 缺失字段

如果字段在映射中不存在，`doc['field']` 会抛出错误。在 Painless 中，可以先使用 `doc.containsKey('field')` 检查以保护访问；但在 expression 脚本中无法检查映射中字段是否存在。

### Doc values 与 text 字段

如果启用了 fielddata，也可以对 analyzed text 字段使用 `doc['field']` 语法。但要注意：对 text 字段启用 fielddata 需要把所有词条加载进 JVM 堆，在内存和 CPU 方面都可能非常昂贵。从脚本访问 text 字段很少是合理的选择。

## 文档的 _source

可以用 `_source.field_name` 语法访问文档 `_source`。`_source` 以 map-of-maps 形式加载，因此对象字段中的属性可以这样访问：`_source.name.first`。

### 优先使用 doc values 而非 _source

访问 `_source` 比使用 doc values 慢得多。`_source` 针对返回每次结果的多个字段做了优化，而 doc values 针对在许多文档中访问某个特定字段的值做了优化。

如果要为搜索结果前 10 条命中生成 script field，使用 `_source` 是合理的；但对于其他搜索和聚合场景，应始终优先使用 doc values。

```http
PUT my-index-000001
{
  "mappings": {
    "properties": {
      "first_name": { "type": "text" },
      "last_name": { "type": "text" }
    }
  }
}

PUT my-index-000001/_doc/1?refresh
{
  "first_name": "Barry",
  "last_name": "White"
}

GET my-index-000001/_search
{
  "script_fields": {
    "full_name": {
      "script": {
        "lang": "painless",
        "source": "params._source.first_name + ' ' + params._source.last_name"
      }
    }
  }
}
```

## Stored fields

Stored fields 是在映射中显式标记为 `"store": true` 的字段，可用 `_fields['field_name'].value` 或 `_fields['field_name']` 语法访问：

```http
PUT my-index-000001
{
  "mappings": {
    "properties": {
      "full_name": { "type": "text", "store": true },
      "title": { "type": "text", "store": true }
    }
  }
}

PUT my-index-000001/_doc/1?refresh
{
  "full_name": "Alice Ball",
  "title": "Professor"
}

GET my-index-000001/_search
{
  "script_fields": {
    "name_with_title": {
      "script": {
        "lang": "painless",
        "source": "params._fields['title'].value + ' ' + params._fields['full_name'].value"
      }
    }
  }
}
```

### Stored fields 与 _source

`_source` 字段本身就是一个特殊的 stored field，因此性能与其他 stored fields 类似。`_source` 提供对被索引的原始文档体的访问，包括区分 null 值与空字段、单值数组与普通标量等能力。

只有真正需要访问少量小 stored field、而读取整个 `_source` 代价更高且 `_source` 非常大时，才适合使用 stored fields 代替 `_source`。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting-fields.html)
