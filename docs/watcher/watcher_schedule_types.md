# Schedule types（调度类型）

Watcher 支持以下调度类型。

## 固定间隔（interval）

按固定时间单位重复触发，例如 `10s`、`5m`、`1h`。

```json
"schedule": {
  "interval": "5m"
}
```

## Cron 表达式（cron）

使用 cron 表达式定义复杂计划，例如：

```json
"schedule": {
  "cron": "0 0 12 * * ?"
}
```

## 每年（yearly）

```json
"schedule": {
  "yearly": true
}
```

## 每月（monthly）

```json
"schedule": {
  "monthly": true
}
```

## 每周（weekly）

```json
"schedule": {
  "weekly": true
}
```

## 每天（daily）

```json
"schedule": {
  "daily": true
}
```

## 单次（once）

```json
"schedule": {
  "once": "2099-01-01T00:00:00Z"
}
```

调度类型决定监控何时进入执行队列。实际执行时间与计划时间之间可能有短暂延迟。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/_schedule_types.html)
