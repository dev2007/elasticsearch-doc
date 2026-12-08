# IP 范围聚合（IP range aggregation）

就像专门的日期范围聚合一样，针对 IP 类型的字段也有专门的范围聚合。

## 示例

```bash
GET /ip_addresses/_search
{
  "size": 10,
  "aggs": {
    "ip_ranges": {
      "ip_range": {
        "field": "ip",
        "ranges": [
          { "to": "10.0.0.5" },
          { "from": "10.0.0.5" }
        ]
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "ip_ranges": {
      "buckets": [
        {
          "key": "*-10.0.0.5",
          "to": "10.0.0.5",
          "doc_count": 10
        },
        {
          "key": "10.0.0.5-*",
          "from": "10.0.0.5",
          "doc_count": 260
        }
      ]
    }
  }
}
```

IP 范围也可以用 CIDR 掩码定义：

```bash
GET /ip_addresses/_search
{
  "size": 0,
  "aggs": {
    "ip_ranges": {
      "ip_range": {
        "field": "ip",
        "ranges": [
          { "mask": "10.0.0.0/25" },
          { "mask": "10.0.0.127/25" }
        ]
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "ip_ranges": {
      "buckets": [
        {
          "key": "10.0.0.0/25",
          "from": "10.0.0.0",
          "to": "10.0.0.128",
          "doc_count": 128
        },
        {
          "key": "10.0.0.127/25",
          "from": "10.0.0.0",
          "to": "10.0.0.128",
          "doc_count": 128
        }
      ]
    }
  }
}
```

## 键控响应（Keyed response）

将 `keyed` 标志设为 `true` 会为每个桶关联唯一的字符串 key，并将范围作为哈希而非数组返回。

```bash
GET /ip_addresses/_search
{
  "size": 0,
  "aggs": {
    "ip_ranges": {
      "ip_range": {
        "field": "ip",
        "ranges": [
          { "to": "10.0.0.5" },
          { "from": "10.0.0.5" }
        ],
        "keyed": true
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "ip_ranges": {
      "buckets": {
        "*-10.0.0.5": {
          "to": "10.0.0.5",
          "doc_count": 10
        },
        "10.0.0.5-*": {
          "from": "10.0.0.5",
          "doc_count": 260
        }
      }
    }
  }
}
```

也可以为每个范围自定义 key：

```bash
GET /ip_addresses/_search
{
  "size": 0,
  "aggs": {
    "ip_ranges": {
      "ip_range": {
        "field": "ip",
        "ranges": [
          { "key": "infinity", "to": "10.0.0.5" },
          { "key": "and-beyond", "from": "10.0.0.5" }
        ],
        "keyed": true
      }
    }
  }
}
```

响应：

```json
{
  ...
  "aggregations": {
    "ip_ranges": {
      "buckets": {
        "infinity": {
          "to": "10.0.0.5",
          "doc_count": 10
        },
        "and-beyond": {
          "from": "10.0.0.5",
          "doc_count": 260
        }
      }
    }
  }
}
```

## 参数

- `field`

  （必需，字符串）要进行 IP 范围聚合的 IP 类型字段，例如 `"ip"`。

- `ranges`

  （必需，数组）范围数组，每个元素定义一个 IP 范围桶。支持以下形式：

  - `{ "to": "10.0.0.5" }`
  - `{ "from": "10.0.0.5" }`
  - `{ "mask": "10.0.0.0/25" }`
  - `{ "key": "custom-name", "to": "10.0.0.5" }`
  - `{ "key": "custom-name", "from": "10.0.0.5" }`

- `keyed`

  （可选，布尔值）设为 `true` 后，返回结构从数组变为哈希，每个桶使用唯一字符串 key 作为对象字段名。

- `key`

  （可选，字符串）为每个范围自定义桶 key。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-iprange-aggregation.html)
