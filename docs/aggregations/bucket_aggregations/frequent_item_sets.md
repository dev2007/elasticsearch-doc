# 频繁项集聚合（Frequent item sets aggregation）

`frequent_item_sets` 桶聚合用于查找频繁项集（frequent item sets）。它是关联规则挖掘的一种形式，用于识别经常共同出现的项。经常被一起购买的商品、倾向于共同出现的日志事件都是频繁项集的例子。查找频繁项集有助于发现不同数据点（项）之间的关系。

该聚合报告**封闭项集**（closed item sets）。如果不存在具有相同文档占比（即支持度 support）的超集，则称一个频繁项集是封闭的。例如以下两个候选频繁项集具有相同的支持度：

1. apple, orange, banana
2. apple, orange, banana, tomato

只会返回第二个项集（`apple, orange, banana, tomato`），第一个作为其子集被跳过。如果两个项集的支持度不同，则都可能返回。

聚合的运行时间取决于数据和提供的参数，可能需要较长时间才能完成。因此建议使用异步搜索以异步方式运行请求。

## 语法

```json
"frequent_item_sets": {
  "minimum_set_size": 3,
  "fields": [
    {"field": "my_field_1"},
    {"field": "my_field_2"}
  ]
}
```

## 参数

| 参数 | 描述 | 必需 | 默认值 |
|---|---|---|---|
| `fields` | （数组）要分析的字段。 | 是 | — |
| `minimum_set_size` | （整数）一个项集的最小项数。 | 否 | 1 |
| `minimum_support` | （整数）一个项集的最小支持度。 | 否 | 0.1 |
| `size` | （整数）返回的 top 项集数量。 | 否 | 10 |
| `filter` | （对象）从分析中过滤文档的查询。 | 否 | `match_all` |

## 字段

支持的分析字段类型为 `keyword`、`numeric`、`ip`、`date` 及这些类型的数组。也可以使用运行时字段。

如果被分析字段的组合基数较高，聚合可能需要大量系统资源。

可以使用 `include` 和 `exclude` 参数按字段过滤值。参数可以是正则表达式字符串，也可以是精确词条的字符串数组。被过滤的值会从分析中移除，从而缩短运行时间。如果同时定义了 `include` 和 `exclude`，`exclude` 优先；即先求值 `include`，再求值 `exclude`。

## 最小项集大小

最小项集大小是项集至少需要包含的项数。值为 `1` 时返回单个项的频率。只有包含至少 `minimum_set_size` 个项的项集才会被返回。例如项集 `orange, banana, apple` 只在最小项集大小为 `3` 或更低时才会返回。

## 最小支持度

最小支持度是一个项集必须存在于其中的文档占比，用于判定是否「频繁」。它是 0 到 1 之间的归一化值，计算方式为包含该项集的文档数除以文档总数。

例如某项集包含在 5 篇文档中，文档总数为 20，则支持度为 5/20 = 0.25。只有最小支持度为 0.25 或更低时才返回该集合。更高的最小支持度会剪枝更多项，计算也更省资源。`minimum_support` 参数会影响聚合所需的内存和运行时间。

## Size

该参数定义返回项集的最大数量，结果包含 top-k 项集（支持度最高的项集）。该参数对所需内存和运行时间影响显著。

## Filter

用于过滤参与分析的文档的查询。不匹配过滤器的文档在生成项集时被忽略，但在计算项集支持度时仍计入。

如果希望把项集分析缩小到感兴趣的字段，使用 `filter`；如果要过滤数据集本身，使用顶层 `query`。

## 示例

以下示例使用 Kibana 电商示例数据集。

### 两个分析字段与 exclude 参数

目标是从交易数据中找出：客户经常一起购买的商品品类，以及购买发生所在的城市；排除城市为 `other`（位置信息不可用）的结果；关注包含三个及以上项的集合，并取支持度最高的前三组。本例使用异步搜索端点：

```http
POST /kibana_sample_data_ecommerce/_async_search
{
  "size": 0,
  "aggs": {
    "my_agg": {
      "frequent_item_sets": {
        "minimum_set_size": 3,
        "fields": [
          {"field": "category.keyword"},
          {"field": "geoip.city_name", "exclude": "other"}
        ],
        "size": 3
      }
    }
  }
}
```

响应包含异步搜索请求的标识符（`id`），可以用它获取搜索结果：

```http
GET /_async_search/<id>
```

返回结果类似：

```json
"aggregations": {
  "my_agg": {
    "buckets": [
      {
        "key": {
          "category.keyword": ["Women's Clothing", "Women's Shoes"],
          "geoip.city_name": ["New York"]
        },
        "doc_count": 217,
        "support": 0.04641711229946524
      },
      {
        "key": {
          "category.keyword": ["Women's Clothing", "Women's Accessories"],
          "geoip.city_name": ["New York"]
        },
        "doc_count": 135,
        "support": 0.028877005347593583
      },
      {
        "key": {
          "category.keyword": ["Men's Clothing", "Men's Shoes"],
          "geoip.city_name": ["Cairo"]
        },
        "doc_count": 123,
        "support": 0.026310160427807486
      }
    ]
  }
}
```

- `key` 对象包含一个项集，本例由两个 `category.keyword` 值和一个 `geoip.city_name` 值组成。
- `doc_count` 是包含该项集的文档数量。
- `support` 是项集的支持度，由包含该项集的文档数除以文档总数计算得出。

结果显示：客户最常一起购买的是女装（Women's Clothing）和女鞋（Women's Shoes），来自纽约的客户倾向于一起购买这些品类的商品。

### 两个分析字段与 filter

在上例基础上把项集缩小到欧洲地区，添加 `filter`，且不使用 `exclude`：

```http
POST /kibana_sample_data_ecommerce/_async_search
{
  "size": 0,
  "aggs": {
    "my_agg": {
      "frequent_item_sets": {
        "minimum_set_size": 3,
        "fields": [
          {"field": "category.keyword"},
          {"field": "geoip.city_name"}
        ],
        "size": 3,
        "filter": {
          "term": {
            "geoip.continent_name": "Europe"
          }
        }
      }
    }
  }
}
```

结果只显示由匹配过滤器的文档（欧洲地区的购买）生成的项集。使用 `filter` 时，支持度的计算仍计入所有购买记录。这与在顶层指定 `query` 不同——后者支持度只从欧洲的购买中计算。

### 使用运行时字段分析数值

频繁项集聚合支持通过运行时字段对数值分桶。下例用脚本添加运行时字段 `price_range`，由每笔交易的无税总价计算得出：

```http
GET kibana_sample_data_ecommerce/_search
{
  "runtime_mappings": {
    "price_range": {
      "type": "keyword",
      "script": {
        "source": """
           def bucket_start = (long) Math.floor(doc['taxful_total_price'].value / 50) * 50;
           def bucket_end = bucket_start + 50;
           emit(bucket_start.toString() + "-" + bucket_end.toString());
        """
      }
    }
  },
  "size": 0,
  "aggs": {
    "my_agg": {
      "frequent_item_sets": {
        "minimum_set_size": 4,
        "fields": [
          {"field": "category.keyword"},
          {"field": "price_range"},
          {"field": "geoip.city_name"}
        ],
        "size": 3
      }
    }
  }
}
```

响应显示客户最常一起购买的品类、购买客户所在位置，以及这些购买最常见的价格区间。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-frequent-item-sets-aggregation.html)
