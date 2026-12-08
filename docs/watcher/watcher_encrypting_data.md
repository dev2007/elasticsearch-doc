# 加密 Watcher 中的敏感数据（Encrypting sensitive data in Watcher）

Watcher 可以在监控定义中保存敏感数据，如 webhook 凭据或邮件服务器密码。可以配置 Watcher 用系统密钥加密这些数据。

## 生成系统密钥

使用 `elasticsearch-syskeygen` 命令生成系统密钥文件：

```sh
bin/elasticsearch-syskeygen
```

生成的文件位于 Elasticsearch 配置目录，名为 `system_key`。必须把该文件复制到集群中所有节点的相同位置。

## 配置加密

在 `elasticsearch.yml` 中启用加密并指定密钥位置：

```yaml
xpack.watcher.encrypt_sensitive_data: true
xpack.watcher.system_key_location: /path/to/system_key
```

也可以把设置加入 keystore。配置更改后需要重启节点。

## 使用加密字段

启用加密后，创建或更新 watch 时，Watcher 会用系统密钥加密敏感字段（如动作的认证信息）。加密后的值在 API 响应和 `.watches` 索引中以密文形式保存。

## 注意事项

- 必须在所有主节点和数据节点上放置相同的系统密钥，否则无法解密。
- 密钥文件丢失意味着加密数据无法恢复，因此应安全备份。
- 删除密钥文件前，确保不再需要解密已有 watch。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/encrypting-data.html)
