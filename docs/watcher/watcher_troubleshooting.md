# Watcher 故障排查（Troubleshooting Watcher）

## 尝试添加 watch 时出现动态映射错误

如果尝试添加 watch 时收到 **Dynamic Mapping is Disabled** 错误，请验证 `.watches` 索引的索引映射是否可用。可以提交以下请求：

```http
GET .watches/_mapping
```

如果索引映射缺失，按以下步骤恢复正确的映射：

1. 停止 Elasticsearch 节点。
2. 在 `elasticsearch.yml` 中添加 `xpack.watcher.index.rest.direct_access : true`。
3. 重启 Elasticsearch 节点。
4. 删除 `.watches` 索引：

   ```http
   DELETE .watches
   ```

5. 禁用对 `.watches` 索引的直接访问：
   1. 停止 Elasticsearch 节点。
   2. 从 `elasticsearch.yml` 中移除 `xpack.watcher.index.rest.direct_access : true`。
   3. 重启 Elasticsearch 节点。

## 无法发送电子邮件

如果 Watcher 尝试发送电子邮件时收到身份验证错误，提示需要在网页浏览器中继续登录流程，你需要配置 Gmail **允许安全性较低的应用**访问你的账户。

如果你的电子邮件账户启用了两步验证，必须生成并使用**应用专用密码**从 Watcher 发送电子邮件。更多信息参见：

- **Gmail**：使用应用密码登录
- **Outlook.com**：应用密码和两步验证

## Watcher 无响应

请注意，添加到 watch 的脚本**没有内置验证**。有缺陷或故意恶意的脚本可能对 Watcher 性能产生负面影响。例如，如果在短时间内添加多个带有有缺陷脚本条件的 watch，Watcher 可能暂时无法处理 watch，直到坏掉的 watch 超时。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/watcher-troubleshooting.html)
