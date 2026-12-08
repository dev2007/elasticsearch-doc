# 排查索引生命周期管理错误（Troubleshooting ILM errors）

当 ILM 执行生命周期策略时，某个步骤所需的索引操作可能出错。此时 ILM 会把索引移到 `ERROR` 步骤。如果 ILM 无法自动解决错误，执行会停止，直到你解决策略、索引或集群中的根本问题。

## 示例：shrink 策略错误

假设有 `shrink-index` 策略，在索引至少存在 5 天时把它收缩为 4 个分片：

```http
PUT _ilm/policy/shrink-index
{
  "policy": {
    "phases": {
      "warm": {
        "min_age": "5d",
        "actions": {
          "shrink": {
            "number_of_shards": 4
          }
        }
      }
    }
  }
}
```

可以把该策略应用到一个只有 2 个分片的新索引：

```http
PUT /my-index-000001
{
  "settings": {
    "index.number_of_shards": 2,
    "index.lifecycle.name": "shrink-index"
  }
}
```

5 天后 ILM 试图把索引从 2 个分片收缩为 4 个分片。由于 shrink 动作不能增加分片数，操作失败，索引进入 `ERROR` 步骤。

可以用 ILM explain API 查看出错原因：

```http
GET /my-index-000001/_ilm/explain
```

返回信息中包含：管理索引的策略 `shrink-index`、索引存在时间 5.1 天、当前阶段 warm、当前动作 shrink、当前步骤 `ERROR`、失败步骤 shrink、错误类型和描述，以及当前阶段的策略定义。

要解决此问题，可以把策略改为 5 天后收缩为单个分片：

```http
PUT _ilm/policy/shrink-index
{
  "policy": {
    "phases": {
      "warm": {
        "min_age": "5d",
        "actions": {
          "shrink": {
            "number_of_shards": 1
          }
        }
      }
    }
  }
}
```

## 重试失败的策略步骤

修复导致索引进入 `ERROR` 步骤的问题后，可能需要显式让 ILM 重试该步骤：

```http
POST /my-index-000001/_ilm/retry
```

ILM 会尝试重新运行失败的步骤，可用 ILM explain API 监控进度。

## 常见 ILM 设置问题

设置 ILM 策略或用 ILM 自动滚动时，要注意 `min_age` 可能相对于滚动时间或索引创建时间计算。

如果使用 ILM 滚动，`min_age` 相对于索引滚动时间计算，因为 rollover API 会生成新索引并更新前一个索引的存在时间以反映滚动时间。如果索引尚未滚动，其存在时间与索引的 `creation_date` 相同。

可以用 `index.lifecycle.origination_date` 和 `index.lifecycle.parse_origination_date` 设置覆盖 `min_age` 的计算方式。

## 常见 ILM 错误

滚动别名问题是常见错误来源，可以考虑使用数据流代替用别名管理滚动。

- **ROLLOVER ALIAS [X] CAN POINT TO MULTIPLE INDICES, FOUND DUPLICATED ALIAS [X] IN INDEX TEMPLATE [Z]**：目标滚动别名在索引模板的 `index.lifecycle.rollover_alias` 设置中指定。引导初始索引时需要显式配置该别名一次，之后由 rollover 动作管理别名更新。不要在索引模板的 `aliases` 部分显式配置同一个别名。

- **INDEX.LIFECYCLE.ROLLOVER_ALIAS [X] DOES NOT POINT TO INDEX [Y]**：索引使用了错误的别名，或别名不存在。检查 `index.lifecycle.rollover_alias` 设置，用 `_cat/aliases` 查看已配置的别名。

- **SETTING [INDEX.LIFECYCLE.ROLLOVER_ALIAS] FOR INDEX [Y] IS EMPTY OR NOT DEFINED**：必须配置 `index.lifecycle.rollover_alias`，rollover 动作才能工作。更新索引设置进行配置。

- **ALIAS [X] HAS MORE THAN ONE WRITE INDEX [Y,Z]**：一个别名只能有一个写入索引。用 aliases API 把除一个以外的索引设为 `is_write_index: false`。

- **INDEX NAME [X] DOES NOT MATCH PATTERN ^.*-\\D+**：索引名必须匹配正则 `^.*-\d+`。最常见的问题是索引名没有以数字结尾，例如 `my-index` 不匹配；可以追加数字，例如 `my-index-000001`。

- **CIRCUITBREAKINGEXCEPTION: [X] DATA TOO LARGE, DATA FOR [Y]**：集群达到资源限制。继续设置 ILM 前需要缓解资源问题。

- **HIGH DISK WATERMARK [X] EXCEEDED ON [Y]**：集群磁盘空间不足，可能因为没有设置从 hot 到 warm 节点的滚动。

- **SECURITY_EXCEPTION: ACTION [...] IS UNAUTHORIZED FOR USER [...]**：ILM 动作无法执行，因为 ILM 执行该动作的用户没有相应权限。ILM 动作以最后修改策略的用户身份执行，创建或修改策略的账户必须拥有策略中所有操作的权限。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/index-lifecycle-error-handling.html)
