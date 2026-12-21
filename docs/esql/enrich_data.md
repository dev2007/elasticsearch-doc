# 数据充实（ES|QL）（Data enrichment）

ES|QL `ENRICH` 处理命令在查询时把来自一个或多个源索引的数据与 Elasticsearch 充实索引中找到的字段值组合合并在一起。

例如，可以用 `ENRICH` 来：

- 基于已知 IP 地址识别 web 服务或供应商
- 基于产品 ID 把产品信息添加到零售订单
- 基于邮箱地址补充联系人信息

`ENRICH` 与 `LOOKUP JOIN` 类似——两者都帮助你连接数据。在以下情况下应使用 `ENRICH`：

- 充实数据不经常变化
- 可以接受索引期开销
- 可以接受多个匹配合并为多值
- 可以接受仅限于预定义的匹配字段
- 不需要细粒度安全：对特定充实策略或文档与字段级安全没有限制
- 想使用范围或空间关系进行匹配

## ENRICH 命令的工作原理

`ENRICH` 命令用来自 Elasticsearch 索引的数据为表添加新列。它需要几个特殊组件：

### 充实策略（Enrich policy）

用于把正确的充实数据添加到输入表的一组配置选项。

充实策略包含：

- 存储充实数据文档的一个或多个源索引列表
- 决定处理器如何把充实数据匹配到传入文档的策略类型
- 源索引中用于匹配传入文档的匹配字段
- 包含你想添加到传入文档的源索引充实数据的充实字段

创建策略后，必须先**执行**才能使用。执行充实策略会用策略源索引的数据创建一个精简的系统索引，称为**充实索引（enrich index）**。`ENRICH` 命令使用此索引来匹配和充实输入表。

### 源索引（Source index）

存储 `ENRICH` 命令可以添加到输入表的充实数据的索引。可以像普通 Elasticsearch 索引一样创建和管理这些索引。可以在一个充实策略中使用多个源索引，也可以在多个充实策略中使用同一个源索引。

### 充实索引（Enrich index）

与特定充实策略绑定的特殊系统索引。

直接把输入表的行与源索引中的文档匹配可能很慢且资源密集。为了加速，`ENRICH` 命令使用充实索引。

充实索引包含来自源索引的充实数据，但具有一些帮助精简的特殊属性：

- 它们是系统索引，由 Elasticsearch 内部管理，仅供充实处理器和 ES|QL `ENRICH` 命令使用
- 它们始终以 `.enrich-*` 开头
- 它们是只读的，不能直接修改
- 它们经过 force merge 以便快速检索

## 设置充实策略

要开始使用 `ENRICH`，按以下步骤操作：

1. 检查前提条件。
2. 添加充实数据。
3. 创建充实策略。
4. 执行充实策略。
5. 使用充实策略。

设置好充实策略后，可以更新充实数据和更新充实策略。

> `ENRICH` 命令执行多项操作，可能影响查询速度。

### 前提条件

使用充实策略需要：

- 所用任何索引的 `read` 索引权限
- `enrich_user` 内置角色

### 添加充实数据

首先向一个或多个源索引添加文档。这些文档应包含你最终想添加到传入数据的充实数据。

可以像普通 Elasticsearch 索引一样，用文档和索引 API 管理源索引。

也可以设置 Beats（如 Filebeat）自动向源索引发送并索引文档。

### 创建充实策略

向源索引添加充实数据后，用创建充实策略 API 或 Kibana 的 Index Management 创建充实策略。

创建后无法更新或更改充实策略。参见「更新充实策略」。

### 执行充实策略

充实策略创建后，需要用执行充实策略 API 或 Kibana 的 Index Management 执行它，以创建充实索引。

充实索引包含策略源索引的文档。充实索引始终以 `.enrich-*` 开头、只读且经过 force merge。

充实索引只应被充实处理器或 ES|QL `ENRICH` 命令使用。避免将其用于其他目的。

### 使用充实策略

策略执行后，可以用 `ENRICH` 命令充实数据。

以下示例用 `languages_policy` 充实策略为策略中定义的每个充实字段添加新列。匹配使用策略中定义的 `match_field`，要求输入表有同名列（此例为 `language_code`）。`ENRICH` 将根据匹配字段值在充实索引中查找记录：

```esql
ROW language_code = "1"
| ENRICH languages_policy
```

要用与策略中 `match_field` 不同名称的列作为匹配字段，使用 `ON <column-name>`：

```esql
ROW a = "1"
| ENRICH languages_policy ON a
```

默认添加策略中定义的每个充实字段。要显式选择添加的充实字段，使用 `WITH <field1>, <field2>, ...`：

```esql
ROW a = "1"
| ENRICH languages_policy ON a WITH language_name
```

用 `WITH new_name=<field1>` 重命名添加的列：

```esql
ROW a = "1"
| ENRICH languages_policy ON a WITH name = language_name
```

> 发生名称冲突时，新创建的列会覆盖现有列。

## 更新充实索引

充实索引创建后无法更新或向其索引文档。应改为更新源索引并再次执行充实策略——这会从更新后的源索引创建新的充实索引。之前的充实索引会由延迟维护任务删除，默认每 15 分钟执行一次。

## 更新充实策略

创建后无法更新或更改充实策略。可以改为：

1. 创建并执行新的充实策略。
2. 在任何使用中的充实处理器或 ES|QL 查询中，用新充实策略替换之前的充实策略。
3. 用删除充实策略 API 或 Kibana 的 Index Management 删除之前的充实策略。

## 充实策略类型与限制

ES|QL `ENRICH` 命令支持全部三种充实策略类型：

- **`geo_match`** — 基于 `geo_shape` 查询把充实数据匹配到传入文档。示例参见「基于地理位置充实数据」。
- **`match`** — 基于 term 查询把充实数据匹配到传入文档。示例参见「基于精确值充实数据」。
- **`range`** — 基于 term 查询把传入文档中的数字、日期或 IP 地址匹配到充实索引中的范围。示例参见「通过把值匹配到范围充实数据」。

三种策略类型都受支持，但有一些限制：

- `geo_match` 充实策略类型只支持 `intersects` 空间关系。
- `ENRICH` 命令中的 `match_field` 必须是正确的类型。例如充实策略为 `geo_match` 类型时，`ENRICH` 命令中的 `match_field` 必须是 `geo_point` 或 `geo_shape` 类型。同样，`range` 充实策略要求 `match_field` 为 `integer`、`long`、`date` 或 `ip` 类型（取决于原始充实索引中范围字段的类型）。
- 但当 `match_field` 为 `keyword` 类型时，此约束对 `range` 策略放宽：字段值将在查询执行期间逐行解析。任何值解析失败时，该行的输出值将设为 null，产生适当的警告，查询继续执行。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-enrich-data.html)
