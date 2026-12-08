# 响应数据格式（Response Data Formats）

文本格式便于人类阅读，而计算机更喜欢结构化的内容。

Elasticsearch SQL 可以按以下格式返回数据，可通过 URL 中的 `format` 属性或 `Accept` HTTP 请求头设置：

URL 参数优先于 `Accept` HTTP 请求头。如果两者都未指定，则响应采用与请求相同的格式。

| format | `Accept` HTTP 请求头 | 描述 |
|---|---|---|
| **可读格式** | | |
| `csv` | `text/csv` | 逗号分隔值（Comma-separated values） |
| `json` | `application/json` | JSON（JavaScript Object Notation）可读格式 |
| `tsv` | `text/tab-separated-values` | 制表符分隔值（Tab-separated values） |
| `txt` | `text/plain` | 类似 CLI 的表示形式 |
| `yaml` | `application/yaml` | YAML（YAML Ain't Markup Language）可读格式 |
| **二进制格式** | | |
| `cbor` | `application/cbor` | CBOR（Concise Binary Object Representation，简明二进制对象表示） |
| `smile` | `application/smile` | Smile，一种类似 CBOR 的二进制数据格式 |

`csv` 格式接受一个格式化用的 URL 查询属性 `delimiter`，用于指定分隔 CSV 值的字符。默认是逗号（`,`），且不能取以下值：双引号（`"`）、回车符（`\r`）和换行符（`\n`）。也不能使用制表符（`\t`），此时应使用 `tsv` 格式。

## CSV

```http
POST /_sql?format=csv
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

返回：

```text
author,name,page_count,release_date
Peter F.Hamilton,Pandora's Star,768,2004-03-02T00:00:00.000Z
Vernor Vinge,A Fire Upon the Deep,613,1992-06-01T00:00:00.000Z
Frank Herbert,Dune,604,1965-06-01T00:00:00.000Z
Alastair Reynolds,Revelation Space,585,2000-03-15T00:00:00.000Z
James S.A. Corey,Leviathan Wakes,561,2011-06-02T00:00:00.000Z
```

使用自定义分隔符：

```http
POST /_sql?format=csv&delimiter=%3b
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

返回：

```text
author;name;page_count;release_date
Peter F.Hamilton;Pandora's Star;768;2004-03-02T00:00:00.000Z
Vernor Vinge;A Fire Upon the Deep;613;1992-06-01T00:00:00.000Z
Frank Herbert;Dune;604;1965-06-01T00:00:00.000Z
Alastair Reynolds;Revelation Space;585;2000-03-15T00:00:00.000Z
James S.A. Corey;Leviathan Wakes;561;2011-06-02T00:00:00.000Z
```

## JSON

```http
POST /_sql?format=json
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

返回：

```json
{"columns":[{"name":"author","type":"text"},{"name":"name","type":"text"},{"name":"page_count","type":"short"},{"name":"release_date","type":"datetime"}],"rows":[["Peter F. Hamilton","Pandora's Star",768,"2004-03-02T00:00:00.000Z"],["Vernor Vinge","A Fire Upon the Deep",613,"1992-06-01T00:00:00.000Z"],["Frank Herbert","Dune",604,"1965-06-01T00:00:00.000Z"],["Alastair Reynolds","Revelation Space",585,"2000-03-15T00:00:00.000Z"],["James S.A. Corey","Leviathan Wakes",561,"2011-06-02T00:00:00.000Z"]],"cursor":"sDXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAEWWWdrRlVfSS1TbDYtcW9lc1FJNmlYdw==:BAFmBmF1dGhvcgFmBG5hbWUBZgpwYWdlX2NvdW50AWYMcmVsZWFzZV9kYXRl+v///w8="}
```

## TSV

```http
POST /_sql?format=tsv
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

返回：

```text
author	name	page_count	release_date
Peter F.HamiltonPandora's Star	768	2004-03-02T00:00:00.000Z
Vernor Vinge	A Fire Upon the Deep	613	1992-06-01T00:00:00.000Z
Frank Herbert	Dune	604	1965-06-01T00:00:00.000Z
Alastair Reynolds	Revelation Space	585	2000-03-15T00:00:00.000Z
James S.A. Corey	Leviathan Wakes	561	2011-06-02T00:00:00.000Z
```

## TXT

```http
POST /_sql?format=txt
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

返回：

```text
     author      |        name        |  page_count   |      release_date
-----------------+--------------------+---------------+------------------------
Peter F.Hamilton|Pandora's Star      |768            |2004-03-02T00:00:00.000Z
Vernor Vinge     |A Fire Upon the Deep|613            |1992-06-01T00:00:00.000Z
Frank Herbert    |Dune                |604            |1965-06-01T00:00:00.000Z
Alastair Reynolds|Revelation Space    |585            |2000-03-15T00:00:00.000Z
James S.A. Corey |Leviathan Wakes     |561            |2011-06-02T00:00:00.000Z
```

## YAML

```http
POST /_sql?format=yaml
{
  "query": "SELECT * FROM library ORDER BY page_count DESC",
  "fetch_size": 5
}
```

返回：

```yaml
columns:
- name: "author"
  type: "text"
- name: "name"
  type: "text"
- name: "page_count"
  type: "short"
- name: "release_date"
  type: "datetime"
rows:
- - "Peter F. Hamilton"
  - "Pandora's Star"
  - 768
  - "2004-03-02T00:00:00.000Z"
- - "Vernor Vinge"
  - "A Fire Upon the Deep"
  - 613
  - "1992-06-01T00:00:00.000Z"
- - "Frank Herbert"
  - "Dune"
  - 604
  - "1965-06-01T00:00:00.000Z"
- - "Alastair Reynolds"
  - "Revelation Space"
  - 585
  - "2000-03-15T00:00:00.000Z"
- - "James S.A. Corey"
  - "Leviathan Wakes"
  - 561
  - "2011-06-02T00:00:00.000Z"
cursor: "sDXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAEWWWdrRlVfSS1TbDYtcW9lc1FJNmlYdw==:BAFmBmF1dGhvcgFmBG5hbWUBZgpwYWdlX2NvdW50AWYMcmVsZWFzZV9kYXRl+v///w8="
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-rest-format.html)
