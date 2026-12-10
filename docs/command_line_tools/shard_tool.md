# elasticsearch-shard

## 语法

```text
bin/elasticsearch-shard remove-corrupted-data
  ([--index <Index>] [--shard-id <ShardId>] | [--dir <IndexPath>])
  [--truncate-clean-translog]
  [-E <KeyValuePair>]
  [-h, --help] ([-s, --silent] | [-v, --verbose])
```

## 子命令

该工具提供一个子命令：

- **`remove-corrupted-data`** — 移除损坏的分片数据。有两种指定路径的方式：
  - 用 `--index` 和 `--shard-id` 选项指定索引名和分片名。
  - 用 `--dir` 选项指定损坏的索引或 translog 文件的完整路径。

## 描述

某些情况下分片副本的 Lucene 索引或 translog 可能损坏。当无法从其他分片副本自动恢复或从备份恢复时，`elasticsearch-shard` 命令可以移除分片中损坏的部分。

> **警告**：运行 `elasticsearch-shard` 会丢失损坏的数据。只有在无法从分片的其他副本恢复或无法恢复快照时，才应将此工具作为最后手段使用。

Elasticsearch 检测到分片数据损坏时，会使该分片副本失效并拒绝使用它。正常情况下，分片会自动从其他副本恢复。如果没有可用的好副本且无法从快照恢复，可以用 `elasticsearch-shard` 移除损坏数据，恢复对未受影响段中剩余数据的访问。

> **重要**：运行 `elasticsearch-shard` 前先停止 Elasticsearch。

用 `remove-corrupted-data` 子命令移除损坏的分片数据。

## JVM 选项

CLI 工具以 64MB 堆运行。大多数工具下该值足够，必要时可通过 `CLI_JAVA_OPTS` 环境变量覆盖。例如把该工具的堆增大到 1GB：

```bash
export CLI_JAVA_OPTS="-Xmx1g"
bin/elasticsearch-shard ...
```

## 移除损坏数据

`elasticsearch-shard` 会分析分片副本并概述发现的损坏情况。继续操作前必须确认要移除损坏数据。

> **警告**：运行 `elasticsearch-shard` 前先备份数据。这是从分片中移除损坏数据的破坏性操作。

### 示例

```text
$ bin/elasticsearch-shard remove-corrupted-data --index my-index-000001 --shard-id 0

    WARNING: Elasticsearch MUST be stopped before running this tool.

  Please make a complete backup of your index before using this tool.

Opening Lucene index at /var/lib/elasticsearchdata/indices/P45vf_YQRhqjfwLMUvSqDw/0/index/
 >> Lucene index is corrupted at /var/lib/elasticsearchdata/indices/P45vf_YQRhqjfwLMUvSqDw/0/index/
Opening translog at /var/lib/elasticsearchdata/indices/P45vf_YQRhqjfwLMUvSqDw/0/translog/
 >> Translog is clean at /var/lib/elasticsearchdata/indices/P45vf_YQRhqjfwLMUvSqDw/0/translog/
  Corrupted Lucene index segments found - 32 documents will be lost.

            WARNING:              YOU WILL LOSE DATA.

Continue and remove docs from the index ? Y

WARNING: 1 broken segments (containing 32 documents) detected
Took 0.056 sec total.
Writing...
OK
Wrote new segments file "segments_c"
Marking index with the new history uuid : 0pIBd9VTSOeMfzYT6p0AsA
Changing allocation id V8QXk-QXSZinZMT-NvEq4w to tjm9Ve6uTBewVFAlfUMWjA

You should run the following command to allocate this shard:

POST /_cluster/reroute?metric=none
{
  "commands" : [
    {
      "allocate_stale_primary" : {
        "index" : "index42",
        "shard" : 0,
        "node" : "II47uXW2QvqzHBnMcl2o_Q",
        "accept_data_loss" : false
      }
    }
  ]
}

You must accept the possibility of data loss by changing the `accept_data_loss` parameter to `true`.

Deleted corrupt marker corrupted_FzTSBSuxT7i3Tls_TgwEag from /var/lib/elasticsearchdata/indices/P45vf_YQRhqjfwLMUvSqDw/0/index/
```

### 运行工具之后

用 `elasticsearch-shard` 丢弃损坏数据时，分片的分配 ID 会变化。重启节点后必须用 cluster reroute API 告诉 Elasticsearch 使用新 ID。`elasticsearch-shard` 命令会显示需要提交的请求。

也可以用 `-h` 选项获取 `elasticsearch-shard` 工具支持的所有选项和参数列表。

最后，可以用 `--truncate-clean-translog` 选项截断分片的 translog，即使它看起来没有损坏。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/shard-tool.html)
