# Transform 的 Painless 示例（Painless examples for transforms）

## 用 scripted metric 聚合获取 top hits

可以用 `scripted_metric` 聚合保存时间戳最新的文档：

```json
"aggregations": {
  "latest_doc": {
    "scripted_metric": {
      "init_script": "state.timestamp_latest = 0L; state.last_doc = ''",
      "map_script": """
        def current_date = doc['@timestamp'].getValue().toInstant().toEpochMilli();
        if (current_date > state.timestamp_latest) {
          state.timestamp_latest = current_date;
          state.last_doc = newHashMap(params['_source']);
        }
      """,
      "combine_script": "return state",
      "reduce_script": """
        def last_doc = '';
        def timestamp_latest = 0L;
        for (s in states) {
          if (s.timestamp_latest > timestamp_latest) {
            timestamp_latest = s.timestamp_latest;
            last_doc = s.last_doc;
          }
        }
        return last_doc
      """
    }
  }
}
```

也可以把脚本拆成存储脚本以便复用。先创建四个脚本：

```http
POST _scripts/last-value-map-init
{"script":{"lang":"painless","source":"state.timestamp_latest = 0L; state.last_value = ''"}}
```

```http
POST _scripts/last-value-map
{"script":{"lang":"painless","source":"def current_date = doc['@timestamp'].getValue().toInstant().toEpochMilli(); if (current_date > state.timestamp_latest) { state.timestamp_latest = current_date; state.last_value = doc[params['key']].value; }"}}
```

```http
POST _scripts/last-value-combine
{"script":{"lang":"painless","source":"return state"}}
```

```http
POST _scripts/last-value-reduce
{"script":{"lang":"painless","source":"def last_value = ''; def timestamp_latest = 0L; for (s in states) { if (s.timestamp_latest > timestamp_latest) { timestamp_latest = s.timestamp_latest; last_value = s.last_value; } } return last_value"}}
```

然后在聚合中引用这些脚本 ID：

```json
"aggregations": {
  "latest_value": {
    "scripted_metric": {
      "init_script": {"id": "last-value-map-init"},
      "map_script": {"id": "last-value-map", "params": {"key": "field_with_last_value"}},
      "combine_script": {"id": "last-value-combine"},
      "reduce_script": {"id": "last-value-reduce"}
    }
  }
}
```

## 用聚合获取时间特征

可以用脚本从时间戳提取小时、月份等时间特征：

```json
"aggregations": {
  "avg_hour_of_day": {
    "avg": {
      "script": {
        "source": "ZonedDateTime date = doc['@timestamp'].value; return date.getHour();"
      }
    }
  },
  "avg_month_of_year": {
    "avg": {
      "script": {
        "source": "ZonedDateTime date = doc['@timestamp'].value; return date.getMonthValue();"
      }
    }
  }
}
```

## 用 bucket script 获取持续时间

下例用 `max` 和 `min` 聚合得到时间范围，再用 `bucket_script` 计算时长：

```http
PUT _transform/data_log
{
  "source": {"index": "kibana_sample_data_logs"},
  "dest": {"index": "data-logs-by-client"},
  "pivot": {
    "group_by": {
      "machine.os": {"terms": {"field": "machine.os.keyword"}},
      "machine.ip": {"terms": {"field": "clientip"}}
    },
    "aggregations": {
      "time_frame.lte": {"max": {"field": "timestamp"}},
      "time_frame.gte": {"min": {"field": "timestamp"}},
      "time_length": {
        "bucket_script": {
          "buckets_path": {
            "min": "time_frame.gte.value",
            "max": "time_frame.lte.value"
          },
          "script": "params.max - params.min"
        }
      }
    }
  }
}
```

## 用 scripted metric 聚合统计 HTTP 响应

可以按错误、成功和其他类别统计 HTTP 响应码：

```json
"aggregations": {
  "responses.counts": {
    "scripted_metric": {
      "init_script": "state.responses = ['error': 0L, 'success': 0L, 'other': 0L]",
      "map_script": """
        def code = doc['response.keyword'].value;
        if (code.startsWith('5') || code.startsWith('4')) {
          state.responses.error += 1;
        } else if (code.startsWith('2')) {
          state.responses.success += 1;
        } else {
          state.responses.other += 1;
        }
      """,
      "combine_script": "state.responses",
      "reduce_script": """
        def counts = ['error': 0L, 'success': 0L, 'other': 0L];
        for (responses in states) {
          counts.error += responses['error'];
          counts.success += responses['success'];
          counts.other += responses['other'];
        }
        return counts;
      """
    }
  }
}
```

## 用 scripted metric 聚合比较索引

可以比较两个索引中相同唯一 ID 的文档是否一致：

```http
POST _transform/_preview
{
  "id": "index_compare",
  "source": {
    "index": ["index1", "index2"],
    "query": {"match_all": {}}
  },
  "dest": {"index": "compare"},
  "pivot": {
    "group_by": {
      "unique-id": {"terms": {"field": "<unique-id-field>"}}
    },
    "aggregations": {
      "compare": {
        "scripted_metric": {
          "map_script": "state.doc = new HashMap(params['_source'])",
          "combine_script": "return state",
          "reduce_script": """
            if (states.size() != 2) { return "count_mismatch" }
            if (states.get(0).equals(states.get(1))) { return "match" }
            else { return "mismatch" }
          """
        }
      }
    }
  }
}
```

## 用 scripted metric 聚合获取 Web 会话详情

可以按会话 ID 分组，收集每个会话的时间戳、URL 和 referrer，并在 reduce 阶段排序后计算首次/末次时间、持续时间、入口页、退出页和首个 referrer。这种方法适合需要保留会话内多个事件细节的场景。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/transform-painless-examples.html)
