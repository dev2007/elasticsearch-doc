# elasticsearch-croneval

## 语法

```text
bin/elasticsearch-croneval <expression>
[-c, --count <integer>] [-h, --help]
([-s, --silent] | [-v, --verbose])
```

## 描述

该命令用于验证你的 cron 表达式对 Elasticsearch 是否有效并产生预期结果。

该命令位于 `$ES_HOME/bin` 目录。

## 参数

| 参数 | 描述 |
|---|---|
| `-c, --count <Integer>` | 该表达式未来将触发的次数。默认值 `10`。 |
| `-d, --detail` | 显示无效 cron 表达式的详细信息。表达式无效时将打印堆栈跟踪。 |
| `-h, --help` | 返回所有命令参数。 |
| `-s, --silent` | 显示最少输出。 |
| `-v, --verbose` | 显示详细输出。 |

## 示例

如果 cron 表达式有效，以下命令显示该计划未来 20 次触发的时间：

```bash
bin/elasticsearch-croneval "0 0/1 * * * ?" -c 20
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/elasticsearch-croneval.html)
