# IP 前缀聚合（IP prefix aggregation）

`ip_prefix` 桶聚合根据 IP 地址的网络或子网对文档分组。IP 地址由两组位组成：最高有效位表示网络前缀，最低有效位表示主机。

## 示例

创建包含 `ip` 字段的索引：

```http
PUT network-traffic
{
  "mappings": {
    "properties": {
      "ipv4": {"type": "ip"},
      "ipv6": {"type": "ip"}
    }
  }
}
```

写入示例数据：

```http
POST /network-traffic/_bulk?refresh
{"index":{"_id":0}} {"ipv4":"192.168.1.10","ipv6":"2001:db8:a4f8:112a:6001:0:12:7f10"}
{"index":{"_id":1}} {"ipv4":"192.168.1.12","ipv6":"2001:db8:a4f8:112a:6001:0:12:7f12"}
{"index":{"_id":2}} {"ipv4":"192.168.1.33","ipv6":"2001:db8:a4f8:112a:6001:0:12:7f33"}
{"index":{"_id":3}} {"ipv4":"192.168.1.10","ipv6":"2001:db8:a4f8:112a:6001:0:12:7f10"}
{"index":{"_id":4}} {"ipv4":"192.168.2.41","ipv6":"2001:db8:a4f8:112c:6001:0:12:7f41"}
{"index":{"_id":5}} {"ipv4":"192.168.2.10","ipv6":"2001:db8:a4f8:112c:6001:0:12:7f10"}
{"index":{"_id":6}} {"ipv4":"192.168.2.23","ipv6":"2001:db8:a4f8:112c:6001:0:12:7f23"}
{"index":{"_id":7}} {"ipv4":"192.168.3.201","ipv6":"2001:db8:a4f8:114f:6001:0:12:7201"}
{"index":{"_id":8}} {"ipv4":"192.168.3.107","ipv6":"2001:db8:a4f8:114f:6001:0:12:7307"}
```

以下聚合把文档分组到不同的子网桶中。子网通过对 `ipv4` 字段中每个 IP 地址应用前缀长度为 `24` 的掩码计算得出：

```http
GET /network-traffic/_search
{
  "size": 0,
  "aggs": {
    "ipv4-subnets": {
      "ip_prefix": {
        "field": "ipv4",
        "prefix_length": 24
      }
    }
  }
}
```

响应：

```json
"aggregations": {
  "ipv4-subnets": {
    "buckets": [
      {
        "key": "192.168.1.0",
        "is_ipv6": false,
        "doc_count": 4,
        "prefix_length": 24,
        "netmask": "255.255.255.0"
      },
      {
        "key": "192.168.2.0",
        "is_ipv6": false,
        "doc_count": 3,
        "prefix_length": 24,
        "netmask": "255.255.255.0"
      },
      {
        "key": "192.168.3.0",
        "is_ipv6": false,
        "doc_count": 2,
        "prefix_length": 24,
        "netmask": "255.255.255.0"
      }
    ]
  }
}
```

要聚合 IPv6 地址，把 `is_ipv6` 设为 `true`：

```http
GET /network-traffic/_search
{
  "size": 0,
  "aggs": {
    "ipv6-subnets": {
      "ip_prefix": {
        "field": "ipv6",
        "prefix_length": 64,
        "is_ipv6": true
      }
    }
  }
}
```

当 `is_ipv6` 为 `true` 时，响应中每个桶不包含 `netmask` 字段。

## 参数

- `field`

  （必需，字符串）要聚合的文档 IP 地址字段。字段映射类型必须为 `ip`。

- `prefix_length`

  （必需，整数）网络前缀长度。IPv4 地址的取值范围为 `[0, 32]`，IPv6 地址为 `[0, 128]`。

- `is_ipv6`

  （可选，布尔值）定义前缀是否应用于 IPv6 地址。仅指定 `prefix_length` 不足以判断前缀适用于 IPv4 还是 IPv6 地址。默认 `false`。

- `append_prefix_length`

  （可选，布尔值）定义是否在响应的 IP 地址键后面附加前缀长度。默认 `false`。

- `keyed`

  （可选，布尔值）定义响应中的桶以哈希而非数组形式返回。默认 `false`。

- `min_doc_count`

  （可选，整数）定义桶纳入响应所需的最小文档数。默认 `1`。

## 响应体

- `key`

  （字符串）IPv6 或 IPv4 子网。

- `prefix_length`

  （整数）聚合该桶时使用的前缀长度。

- `doc_count`

  （整数）匹配特定 IP 前缀的文档数。

- `is_ipv6`

  （布尔值）定义掩码是否为 IPv6 掩码。

- `netmask`

  （字符串）IPv4 掩码。如果请求中 `is_ipv6` 为 `true`，响应中缺失该字段。

## keyed 响应

把 `keyed` 标志设为 `true`，用唯一的 IP 地址键关联每个桶，子网以哈希而非数组形式返回：

```http
GET /network-traffic/_search
{
  "size": 0,
  "aggs": {
    "ipv4-subnets": {
      "ip_prefix": {
        "field": "ipv4",
        "prefix_length": 24,
        "keyed": true
      }
    }
  }
}
```

## 在 IP 地址键后附加前缀长度

把 `append_prefix_length` 标志设为 `true`，把子网的前缀长度拼接在 IP 地址键后面，键变为 `192.168.1.0/24` 等：

```http
GET /network-traffic/_search
{
  "size": 0,
  "aggs": {
    "ipv4-subnets": {
      "ip_prefix": {
        "field": "ipv4",
        "prefix_length": 24,
        "append_prefix_length": true
      }
    }
  }
}
```

## 最小文档数

使用 `min_doc_count` 参数只返回具有最少文档数的桶：

```http
GET /network-traffic/_search
{
  "size": 0,
  "aggs": {
    "ipv4-subnets": {
      "ip_prefix": {
        "field": "ipv4",
        "prefix_length": 24,
        "min_doc_count": 3
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-ipprefix-aggregation.html)
