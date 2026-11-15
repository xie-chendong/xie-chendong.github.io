---
title: "Elasticsearch 基本操作：索引映射与文档增删改查"
description: "用 person-info 这一个索引走完创建映射、增删索引、写入文档、全量覆盖与增量更新、批量操作的完整流程，并解释返回结果里每个字段的含义和常见的踩坑点。"
date: 2026-11-15
tags: [ElasticSearch]
categories:
  - 中间件
  - ElasticSearch
---

# Elasticsearch 基本操作：索引映射与文档增删改查

## 1. 先定"表结构"，再往里存数据

在 MySQL 里要存数据，第一步是 `CREATE TABLE`，顺便把每列的类型定下来。Elasticsearch（下文简称 ES）也有这一步，但形式完全不同：

- MySQL 的表结构是**建表语句**，改结构可以 `ALTER TABLE`；
- ES 的结构是一段 JSON，叫**映射（mapping）**，而且**字段类型一旦建好就改不了**，只能往后加新字段。

这个差别决定了操作顺序：**先把 mapping 想清楚，再往里灌文档**，因为改 mapping 的代价是全量重建索引、重新导入数据。

一条数据从"进 ES"到"能被搜到"会经过三层：

```
写入的 JSON ──► 文档 Document ──► 索引 Index（含 mapping）──► 分片上的倒排索引
```

- **索引（Index）** 是文档的集合，对应 MySQL 里的表；
- **映射（Mapping）** 是对文档字段的约束，对应 MySQL 里的表结构；
- **文档（Document）** 是一条 JSON 数据，对应 MySQL 里的一行。

下面这张表把两边的日常操作对上，本篇之后就按这个顺序展开：

| 操作 | MySQL | Elasticsearch |
|---|---|---|
| 建表 / 建索引 | `CREATE TABLE` | `PUT /索引名` + `mappings` |
| 查表结构 | `DESC table` | `GET /索引名` |
| 改表结构 | `ALTER TABLE` | 只能 `PUT /索引名/_mapping` 加字段 |
| 插入一行 | `INSERT` | `PUT /索引名/_doc/文档id` |
| 查询一行 | `SELECT ... WHERE id=` | `GET /索引名/_doc/文档id` |
| 更新一行 | `UPDATE` | `POST /索引名/_update/文档id` |
| 删表 / 删行 | `DROP TABLE` / `DELETE` | `DELETE /索引名` / `DELETE /索引名/_doc/文档id` |

## 2. Mapping：每个字段的约束

mapping 描述"这个索引里的文档长什么样、每个字段怎么被索引"。字段级常用属性有五个。

### 2.1 type：字段类型，先分清 text 和 keyword

`type` 决定这个字段怎么存、能不能被分词。

- 字符串只常用两种：
  - `text`：会被分词器切开，用于全文检索。例如 `hobby: "唱歌跳舞"` 会被切成"唱歌""跳舞"，搜"唱歌"能命中；
  - `keyword`：整体作为一个词，不分词，用于精确匹配、排序、聚合。例如邮箱、品牌、国家、IP。
- 数值：`long`、`integer`、`short`、`byte`、`double`、`float`；
- 布尔：`boolean`；
- 日期：`date`；
- 对象：`object`，表示这个字段里还嵌着多个子字段。

选错的后果很直接：把邮箱建成 `text`，搜 `wangyuan` 会把 `wangyuan@donge.cn` 切碎后命中，但按邮箱精确匹配就会不准确；把需要全文检索的字段建成 `keyword`，搜"跳舞"永远搜不到。

### 2.2 index：这个字段要不要参与搜索

`index` 默认为 `true`，表示写入时会给这个字段建倒排索引。对于**只展示、不作为查询条件**的字段（比如邮箱）可以设成 `false`：数据照样存在 `_source` 里、照样能查出来，但**不能拿它做查询条件**。

省下的是索引体积和写入开销，代价是这个字段以后要用来搜时，必须重建索引。

### 2.3 analyzer：分词器，只有 text 需要

`analyzer` 指定字段用哪个分词器，**只有 `text` 类型需要**。中文场景通常用前面装好的 IK：`ik_smart`（粗粒度）或 `ik_max_word`（细粒度）。`keyword` 不分词，所以不需要指定分词器。

### 2.4 properties：子字段的容器

`properties` 用来描述"这个字段下面还有哪些字段"。两种情况会用到：

- 索引里的字段很多，统一放在根级 `properties` 下；
- 字段本身是 `object`，它内部还有子字段，比如 `name` 下面有 `firstName` 和 `lastName`。

### 2.5 fields：同一份内容，多种索引方式

`fields` 让一个字段同时拥有多种索引方式，典型用法是让 `city` 既参与全文检索、又能排序和聚合：

```json
{
  "mappings": {
    "properties": {
      "city": {
        "type": "text",
        "analyzer": "ik_smart",
        "fields": {
          "keyword": { "type": "keyword" }
        }
      }
    }
  }
}
```

这样 `city` 本身按 `text` 分词，`city.keyword` 则是整串的精确值。查询时用 `city`，排序或聚合时用 `city.keyword`。它省掉了额外存一个字段的麻烦，代价是同一份内容会被建两套索引。

## 3. 索引库的增、查、删

ES 的所有接口都是 RESTful 风格：用 HTTP 方法表示意图（`PUT` 创建、`GET` 查询、`POST` 修改、`DELETE` 删除），路径表示对象。

### 3.1 创建索引并设置 mapping

创建索引要发 `PUT` 请求，请求体里带 `mappings`。整体结构如下：

![创建索引与 mapping 的 DSL 结构：PUT /索引库名称，mappings.properties 下每个字段给出 type，text 字段带 analyzer，不需要检索的字段写 index: false，object 字段用 properties 嵌套子字段](/images/es-basic/image-20251202172858232.png)

按这个结构建一个 `person-info` 索引，字段设计如下：

- `age`：年龄，用 `byte` 就够（上限 127），要按年龄查询，保持默认建索引；
- `email`：邮箱，精确值用 `keyword`，不参与查询所以设 `index: false`；
- `hobby`：爱好，需要分词检索，用 `text` 并指定 IK 分词器；
- `name`：姓名，包含姓和名两个子字段，用 `object`，子字段都是精确值用 `keyword`。

![在 Kibana Dev Tools 中创建 person-info 索引的完整请求：age 为 byte，email 为 keyword 且 index: false，hobby 为 text 且 analyzer 为 ik_smart，name 为 object 内含 firstName、lastName 两个 keyword](/images/es-basic/image-20251202174210871.png)

```json
PUT /person-info
{
  "mappings": {
    "properties": {
      "age": { "type": "byte" },
      "email": {
        "type": "keyword",
        "index": false
      },
      "hobby": {
        "type": "text",
        "analyzer": "ik_smart"
      },
      "name": {
        "type": "object",
        "properties": {
          "firstName": { "type": "keyword" },
          "lastName": { "type": "keyword" }
        }
      }
    }
  }
}
```

执行成功后返回 `{"acknowledged": true, "shards_acknowledged": true, "index": "person-info"}`。`acknowledged` 只表示"主分片建好了"，如果 `shards_acknowledged` 为 `false` 或者超时，说明索引建了但可能还没完全就绪。

注意：`PUT` 是幂等的，但**对已存在的索引再执行同样的 `PUT` 会报错**（`resource_already_exists_exception`），不会覆盖。

### 3.2 查询索引

用 `GET /person-info` 查看索引信息，主要看 `mappings`：

![GET /person-info 的返回：只有 person-info 一个索引，aliases 为空对象，mappings.properties 下原样返回 age、email、hobby、name 及 name 内的 firstName、lastName](/images/es-basic/image-20251202174804081.png)

返回里三个部分：

- `aliases`：别名，默认空。别名可以让"重建索引时切换名字"变得简单，是后面做零停机重建的关键；
- `mappings`：刚才写的字段约束，原样返回。跑完可以直接核对字段类型有没有写错；
- `settings`（截图未展开）：分片数、副本数等物理配置，默认是 1 个主分片 + 1 个副本。

### 3.3 删除索引

`DELETE /person-info` 会**连数据带结构一起删掉**，下面这个返回 `true` 就表示删成功：

![DELETE /person-info 的返回：只有 acknowledged: true](/images/es-basic/image-20251202175151926.png)

```json
{
  "acknowledged": true
}
```

这里有个容易看错的地方：**删除索引返回的是 `acknowledged: true`，不是 `true`**。它只代表"集群接受了这次删除"，真正的数据清理是后台异步进行的。

删除索引等于 `DROP TABLE`，没有回收站。生产环境上删除前，至少确认三点：

1. 删的是 `DELETE /索引名` 而不是 `DELETE /_all`（后者会删掉所有索引）；
2. 备份或 snapshots 有没有；
3. 有没有别名或定时任务还在写它。

### 3.4 给已有索引加字段

**已有字段的类型和分词器改不了**：倒排索引是按建索引时的类型构建的，改类型等于让已有数据全部失效。能做的只有"往里加新字段"，新字段对旧文档来说就是缺失值。

给 `person-info` 加一个 `gender` 字段，注意路径是 `_mapping`，请求体里只有 `properties`，没有外层 `mappings`：

![PUT /person-info/_mapping 请求：properties 下新增 gender 字段，type 为 byte](/images/es-basic/image-20251202175800678.png)

```json
PUT /person-info/_mapping
{
  "properties": {
    "gender": { "type": "byte" }
  }
}
```

如果确实要改字段类型，正规做法是：新建一个 mapping 正确的索引 → 用 `_reindex` 把数据搬过去 → 用别名切换读写 → 删掉旧索引。这也是为什么一开始就要把 mapping 想清楚。

## 4. 文档的增、查、删

文档是 ES 里真正存数据的地方，一条文档就是一个 JSON。所有文档操作都带 `_doc`，后面跟文档 id。

### 4.1 创建文档

两种写法，区别只在 id 由谁给：

- `PUT /索引名/_doc/文档id`：id 自己指定，**幂等**，重复执行是覆盖；
- `POST /索引名/_doc`：不指定 id，ES 自动生成一个随机 id，适合日志这类不需要业务 id 的数据。

写入一条 id 为 1 的文档：

![PUT /person-info/_doc/1 的请求体：age 为字符串 "25"，email 为 wangyuan@donge.cn，hobby 为"唱歌跳舞"，name 内含 firstName"王"、lastName"源"](/images/es-basic/image-20251202182631508.png)

```json
PUT /person-info/_doc/1
{
  "age": "25",
  "email": "wangyuan@donge.cn",
  "hobby": "唱歌跳舞",
  "name": {
    "firstName": "王",
    "lastName": "源"
  }
}
```

`age` 写成了字符串 `"25"` 也能写进 `byte` 字段，因为 ES 默认开启类型转换（`coerce`），会把形如数字的字符串转成数字。但别依赖这个行为：类型写错时，转换失败的那条文档会直接报 `mapper_parsing_exception`，整条写入失败。

返回里 `"result": "created"`、`"_version": 1` 表示新建成功；如果是覆盖已有文档，`result` 会是 `updated`。

顺带说明：返回里的 `"_type": "_doc"` 是 ES 7.x 的写法。7.x 把类型固定成了 `_doc`（对应"一个索引只能有一种类型"），8.x 之后响应里直接不再返回 `_type`，查询路径仍然不变。

### 4.2 查询文档

`GET /person-info/_doc/1` 按 id 取回文档：

![GET /person-info/_doc/1 的返回：_index 为 person-info，_type 为 _doc，_id 为 1，_version 为 1，_seq_no 为 0，found 为 true，_source 里是写入的四个字段原值](/images/es-basic/image-20251202182827328.png)

返回字段逐个看：

| 字段 | 含义 |
|---|---|
| `_index` | 文档在哪个索引里 |
| `_id` | 文档 id |
| `_version` | 这个文档的版本号，每次写操作 +1，可用于乐观锁 |
| `_seq_no` | 分片级的写序号，整个分片共享，所以通常比 `_version` 大很多 |
| `_primary_term` | 主分片的分代号，主分片切换时会变，和 `_seq_no` 一起用于并发控制 |
| `found` | 是否找到 |
| `_source` | 写入时的原始 JSON，原样返回 |

`_source` 默认是开启的，所以你能拿回完整的原始文档，而不只是被索引过的字段。代价是磁盘上多存一份原始 JSON，这也是 ES 存储占用偏高的原因之一。

文档不存在时返回 `found: false` 加 HTTP 404，此时 `_source` 不存在。

### 4.3 删除文档

`DELETE /person-info/_doc/1` 删除指定文档：

![DELETE /person-info/_doc/1 的返回：_version 为 2，result 为 deleted，_shards 中 total 为 2、successful 为 1、failed 为 0，_seq_no 为 1](/images/es-basic/image-20251202183035543.png)

返回里几个值得注意的点：

- `result: "deleted"` 才是删除成功的标志，而不是 `true`；
- `_version` 变成了 2：**删除也是一次写操作**，版本号继续递增，所以 id 被删了也不会被别的文档复用；
- `_shards.total` 是 2、`successful` 是 1：文档落在其中一个分片上，这个分片有主副本两份，写入在主分片完成后即可返回。

删除一个不存在的 id 不会报错，返回 `result: "not_found"` 加 HTTP 404——删除是幂等的，重试安全。

## 5. 修改文档：全量覆盖 vs 增量更新

### 5.1 PUT：整篇替换（全量修改）

`PUT /person-info/_doc/1` 这个接口既能创建也能修改。**id 已存在时，它会先把原文档标记删除，再按新内容重建**，所以没写到的字段会直接消失。这就是**全量修改**。

把 id 为 1 的文档改成只有 `age: "26"`：

![PUT /person-info/_doc/1 的请求体只有 age 为 "26" 一个字段](/images/es-basic/image-20251202183544666.png)

查一下结果：

![再 GET 该文档，_version 变成 2，_source 里只剩 age 为 "26"，email、hobby、name 都不见了](/images/es-basic/image-20251202183609474.png)

原因不是"漏了字段"，而是**整篇替换**：请求体就是文档的新内容，旧文档四个字段已经随旧版本一起被标记删除。

这个行为最容易造成的生产事故是：本来只想改年龄，结果整条用户资料被清空。所以 `PUT` 只适合"我手里有完整的新文档"的场景，比如表单整页提交、数据同步全量覆盖。

### 5.2 POST /_update：只改指定字段（增量修改）

只想改一两个字段时用 `POST /索引名/_update/文档id`，请求体外层必须套一个 `doc`：

![POST /person-info/_update/1 的请求体：doc 下只有 age 为 "30"](/images/es-basic/image-20251202184018587.png)

```json
POST /person-info/_update/1
{
  "doc": {
    "age": "30"
  }
}
```

再看一次文档，其余字段都还在：

![GET 后的结果：_version 为 4、_seq_no 为 5，_source 里 age 为 "30"，email、hobby、name 四个字段完整保留](/images/es-basic/image-20251202184139351.png)

需要理解的机制：`_update` **不是原地修改**。ES 内部是"取回 `_source` → 在内存里合并 `doc` → 重新索引整篇文档"，所以底层仍然是一次完整的写入，版本号照样递增。它省掉的是你手写"先 GET 再 PUT"的代码，以及这个过程中覆盖别人并发写入的风险。

选型总结：

| 场景 | 用哪个 | 原因 |
|---|---|---|
| 手里是完整的新文档 | `PUT /索引/_doc/id` | 一次请求搞定，语义明确 |
| 只改部分字段 | `POST /索引/_update/id` | 不需要先 GET，其余字段自动保留 |
| 需要防止并发覆盖 | `POST /索引/_update/id?if_seq_no=...&if_primary_term=...` | 乐观锁，版本对不上就返回 409 |

## 6. 批量操作 _bulk

逐条发请求，网络往返的开销比处理本身还大。`_bulk` 允许一次请求携带多个操作，请求体不是 JSON 数组，而是**一行一个 JSON 的"换行分隔"格式**：

![POST /_bulk 的语法：{"index": {...}} 后面跟一行文档内容，{"delete": {...}} 单独一行，{"update": {...}} 后面跟 {"doc": {...}}；动作行和文档行两两对应](/images/es-basic/image-20251202184821580.png)

三种动作：

- `index`：新增或覆盖文档，动作行里写 `_index` 和 `_id`，下一行写文档内容；
- `delete`：删除文档，动作行里写 `_index` 和 `_id`，**没有下一行**；
- `update`：更新文档，动作行写 `_index` 和 `_id`，下一行写 `{"doc": {...}}`。

所以规则可以记成一句话：**需要请求体的动作后面必须紧跟一行文档，不需要的（delete）占一行就完事**。

基于前面的索引写一批：

```json
POST /_bulk
{"index": {"_index": "person-info", "_id": "2"}}
{"age": "28", "email": "lisi@donge.cn", "hobby": "编程 爬山", "name": {"firstName": "李", "lastName": "四"}}
{"update": {"_index": "person-info", "_id": "1"}}
{"doc": {"age": "31"}}
{"delete": {"_index": "person-info", "_id": "2"}}
```

几个实战要点：

- **每行末尾必须有换行符**，最后一行也要。用脚本拼字符串时最容易在这里翻车，报错通常是 `The bulk request must be terminated by a newline`；
- 如果路径已经写了索引（`POST /person-info/_bulk`），动作行里的 `_index` 可以省略；
- `_bulk` **部分失败不会整体回滚**：HTTP 状态通常是 200，真正的结果要看 `items` 数组里每个操作的 `status` 和 `error`。所以写批量任务时一定要解析 `items`，而不是只看 HTTP 码；
- 批次大小建议控制在几百到几千条、5~15MB 之间，太大容易触发节点内存压力，太小则网络开销占比高。这个值需要按自己的文档大小实测。

## 7. 小结

这一篇的几条主线，以后碰到 ES 的坑基本都能对上号：

- **先 mapping 后数据**：字段类型建了就改不了，改类型 = 重建索引 + 重新导入。
- **text 和 keyword 是首要决定**：要不要分词，决定了这个字段能不能被搜、能不能排序聚合。
- **索引操作看 `acknowledged`，文档删除看 `result`**：两者返回的不是同一个东西，别用"返回 true"来判断。
- **`PUT /_doc/id` 是整篇替换**，只改部分字段请用 `POST /_update/id`；`_update` 底层也是一次重写。
- **`_bulk` 是"行式协议"**，动作行与文档行成对，结果要逐个看 `items`。

下一篇会从"能写能查"继续往前一步：用 DSL 做条件查询、分页与排序，看看倒排索引在真实查询里是怎么被用上的。
