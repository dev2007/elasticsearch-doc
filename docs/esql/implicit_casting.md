# ES|QL 隐式类型转换（ES|QL implicit casting）

用户经常会在查询中以简单字符串的形式输入 date、date_period、time_duration、ip 或 version，用于谓词、函数或表达式。ES|QL 提供了类型转换函数来显式地将这些字符串转换为所需的数据类型。

如果没有隐式类型转换，当字符串字面量与其被赋值或比较的目标数据类型不匹配时，用户必须在查询中显式编写这些 `to_X` 函数。下面是一个使用 `to_datetime` 显式执行数据类型转换的示例：

```esql
FROM employees
| EVAL dd_ns1=date_diff("day", to_datetime("2023-12-02T11:00:00.00Z"), birth_date)
| SORT emp_no
| KEEP dd_ns1
| LIMIT 1
```

## 隐式类型转换示例

隐式类型转换会自动将字符串字面量转换为目标数据类型。这使用户能够在查询中为 date、date_period、time_duration、ip 和 version 等类型指定字符串值。

第一个查询可以不调用 `to_datetime` 函数来编写，如下所示：

```esql
FROM employees
| EVAL dd_ns1=date_diff("day", "2023-12-02T11:00:00.00Z", birth_date)
| SORT emp_no
| KEEP dd_ns1
| LIMIT 1
```

## 支持隐式类型转换的操作

下表详细列出了哪些 ES|QL 操作针对不同数据类型支持隐式类型转换。

|                              | 标量函数 | 操作符 | 分组函数 | 聚合函数 |
|------------------------------|-----------------|-----------|-------------------|--------------------|
| DATE                         | Y               | Y         | Y                 | N                  |
| DATE_PERIOD/TIME_DURATION    | Y               | N         | Y                 | N                  |
| IP                           | Y               | Y         | Y                 | N                  |
| VERSION                      | Y               | Y         | Y                 | N                  |
| BOOLEAN                      | Y               | Y         | Y                 | N                  |

标量函数（ScalarFunctions）包括：

* 条件函数和表达式
* 日期和时间函数
* IP 函数

操作符（Operators）包括：

* 二元操作符
* 一元操作符
* IN

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/esql-implicit-casting.html)
