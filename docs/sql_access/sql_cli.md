# SQL CLI

Elasticsearch 在 `bin` 目录中附带了运行 SQL CLI 的脚本：

```sh
$ ./bin/elasticsearch-sql-cli
```

可以将要连接的 Elasticsearch 实例 URL 作为第一个参数传入：

```sh
$ ./bin/elasticsearch-sql-cli https://some.server:9200
```

如果集群启用了安全功能，可以以 `username:password@host_name:port` 形式向 SQL CLI 传入用户名和密码：

```sh
$ ./bin/elasticsearch-sql-cli https://sql_user:strongpassword@some.server:9200
```

CLI 启动后，可以使用 Elasticsearch 支持的任何查询：

```sql
sql> SELECT * FROM library WHERE page_count > 500 ORDER BY page_count DESC;
     author      |        name        |  page_count   | release_date
-----------------+--------------------+---------------+---------------
Peter F. Hamilton|Pandora's Star      |768            |1078185600000
Vernor Vinge     |A Fire Upon the Deep|613            |707356800000
Frank Herbert    |Dune                |604            |-144720000000
Alastair Reynolds|Revelation Space    |585            |953078400000
James S.A. Corey |Leviathan Wakes     |561            |1306972800000
```

包含 SQL CLI 的 jar 是一个独立的 Java 应用程序，脚本只是启动它。可以把它移到其他机器上使用，而无需在那些机器上安装 Elasticsearch。如果没有现成的脚本文件，可以用类似下面的命令启动 SQL CLI：

```sh
$ ./java -jar [PATH_TO_CLI_JAR]/elasticsearch-sql-cli-[VERSION].jar https://some.server:9200
```

或者：

```sh
$ ./java -cp [PATH_TO_CLI_JAR]/elasticsearch-sql-cli-[VERSION].jar org.elasticsearch.xpack.sql.cli.Cli https://some.server:9200
```

jar 名称会因 Elasticsearch 版本而异（例如 `elasticsearch-sql-cli-7.3.2.jar`），因此示例中使用通用的 `VERSION`。此外，如果不是在 SQL CLI jar 所在目录运行命令，还需要提供完整路径。

## CLI 命令

除了 SQL 查询，CLI 还可以执行一些特定命令：

### `allow_partial_search_results`

`allow_partial_search_results = <boolean>`（默认 `false`）。若为 true，当出现分片请求超时或分片故障时返回部分结果；若为 false，则返回错误且不返回部分结果。

```sql
sql> allow_partial_search_results = true;
allow_partial_search_results set to true
```

### `fetch_size`

`fetch_size = <number>`（默认 `1000`）。允许更改查询执行时每次抓取的大小。每次抓取之间由抓取分隔符（如果显式设置）分隔。

```sql
sql> fetch_size = 2000;
fetch size set to 2000
```

### `fetch_separator`

`fetch_separator = <string>`（默认为空字符串）。允许更改抓取之间的分隔字符串。

```sql
sql> fetch_separator = "---------------------";
fetch separator set to "---------------------"
```

### `lenient`

`lenient = <boolean>`（默认 `false`）。若为 false，Elasticsearch SQL 对包含数组值的字段返回错误；若为 true，则返回数组中的第一个值，但不保证结果一致。

```sql
sql> lenient = true;
lenient set to true
```

### `info`

返回服务器信息。

```sql
sql> info;
Node:mynode Cluster:elasticsearch Version:8.3
```

### `exit`

关闭 CLI。

```sql
sql> exit;
Bye!
```

### `cls`

清屏。

```sql
sql> cls;
```

### `logo`

打印 Elastic 徽标。

```sql
sql> logo;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-cli.html)
