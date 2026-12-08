# 可变宽度直方图聚合（Variable width histogram aggregation）

这是一种类似于直方图聚合的多桶聚合。但它不指定每个桶的宽度，而是提供一个目标桶数，桶间隔会根据文档分布动态确定。该算法使用简单的一次遍历文档聚类算法，目标是使桶质心之间的距离较小。与其他多桶聚合不同，桶间隔不一定是均匀宽度。

返回的桶数始终小于或等于目标桶数。

## 示例

请求目标为 2 个桶：

```bash
POST /sales/_search?size=0
{
  "aggs": {
    "prices": {
      "variable_width_histogram": {
        "field": "price",
        "buckets": 2
      }
    }
  }
}
```

响应：

```json
{
  "aggregations": {
    "prices": {
      "buckets": [
        {
          "min": 10.0,
          "key": 30.0,
          "max": 50.0,
          "doc_count": 2
        },
        {
          "min": 150.0,
          "key": 185.0,
          "max": 200.0,
          "doc_count": 5
        }
      ]
    }
  }
}
```

:::note 提示
该聚合目前不能嵌套在任何从多个桶收集数据的聚合之下。
:::

## 聚类算法（Clustering algorithm）

每个分片获取前 `initial_buffer` 个文档并存储在内存中。一旦缓冲区满，这些文档会被排序，并线性划分为 `3/4 * shard_size` 个桶。接下来，每个剩余文档要么被收集到最近的桶中，要么在它距离所有现有桶都较远时放入一个新桶。每个分片最多创建 `shard_size` 个桶。

在归约（reduce）步骤中，协调节点按质心对所有分片的桶进行排序。然后反复合并质心最近的两个桶，直到达到目标桶数。这种合并过程是一种凝聚层次聚类（agglomerative hierarchical clustering）。

一个分片可以返回少于 `shard_size` 个桶，但不能返回更多。

## 参数

- `field`

  （必需，字符串）用于分桶的字段，例如 `price`。

- `buckets`

  （可选，整数）目标桶数。返回的桶数小于或等于该值。默认值为 `10`。

- `shard_size`

  （可选，整数）协调节点向每个分片请求的桶数。较高的 `shard_size` 会让每个分片生成更小的桶，从而减少归约步骤后桶重叠的可能性。增加 `shard_size` 会提高直方图准确性，但也会增加计算成本，因为分片上需要管理更大的优先队列，且节点与客户端之间传输的数据也会更大。默认值为 `buckets * 50`。

- `initial_buffer`

  （可选，整数）用于指定在运行初始分桶算法之前，每个分片会在内存中存储的单个文档数量。桶分布由这批 `initial_buffer` 文档样本决定。较高的 `initial_buffer` 会占用更多内存，但会得到更具代表性的聚类。默认值为 `min(10 * shard_size, 50000)`。

## 桶边界是近似值（Bucket bounds are approximate）

在归约步骤中，主节点持续合并质心最近的两个桶。如果两个桶的边界重叠但质心相距较远，它们可能不会被合并。因此，归约后某些区间的最大值 `max` 可能大于后续桶的最小值 `min`。为减少该错误的影响，当出现这种重叠时，两个区间之间的边界会被调整为 `(max + min) / 2`。

## 桶边界对异常值非常敏感

桶边界对异常值非常敏感。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/search-aggregations-bucket-variablewidthhistogram-aggregation.html)
