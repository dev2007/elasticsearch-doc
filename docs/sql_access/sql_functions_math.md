# 数学函数（Mathematical Functions）

## 数值函数

### `ABS`

**语法**：`ABS(numberExp)`　**输入**：数值表达式，为 `null` 时返回 `null`　**输出**：与输入相同的类型　**描述**：返回输入的绝对值。

```sql
SELECT ABS(-123.4) AS abs;
```

### `ACOS`

**语法**：`ACOS(valExp)`　**输入**：数值表达式，值必须在 -1 到 1 之间　**输出**：double　**描述**：返回输入值的反余弦（以弧度表示）。

### `ASIN`

**语法**：`ASIN(valExp)`　**输入**：数值表达式，值必须在 -1 到 1 之间　**输出**：double　**描述**：返回输入值的反正弦。

### `ATAN`

**语法**：`ATAN(valExp)`　**输入**：数值表达式　**输出**：double　**描述**：返回输入值的反正切。

### `ATAN2`

**语法**：`ATAN2(yExp, xExp)`　**输入**：两个数值表达式　**输出**：double　**描述**：返回 y/x 的反正切，考虑象限。

### `CBRT`

**语法**：`CBRT(valExp)`　**输入**：数值表达式　**输出**：double　**描述**：返回输入值的立方根。

### `CEIL`, `CEILING`

**语法**：`CEIL(valExp)`　**输入**：数值表达式　**输出**：与输入相同的类型　**描述**：返回不小于输入值的最小整数。`CEILING` 是别名。

```sql
SELECT CEIL(1.2) AS ceil;
```

### `COS`

**语法**：`COS(valExp)`　**输入**：数值表达式（弧度）　**输出**：double　**描述**：返回输入值的余弦。

### `COSH`

**语法**：`COSH(valExp)`　**输入**：数值表达式　**输出**：double　**描述**：返回输入值的双曲余弦。

### `COT`

**语法**：`COT(valExp)`　**输入**：数值表达式（弧度）　**输出**：double　**描述**：返回输入值的余切。

### `DEGREES`

**语法**：`DEGREES(valExp)`　**输入**：数值表达式（弧度）　**输出**：double　**描述**：把弧度转换为度。

### `E`

**语法**：`E()`　**输入**：无　**输出**：double　**描述**：返回欧拉常数 e。

```sql
SELECT E();
```

### `EXP`, `EXPM1`

**语法**：`EXP(valExp)`　**输入**：数值表达式　**输出**：double　**描述**：返回 e 的 valExp 次幂。`EXPM1` 返回 `EXP(valExp)-1`。

### `FLOOR`

**语法**：`FLOOR(valExp)`　**输入**：数值表达式　**输出**：与输入相同的类型　**描述**：返回不大于输入值的最大整数。

```sql
SELECT FLOOR(-1.2) AS floor;
```

### `LOG`, `LOG10`

**语法**：`LOG(x)`, `LOG(x, base)`　**输入**：数值表达式，`x > 0`　**输出**：double　**描述**：`LOG(x[, base])` 返回以 `base` 为底的对数，未指定底时返回自然对数；`LOG10(x)` 返回以 10 为底的对数。

```sql
SELECT LOG(100, 10) AS log;
```

### `MOD`

**语法**：`MOD(y, x)`　**输入**：两个数值表达式　**输出**：与输入相同的类型　**描述**：返回 y 除以 x 的余数，等价于 `%` 操作符。

```sql
SELECT MOD(-3, 2) AS mod;
```

### `PI`

**语法**：`PI()`　**输入**：无　**输出**：double　**描述**：返回圆周率 π。

```sql
SELECT PI();
```

### `POWER`

**语法**：`POWER(base, exponent)`　**输入**：两个数值表达式　**输出**：double　**描述**：返回 base 的 exponent 次幂。

```sql
SELECT POWER(2, 3) AS power;
```

### `RADIANS`

**语法**：`RADIANS(degrees)`　**输入**：数值表达式（度）　**输出**：double　**描述**：把度转换为弧度。

### `RAND`, `RANDOM`

**语法**：`RAND()`, `RAND(seed)`　**输入**：无，或整数种子　**输出**：double（范围 0 到 1）　**描述**：返回伪随机数。`RANDOM` 是别名。

```sql
SELECT RAND(), RAND(5), RANDOM();
```

### `ROUND`

**语法**：`ROUND(exp[, scale])`　**输入**：数值表达式及可选的整数小数位数　**输出**：与输入相同的类型　**描述**：把值舍入到最接近的整数或指定的小数位数。

```sql
SELECT ROUND(1.2), ROUND(-1.2), ROUND(1.23, 1), ROUND(1, 2);
```

### `SIGN`, `SIGNUM`

**语法**：`SIGN(numberExp)`　**输入**：数值表达式　**输出**：integer（-1、0、1）　**描述**：返回数值的符号。`SIGNUM` 是别名。

```sql
SELECT SIGN(-10), SIGN(0), SIGN(10);
```

### `SIN`

**语法**：`SIN(valExp)`　**输入**：数值表达式（弧度）　**输出**：double　**描述**：返回输入值的正弦。

### `SINH`

**语法**：`SINH(valExp)`　**输入**：数值表达式　**输出**：double　**描述**：返回输入值的双曲正弦。

### `SQRT`

**语法**：`SQRT(valExp)`　**输入**：数值表达式，必须非负　**输出**：double　**描述**：返回输入值的平方根。

```sql
SELECT SQRT(16) AS sqrt;
```

### `TAN`

**语法**：`TAN(valExp)`　**输入**：数值表达式（弧度）　**输出**：double　**描述**：返回输入值的正切。

### `TRUNC`, `TRUNCATE`

**语法**：`TRUNC(exp[, scale])`　**输入**：数值表达式及可选的整数小数位数　**输出**：与输入相同的类型　**描述**：把值截断到指定的小数位数，`scale` 为 0 时截断为整数。`TRUNCATE` 是别名。

```sql
SELECT TRUNC(1.296, 2) AS trunc;
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/sql-functions-math.html)
