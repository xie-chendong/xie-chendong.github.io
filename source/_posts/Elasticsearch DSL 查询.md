---
title: "Elasticsearch DSL 查询"
description: "从 DSL 的请求骨架和结果结构讲起，用 tb_shop 店铺索引跑通全文检索、精确查询、地理查询、布尔组合、排序分页高亮和三类聚合，并纠正容易写错的字段名与嵌套位置。"
date: 2026-12-06
tags: [ElasticSearch]
categories:
  - 中间件
  - ElasticSearch
---

# Elasticsearch DSL 查询

## 1. 从"按 id 取"到"按条件搜"

前两篇里查文档一直是 `GET /索引名/_doc/1`，也就是按 id 精确取一条。真实的搜索页不是这样工作的：用户输入"茶餐厅"，系统要在**所有文档里挑出匹配的那些，还要按相关度排好序**。这件事交给 Elasticsearch（下文简称 ES）的 DSL（Domain Specific Language）查询来做。

所有查询都发到 `_search` 端点，骨架只有一层：

```json
GET /索引名/_search
{
  "query": {
    "查询类型": {
      "查询条件": "条件值"
    }
  }
}
```

最松的查询是 `match_all`，不设条件，命中索引里全部文档：

```json
GET /索引名/_search
{
  "query": {
    "match_all": {}
  }
}
```

DSL 的查询类型分两大类：

- **叶子查询**：在某个字段里查某个值，是最小查询单元，很少单独用在业务里；
- **复合查询**：把多个叶子查询按逻辑组合起来，比如"标题含餐厅 **且** 均价 60~90 **且** 地区是大关"。

和 SQL 的对应关系先有个数，后面逐个展开：

| SQL | DSL |
|---|---|
| `SELECT * FROM t WHERE name LIKE '%餐厅%'` | `match` / `multi_match` |
| `WHERE area = '大关'` | `term` / `terms` |
| `WHERE price BETWEEN 60 AND 90` | `range` |
| `WHERE a = 1 AND b = 2` | `bool.must` / `bool.filter` |
| `ORDER BY price` / `LIMIT 10, 5` | `sort` / `from` + `size` |
| `GROUP BY brand` + `AVG(price)` | `terms` 聚合 + 子聚合 `avg` |

## 2. 先学会读返回结果

不管查询多复杂，返回结果的骨架是固定的，先认识它：

![match_all 的返回骨架：took 23 毫秒，timed_out 为 false，_shards 里 total 1、successful 1、skipped 0、failed 0，hits.total 的 value 为 14、relation 为 eq，max_score 为 1.0，hits 数组里是命中的文档](/images/es-dsl/image-20251206200851159.png)

| 字段 | 含义 |
|---|---|
| `took` | 本次查询在集群内部消耗的毫秒数，不含网络传输时间 |
| `timed_out` | 是否超时。布尔值，**不是** `time_out`，超时后仍是部分结果而不是报错 |
| `_shards` | 参与查询的分片：`total` 总数、`successful` 成功、`skipped` 被跳过（无匹配数据）、`failed` 失败 |
| `hits.total.value` | 命中的文档总数 |
| `hits.total.relation` | `value` 和真实总数的关系：`eq` 表示精确相等，`gte` 表示"至少这么多" |
| `hits.max_score` | 本次命中的最高相关度分 |
| `hits.hits` | 命中的文档数组，每个元素带 `_id`、`_score`、`_source` |

这里有两个容易被忽略的点：

**`relation` 为什么会出现 `gte`**：ES 默认只统计前 10000 条（`track_total_hits` 默认为 10000），超过就提前停止计数并返回 `gte`。要精确总数，在请求里加 `"track_total_hits": true`，代价是大索引上的多一次全量计数。

**为什么最多只有 10000 条**：`from + size` 不能超过 `index.max_result_window`（默认 10000）。这是深分页的硬限制，翻到很深的页要用 `search_after` 而不是加大 `from`，后面第 7 节展开。

## 3. 全文检索：match 与 multi_match

`match` 是搜索框最常用的查询：**先对用户输入分词，再拿分出来的词去倒排索引里找**。所以它和 SQL 的 `LIKE` 有本质区别——`LIKE '%茶餐厅%'` 要求字符连续，而 `match` 只要词条命中。

在 `tb_shop` 索引里搜"茶餐厅"：

![GET /tb_shop/_search 请求：query.match 下 name 字段的值为"茶餐厅"](/images/es-dsl/image-20251206210433880.png)

```json
GET /tb_shop/_search
{
  "query": {
    "match": {
      "name": "茶餐厅"
    }
  }
}
```

"茶餐厅"被分词器切成"茶"、"餐厅"这类词条，于是命中了**两条**记录，而不是一条：

![命中结果一：_id 为 1，_score 为 5.5305347，_source 里 name 是"104茶餐厅"](/images/es-dsl/image-20251206210625276.png)

![命中结果二：_id 为 3，_score 为 1.9070895，_source 里 name 是"新白鹿餐厅(运河上街店)"](/images/es-dsl/image-20251206210641727.png)

第二条名字里根本没有"茶餐厅"三个连续的字，但它含"餐厅"这个分词结果，所以也被召回。这就是全文检索的行为：**召回率优先，排序兜底**。

排序靠的就是 `_score`（相关度分）。两个文档分别拿到 5.53 和 1.91：`104茶餐厅` 命中的词条更多、词频更集中，分数自然高。ES 7 起默认用 BM25 算法算分，它会综合"词条在文档里出现几次"和"这个词在全库里有多罕见"，罕见词贡献更高。

如果要同时搜多个字段，用 `multi_match`：

```json
GET /tb_shop/_search
{
  "query": {
    "multi_match": {
      "query": "茶餐厅",
      "fields": ["name", "address"]
    }
  }
}
```

`fields` 里可以给字段加权，`name^2` 表示 name 的分数翻倍；也可以写通配符 `name*`。代价是**字段越多、查询越慢**，因为它会对每个字段各跑一遍匹配。能确定搜哪个字段时，不要用 `multi_match`。

## 4. 精确查询：term、range、ids

精确查询**不分词**，直接拿值去匹配。适合 keyword、数值、日期、布尔这类"精确值"字段。

### 4.1 term：匹配倒排索引里的词条本身

```json
GET /tb_shop/_search
{
  "query": {
    "term": {
      "area": {
        "value": "大关"
      }
    }
  }
}
```

`term` 的错误用法比正确用法更常见：**它对 `text` 字段传原始短语通常查不到**。原因是 text 字段的倒排索引里存的是分词后的词条，而 `term` 不帮你分词——你传 `"104茶餐厅"`，倒排里只有"104"、"茶"、"餐厅"，自然匹配不上。

所以规则是：

- 要精确匹配整串 → 字段建成 `keyword`，或者用 `city.keyword` 这种子字段；
- 确定要匹配分词后的某个词 → 用 `term` 直接传那个词；
- 让 ES 帮你分词 → 用 `match`，别用 `term`。

### 4.2 ids：按文档 id 批量取

```json
GET /tb_shop/_search
{
  "query": {
    "ids": {
      "values": ["1", "3"]
    }
  }
}
```

它等价于按 id 批量 `GET`，但少了多次网络往返，适合"列表页拿一批 id 再回查详情"的场景。

### 4.3 range：数值与日期范围

```json
GET /tb_shop/_search
{
  "query": {
    "range": {
      "avgPrice": {
        "gte": 60,
        "lte": 90
      }
    }
  }
}
```

四个边界参数：`gt`（大于）、`gte`（大于等于）、`lt`（小于）、`lte`（小于等于）。日期字段还支持日期数学表达式，比如 `"gte": "now-7d/d"` 表示七天前那天的零点，`/d` 是把时间归整到天。

## 5. 地理查询：geo_distance 与 geo_bounding_box

这类查询要求字段的 mapping 是 `geo_point`，能在里面存经纬度。

### 5.1 geo_distance：圆形范围

查"以某点为中心 2 公里内的店铺"：

```json
GET /tb_shop/_search
{
  "query": {
    "geo_distance": {
      "distance": "2km",
      "location": {
        "lat": 30.333422,
        "lon": 120.151505
      }
    }
  }
}
```

`distance` 的单位支持 `km`、`m`、`mi`（英里）、`in`（英寸）等。中心点的写法有两种：上面这种 `{"lat": ..., "lon": ...}` 对象，或者 `"30.333422,120.151505"` 这样的字符串（注意顺序是"纬度,经度"）。

注意 `"location"` 必须换成你索引里真实的字段名，`lat` 是纬度、`lon` 是经度。写反通常不会立刻报错（除非数值超出 ±90 触发"非法纬度"），只会静默查出一堆错数据。

### 5.2 geo_bounding_box：矩形范围

按屏幕地图的可视区域查（左下、右上两个角）：

```json
GET /tb_shop/_search
{
  "query": {
    "geo_bounding_box": {
      "location": {
        "top_left": {
          "lat": 40.73,
          "lon": -74.1
        },
        "bottom_right": {
          "lat": 40.01,
          "lon": -71.12
        }
      }
    }
  }
}
```

一个实用细节：地理查询几乎总是不需要算分（用户只关心"附近有谁"），所以实践中把它放进 `bool.filter` 里，既跳过算分又能利用查询缓存，整体更快。这也是笔记里 `geo_distance` 外面套了一层 `bool.filter` 的原因。

## 6. 复合查询：bool 的四个子句

`bool` 是复合查询里最常用的一个，它把多个子查询按逻辑关系组合，四个子句：

| 子句 | 语义 | 是否算分 |
|---|---|---|
| `must` | 必须匹配 | 算分，影响排序 |
| `filter` | 必须匹配 | 不算分，可利用缓存 |
| `should` | 选择性匹配 | 算分 |
| `must_not` | 必须不匹配 | 不算分 |

一个完整例子：在 `tb_shop` 里搜"餐厅"，要求均价 60~90、地区是大关：

```json
GET /tb_shop/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "name": "餐厅" } }
      ],
      "filter": [
        { "range": { "avgPrice": { "gte": 60, "lte": 90 } } },
        { "term": { "area": "大关" } }
      ]
    }
  }
}
```

为什么这里 `match` 放 `must`、两个条件放 `filter`：

- `name` 是模糊匹配，用户希望最相关的排前面，所以必须算分 → `must`；
- 均价和地区是"要么满足要么淘汰"的硬条件，不关心它们贡献多少分 → `filter`，跳过算分还能吃到 filter cache，高 QPS 的筛选场景差别很明显。

三个容易踩的坑：

**should 在有 must 或 filter 时不强制匹配**。这是 `minimum_should_match` 的默认规则——只要出现 `must`/`filter`，`should` 的默认下限就变成 0，`should` 只影响分数，不影响是否召回。要让"至少命中一个 should"生效，得显式写 `"minimum_should_match": 1`。

**同一字段的多个条件不要写成两个 must**。`must: [{match: name 餐厅}, {match: name 火锅}]` 要求同时命中两个词，通常不是你想要的；想表达"或"应该用 `should`。

**bool 可以嵌套**。`must` 里再放一个 `bool` 来表达分组，比如"（A 或 B）且 C"：

```json
{
  "bool": {
    "must": [
      {
        "bool": {
          "should": [
            { "match": { "name": "餐厅" } },
            { "match": { "name": "火锅" } }
          ],
          "minimum_should_match": 1
        }
      }
    ],
    "filter": [
      { "term": { "area": "大关" } }
    ]
  }
}
```

## 7. 处理结果：排序、分页、高亮

### 7.1 排序

不指定 `sort` 时，ES 按 `_score` 倒序返回。指定字段排序的语法：

```json
GET /tb_shop/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    { "_score": { "order": "desc" } },
    { "avgPrice": { "order": "asc" } }
  ]
}
```

要点：

- **`sort` 是数组，一个字段一个对象**，多个对象按书写顺序依次生效（先按第一项排，相同时再看第二项）；
- 能排序的字段类型是 keyword、数值、日期、`geo_point`。`text` 字段默认不能排序，因为它没有 doc_values，硬要排得开启 `fielddata`（会吃掉大量堆内存，不推荐）；
- **按字段排序后 `_score` 会变成 `null`**，因为 ES 默认跳过算分（`track_scores` 为 `false`）。既要字段排序又要保留相关度分，加 `"track_scores": true`；
- 想按相关度排序要写 `_score` 这个名字。如果索引里恰好有个普通字段叫 `score`（比如店铺评分），那是另一个东西，和 `_score` 无关。

顺带说清"按 `_score` 排序"这个需求本身就很可疑：不写 `sort` 时默认就是按 `_score` 倒序，显式写出来只是给"相关度之后还有第二排序键"的场景用。

### 7.2 分页

```json
GET /tb_shop/_search
{
  "query": { "match_all": {} },
  "from": 5,
  "size": 5
}
```

- `from` 从 0 开始，`size` 默认 10，所以不写分页时只返回前 10 条；
- `from + size` 不能超过 `index.max_result_window`（默认 10000），否则直接报错；
- 深分页时 `from` 越大越慢：每个分片都要先取出 `from + size` 条再丢弃前 `from` 条，翻到第 1000 页意味着大量无效读取。翻得深或要导出时改用 `search_after`（带上一页最后一条的排序值滚动）。

### 7.3 高亮

高亮让命中的关键词带 `<em>` 之类的标签，前端渲染成红色：

```json
GET /tb_shop/_search
{
  "query": {
    "match": { "name": "茶餐厅" }
  },
  "highlight": {
    "pre_tags": ["<em>"],
    "post_tags": ["</em>"],
    "fields": {
      "name": {}
    }
  }
}
```

三个细节：

- `pre_tags`、`post_tags` 是 **`highlight` 的同级参数**，不是写在 `fields.name` 里面的。`fields` 里只声明"给哪些字段做高亮"，值可以是空对象 `{}`；
- 高亮只对 `text` 类字段有效，`keyword` 字段命中的是整串，谈不上高亮；
- 返回值在每条命中的 `highlight` 字段里，是**带标签的片段**（`<em>茶</em><em>餐厅</em>`），前端要用 `innerHTML` 渲染。这意味用户输入如果直接进高亮又回到页面，就有 XSS 风险，必须转义后再拼。

## 8. 聚合：桶、度量、管道

聚合用来做统计报表，相当于 SQL 的 `GROUP BY` + 聚合函数。它和查询平级，写在 `aggs` 里；把 `size` 设成 0，返回结果就只带聚合、不带文档，省掉无用的 `_source` 传输。

### 8.1 桶聚合：分组

`terms` 按字段值分组，`date_histogram` 按时间阶梯分组（每天、每周、每月一组）：

```json
GET /tb_shop/_search
{
  "size": 0,
  "query": { "match_all": {} },
  "aggs": {
    "areaAgg": {
      "terms": {
        "field": "area",
        "size": 10
      }
    }
  }
}
```

- `areaAgg` 是你自己起的聚合名，结果里会原样出现；
- `terms` 里的 `size` 是"返回多少个分组"，默认 10。分组很多时只返回前 10 个，这一点最容易被忽略；
- 聚合字段要求是 keyword 或数值/日期。对 `text` 字段直接聚合会报错，要么用 `.keyword` 子字段，要么开 `fielddata`（不推荐）。

### 8.2 度量聚合：在桶里算值

度量聚合不是独立查询，而是**挂在桶聚合内部、对每个桶单独计算**的子聚合：

```json
GET /items/_search
{
  "size": 0,
  "query": { "term": { "category": "手机" } },
  "aggs": {
    "brandAgg": {
      "terms": {
        "field": "brand",
        "size": 10
      },
      "aggs": {
        "priceStats": {
          "stats": {
            "field": "price"
          }
        }
      }
    }
  }
}
```

结构上要注意两点：

- 子聚合写在**桶聚合对象内部的 `aggs`**，不是和 `brandAgg` 平级。写成平级会让 ES 把 `priceStats` 当成第二个顶层聚合，算出来的是全库统计，不是各品牌统计；
- 子聚合 `priceStats` 的结果挂在每个桶的 `priceStats` 字段下，所以拿到的形状是"每个品牌 + 该品牌的 count/min/max/avg/sum"。

可用的度量聚合包括 `avg`、`max`、`min`、`sum`、`stats`（一次给出 count/min/max/avg/sum）。把 `stats` 换成 `avg` 就只算平均值，返回体也更小。

### 8.3 管道聚合：以聚合结果为输入

管道聚合不直接看文档，而是**拿其它聚合的输出再做一次计算**，比如"各品牌平均价里取最高的那个品牌"：

```json
GET /items/_search
{
  "size": 0,
  "aggs": {
    "brandAgg": {
      "terms": { "field": "brand" },
      "aggs": {
        "avgPrice": { "avg": { "field": "price" } }
      }
    },
    "maxBrandAvgPrice": {
      "max_bucket": {
        "buckets_path": "brandAgg>avgPrice"
      }
    }
  }
}
```

`buckets_path` 用 `>` 表示层级，指向"`brandAgg` 每个桶下的 `avgPrice`"。管道聚合常见的还有 `avg_bucket`、`min_bucket`、`bucket_script`（自定义表达式）等。

写完聚合建议直接看返回的 `aggregations` 节点：层级结构和你写的 `aggs` 嵌套是一一对应的，对不上就说明层级写错了。

## 9. 小结

- 查询都发到 `_search`，核心是 `query`；读结果先看 `hits.total.relation` 和 `_shards.failed`，别只看第一条文档。
- **要不要分词决定用哪类查询**：`match`/`multi_match` 会分词，适合搜索框；`term`/`range`/`ids` 不分词，适合精确条件。
- **要不要算分决定放哪个子句**：搜索词进 `must`，硬筛选进 `filter`，两者混着写只会更慢。
- 排序字段得能拿到 doc_values（keyword/数值/日期），按字段排序后 `_score` 变 `null`；分页的 `from + size` 受 10000 上限约束。
- 聚合是"桶里套度量"的树形结构，`size: 0` 关掉文档返回，字段类型不满足 keyword/数值就先换字段。

下一篇把这套 DSL 落到 Java 客户端上：用 `Spring Data Elasticsearch` 或官方的 `elasticsearch-java` 客户端发请求、接结果，看看这些 JSON 在代码里对应哪些类。
