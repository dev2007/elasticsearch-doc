# Users 命令因多余参数而失败（Users command fails due to extra arguments）

## 症状

`elasticsearch-users` 命令失败并显示以下消息：

```text
ERROR: extra arguments [...] were provided.
```

## 解决方法

此错误发生在 `elasticsearch-users` 工具解析输入时发现意外参数。这可能是参数中使用了特殊字符导致的。

例如在 **Windows** 系统上，`,` 字符被视为参数分隔符；也就是说：

```text
-r role1,role2
```

会被转换为：

```text
-r role1 role2
```

而 `elasticsearch-users` 工具只把 `role1` 识别为预期参数。

### 解决方案

给参数加引号：

```bash
-r "role1,role2"
```

有关此命令的更多信息，参见 elasticsearch-users 命令文档。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/security-trb-extraargs.html)
