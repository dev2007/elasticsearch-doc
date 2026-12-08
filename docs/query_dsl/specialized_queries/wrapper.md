# Wrapper 查询（Wrapper query）

Wrapper 查询接受以 base64 编码字符串形式提供的任意其他查询。

## 示例

base64 编码字符串对应的原始查询为 `{"term" : { "user.id" : "kimchy" }}`，编码结果为 `eyJ0ZXJtIiA6IHsgInVzZXIuaWQiIDogImtpbWNoeSIgfX0=`。

```bash
GET /_search
{
  "query": {
    "wrapper": {
      "query": "eyJ0ZXJtIiA6IHsgInVzZXIuaWQiIDogImtpbWNoeSIgfX0="
    }
  }
}
```

## 参数

- `query`

  （必需，字符串）以 base64 编码的 Elasticsearch 查询字符串。

## 使用场景

该查询在 Spring Data Elasticsearch 环境中更为有用：用户在使用 Spring Data 仓库时可以用它添加自定义查询。用户可以在仓库方法上添加 `@Query()` 注解，方法被调用时，框架会对注解的查询参数做参数替换，然后把它作为搜索请求的查询部分发送出去。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/query-dsl-wrapper-query.html)
