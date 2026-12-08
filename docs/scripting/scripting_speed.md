# 脚本、缓存与搜索速度（Scripts, caching, and search speed）

Elasticsearch 会执行多项优化，使脚本尽可能快地运行。其中一项重要优化是脚本缓存：编译后的脚本会放入缓存，这样引用该脚本的请求就不会产生编译开销。

缓存大小很重要。脚本缓存应足够大，能够容纳用户需要并发访问的所有脚本。如果在节点统计中看到大量脚本缓存驱逐和不断上升的编译次数，说明缓存可能太小。

所有脚本默认都会被缓存，因此只在更新时才需要重新编译。默认情况下脚本没有基于时间的过期机制，可以通过 `script.cache.expire` 设置改变这一行为；用 `script.cache.max_size` 设置配置缓存大小。

脚本大小限制为 65535 字节。可以通过 `script.max_size_in_bytes` 提高这个软限制。如果脚本确实很大，可以考虑使用原生脚本引擎。

## 提高搜索速度

脚本非常有用，但无法利用 Elasticsearch 的索引结构或相关优化，这有时会导致搜索速度变慢。如果经常用脚本转换已索引的数据，可以在 ingest 阶段完成转换，从而加快搜索，但这通常意味着索引速度变慢。

考虑一个名为 `my_test_scores` 的索引，包含两个 `long` 类型字段：`math_score` 和 `verbal_score`。运行时常按两值之和排序，可以用脚本在查询时相加：

```http
GET /my_test_scores/_search
{
  "query": {
    "term": {
      "grad_year": "2099"
    }
  },
  "sort": [
    {
      "_script": {
        "type": "number",
        "script": {
          "source": "doc['math_score'].value + doc['verbal_score'].value"
        },
        "order": "desc"
      }
    }
  ]
}
```

这种做法没有错，但由于脚本求值发生在请求期间，查询会更慢。对于小索引，把脚本放在查询里是不错的方案；如果想加快搜索，可以在 ingest 阶段完成计算并把结果索引到一个字段中。

先给索引添加一个 `total_score` 字段：

```http
PUT /my_test_scores/_mapping
{
  "properties": {
    "total_score": {
      "type": "long"
    }
  }
}
```

接下来使用包含 script processor 的 ingest pipeline 计算两数之和并写入 `total_score`：

```http
PUT _ingest/pipeline/my_test_scores_pipeline
{
  "description": "Calculates the total test score",
  "processors": [
    {
      "script": {
        "source": "ctx.total_score = (ctx.math_score + ctx.verbal_score)"
      }
    }
  ]
}
```

要更新已有数据，可用该 pipeline 把 `my_test_scores` 中的文档 reindex 到新索引 `my_test_scores_2`：

```http
POST /_reindex
{
  "source": {
    "index": "my_test_scores"
  },
  "dest": {
    "index": "my_test_scores_2",
    "pipeline": "my_test_scores_pipeline"
  }
}
```

继续使用该 pipeline 把新文档索引到 `my_test_scores_2`：

```http
POST /my_test_scores_2/_doc/?pipeline=my_test_scores_pipeline
{
  "student": "kimchy",
  "grad_year": "2099",
  "math_score": 1200,
  "verbal_score": 800
}
```

这些更改会拖慢索引过程，但能加快搜索。现在可以不用脚本，直接按 `total_score` 字段排序：

```http
GET /my_test_scores_2/_search
{
  "query": {
    "term": {
      "grad_year": "2099"
    }
  },
  "sort": [
    {
      "total_score": {
        "order": "desc"
      }
    }
  ]
}
```

响应几乎是实时的。虽然增加了 ingest 时间，但大幅提升了查询时的搜索性能。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/scripts-and-search-speed.html)
