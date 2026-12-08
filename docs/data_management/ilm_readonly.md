# Read only（只读）

把索引设置为只读。

```http
PUT _ilm/policy/example-read-only-policy
{
  "policy": {
    "phases": {
      "cold": {
        "actions": {
          "read_only": {}
        }
      }
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/ilm-readonly.html)
