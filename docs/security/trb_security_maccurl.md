# Mac 上 curl 的证书验证失败（Certificate verification fails for curl on Mac）

## 症状

- Mac 上的 `curl` 即使使用了 `--cacert` 选项也返回证书验证错误。

## 解决方法

Apple 将 `curl` 与其钥匙串（keychain）技术集成，禁用了 `--cacert` 选项。更多信息参见 curl 邮件列表存档。

可以用其他工具（例如 `wget`）测试证书。或者，按照 Apple 知识库中详述的类似步骤，把签名证书颁发机构的证书添加到 macOS 系统钥匙串。注意要添加签名 CA 的证书，而不是服务器的证书。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/trb-security-maccurl.html)
