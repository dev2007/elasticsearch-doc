# 逻辑操作符（Logical Operators）

用于对一个或两个表达式求值的布尔操作符。

## AND

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no > 10000 AND emp_no < 10005 ORDER BY emp_no LIMIT 5;
```

## OR

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no < 10003 OR emp_no = 10005 ORDER BY emp_no LIMIT 5;
```

## NOT

```sql
SELECT last_name l FROM "test_emp" WHERE NOT emp_no = 10000 LIMIT 5;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-operators-logical.html)
