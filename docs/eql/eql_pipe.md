# EQL 管道参考（EQL pipe reference）

Elasticsearch 支持以下 EQL 管道（pipe）。

## head

返回从最早匹配开始的最多指定数量的事件或序列，类似 Unix 的 `head` 命令。

### 示例

以下 EQL 查询返回最多三个最早的 powershell 命令：

```eql
process where process.name == "powershell.exe"
| head 3
```

### 语法

```text
head <max>
```

### 参数

- `<max>`

  （必需，整数）返回的最大匹配事件或序列数。

## tail

返回从最近匹配开始的最多指定数量的事件或序列，类似 Unix 的 `tail` 命令。

### 示例

以下 EQL 查询返回最多五个最近的 `svchost.exe` 进程：

```eql
process where process.name == "svchost.exe"
| tail 5
```

### 语法

```text
tail <max>
```

### 参数

- `<max>`

  （必需，整数）返回的最大匹配事件或序列数。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/eql-pipe-ref.html)
