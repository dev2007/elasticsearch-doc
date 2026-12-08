# 比较操作符（Comparison Operators）

用于把一个表达式与一个或多个表达式比较的布尔操作符。

## 相等（=）

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no = 10000 LIMIT 5;
```

## 空安全相等（`<=>`）

```sql
SELECT 'elastic' <=> null AS "equals";
```

```text
    equals
---------------
false
```

```sql
SELECT null <=> null AS "equals";
```

```text
    equals
---------------
true
```

## 不等（`<>` 或 `!=`）

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no <> 10000 ORDER BY emp_no LIMIT 5;
```

## 比较（`<`、`<=`、`>`、`>=`）

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no < 10003 ORDER BY emp_no LIMIT 5;
```

## BETWEEN

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no BETWEEN 9990 AND 10003 ORDER BY emp_no;
```

## IS NULL / IS NOT NULL

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no IS NOT NULL AND gender IS NULL;
```

## IN (`<value1>`, `<value2>`, ...)

```sql
SELECT last_name l FROM "test_emp" WHERE emp_no IN (10000, 10001, 10002, 999) ORDER BY emp_no LIMIT 5;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-operators.html)
