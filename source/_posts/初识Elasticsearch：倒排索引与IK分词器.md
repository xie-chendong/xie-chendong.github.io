---
title: "初识 Elasticsearch：倒排索引、IK 分词器与核心概念"
description: "从 MySQL 模糊查询的瓶颈出发，讲清倒排索引为什么快，用一条商品文档走完写入、分词、建索引、查询的完整流程，并完成 IK 分词器的安装、粒度对比与扩展词配置。"
date: 2026-11-15
tags: [ElasticSearch]
categories:
  - 中间件
  - ElasticSearch
---

# 初识 Elasticsearch：倒排索引、IK 分词器与核心概念

![Elasticsearch 品牌 Logo：黄、黑、蓝、青四色组成的三叶圆形图案，下方是 elasticsearch 字样](/images/es/image-20260106165555252.png)

## 1. 为什么需要 Elasticsearch

### 1.1 一个查不快的需求

商品表 300 万行，用户输入"无线耳机"，希望标题、描述、品牌都能匹配。最直接的 SQL 是：

```sql
SELECT id, name, description, brand, price
FROM product
WHERE name LIKE '%无线耳机%' OR description LIKE '%无线耳机%';
```

结果查得到，但有两个问题。一是**用不上索引**：B+ 树按值排序，只有 `LIKE '无线%'` 这种前缀匹配能沿索引定位；`'%无线耳机%'` 要求任意位置出现，排序帮不上忙，只能全表扫描，耗时随行数线性增长。二是**需求超出 SQL 的表达范围**：标题命中要排在描述命中之前（相关性排序）、要高亮命中词、要按品牌聚合、拼错一点也要有相近结果——这些用 SQL 写只会越来越长，且每次都要重新扫数据。

### 1.2 Elasticsearch 做了什么不同

Elasticsearch（下称 ES）是开源的分布式搜索和分析引擎，擅长全文检索，也能对大数量级数据做统计聚合。

它与 MySQL 的根本差别在**写入时**：ES 不存整行文本再在运行时做包含判断，而是写入时用**分析器（analyzer）**把文本切成一个个**词条（term）**，再为每个词条维护"词条 → 包含它的文档编号"的表，这就是**倒排索引（inverted index）**。查询"无线耳机"于是变成"拿词条去索引里取文档编号"，不需要读文档内容。

动手前先记住三个代价：

- **近实时而非实时**：文档写入后默认约 1 秒（`refresh_interval`）才能被搜到。
- **不是事务数据库**：没有跨文档事务，不适合当唯一主存储。
- **要额外维护同步**：数据通常仍以 MySQL 为准，同步一份到 ES 只做检索，一致性要自己设计。

## 2. 核心概念与一条数据的生命周期

### 2.1 对象之间的关系

```text
ES 集群 cluster
└── 索引 index          ← 逻辑概念：一类文档的集合，类似"一张表"
    ├── 主分片 shard 0  ← 物理概念：一个完整的 Lucene 索引
    │   └── 段 segment  ← 不可变的倒排索引文件，refresh 时产生新的
    └── 副本分片 replica 0  ← 主分片的拷贝，负责容灾和分担查询

文档 document           ← 一条 JSON 数据，类似"一行"
└── 字段 field          ← 文档里的键值对，类似"一列"
映射 mapping            ← 规定字段类型和文本如何分词，类似"表结构"
分析器 analyzer         ← 把文本切成词条的组件
词条 term               ← 分词产物，倒排表里的一行
```

- **文档（Document）**：一条数据，即一个 JSON 对象；字段（Field）是它内部的键值对，如 `"price": 299`。两者不能混用。
- **索引（Index）**：同类文档的集合，也是操作数据的单位——建索引、写文档、搜文档都要指定索引名。
- **映射（Mapping）**：索引里每个字段的约束，规定类型（`text`、`keyword`、`integer`、`date` 等）和文本字段用哪个分析器。
- **词条（Term）**：分析器切出来的一个词，是倒排索引的键。
- **分片（Shard）**：索引在物理上的切分，一个分片是一份完整的倒排索引；**副本（Replica）**是它的拷贝。
- **DSL**：ES 的 JSON 风格请求语句，作用相当于 SQL。

**逻辑与物理要分开看。** 你只会说"往 `product` 索引写一条文档"，不指定写进哪个分片；ES 按 `_id` 哈希路由。可以类比"账本"和"账本分册"：账本是逻辑整体，实际分在多册里，哪条记录在哪一册由编号算出来。区别是 ES 用哈希而非顺序分配，相邻 `_id` 不会落在同一册。

### 2.2 一条商品数据的生命周期

以 `"name": "无线降噪耳机"` 为例，走一遍从写入到被搜到的过程：

1. **发送请求**：`POST /product/_doc/1`，请求体是商品 JSON。
2. **路由**：按 `_id` 哈希决定主分片，写入该分片的内存缓冲（同时写 translog，保证宕机可恢复）。
3. **分析**：`name` 是 `text` 且用 `ik_max_word`，切成 `["无线", "降噪", "耳机"]`；`price` 是数值，走数值索引结构；`brand` 是 `keyword`，原样存成一个词条。
4. **建倒排索引**：为每个词条记录"出现在文档 1 中"，同时记录词频和位置，供打分和高亮使用。
5. **保存原文**：原始 JSON 存进 `_source`，返回结果时直接回显。
6. **refresh**：默认每 1 秒把内存缓冲写成新段并打开给搜索，此时文档才可被搜到。段不可变，更新和删除都是"标记旧段失效 + 写新段"，后台再合并。
7. **查询**：`match` 查"耳机" → 查询词同样走分析器 → 在倒排表取到文档编号 → 计算得分 → 按编号取回 `_source`。

```text
写入：客户端 ──JSON──> 主分片 ──> 分析器分词 ──> 倒排索引(新段) + _source ──复制──> 副本分片
查询：客户端 ──DSL───> 全部分片并行查倒排表 ──> 文档编号 + 得分 ──> 取 _source ──> 合并返回
```

## 3. 倒排索引

### 3.1 正向索引的瓶颈

数据库和 ES 都维护**正向索引**：以文档 `id` 为键，定位到这条数据的存储位置。按 `id` 取数据几乎常数时间。

但"找出包含某个词的所有文档"方向相反：正向索引帮不上忙，只能逐行取内容判断，也就是全表扫描。问题的本质是**索引的键和查询条件不在同一个维度上**。

### 3.2 以词条为键

ES 在写入时额外建一张反向表：

| 文档 id | name |
| --- | --- |
| 1 | 无线降噪耳机 |
| 2 | 有线耳机 |

分词后的倒排表：

| 词条（term） | 文档 id 列表（posting list） |
| --- | --- |
| 无线 | [1] |
| 降噪 | [1] |
| 耳机 | [1, 2] |
| 有线 | [2] |

查询"耳机"时直接找到 `耳机 → [1, 2]`，取出这两条文档。代价取决于**词条表规模**，与文档总数基本无关。一次查倒排表拿到编号，再按编号取回文档，两次都是索引访问，所以比全表扫描快几个数量级。

它的边界也很明确：**只有能分出来的词才能搜到**。若用户只输入"机"，而"机"不是词典里的词条，`match` 查询就 0 命中；需要单字或子串匹配时，得靠 `ngram` 分词器、`wildcard` 查询，或另建一个按单字切分的字段。**分词粒度直接决定检索能力的边界。**

### 3.3 代价

- **写入放大**：每条文档都要分词并写倒排表，写入更慢，占空间也可能更大。
- **更新删除更贵**：段不可变，改一条等于删旧写新，删除只是标记。
- **只对"按词查文档"有效**：数值范围、聚合统计走的是另外的结构。

## 4. 分词器：倒排索引的原料

### 4.1 分析器由三部分组成

```text
字符过滤器 character filter → 分词器 tokenizer → 词元过滤器 token filter
```

- **字符过滤器**：分词前改写原始字符，如去掉 HTML 标签。
- **分词器（tokenizer）**：必须存在，把文本切成词元。
- **词元过滤器（token filter）**：对词做统一化，如转小写、去停用词、加同义词。

例如 `<p>I Love 中国</p>` 经过 `html_strip` + `standard` + `lowercase`：`[I, Love, 中国]` → `[i, love, 中国]`。

英文单词之间有空格和标点，分词简单；中文没有天然分隔符，且不同切法含义不同（"南京市长江大桥"），因此需要基于词典或统计模型的中文分词器。

### 4.2 索引分析和搜索分析

同一段文本会在两个时刻经过分析器：

- **写入时**（索引分析）：决定倒排表里有哪些词条。
- **查询时**（搜索分析）：把用户输入切成词条，再去倒排表里找。

两边切出来的词必须**对得上**。反例：写入用 `ik_max_word`，把"中华人民共和国国歌"切成 `中华人民共和国 / 中华人民 / 中华 / 华人 / 人民共和国 / 人民 / 人 / 民 / 共和国 / 共和 / 和 / 国国 / 国歌`；查询却用 `standard`，用户输入的"中华人民共和国"被切成单字，倒排表里没有"中"这个条目，结果 0 命中——数据在，却搜不到。

映射里可以分别指定：`analyzer` 用于写入，`search_analyzer` 用于查询（不写则复用 `analyzer`）。常见的组合是写入 `ik_max_word` 保证召回、查询 `ik_smart` 保证精度。

### 4.3 停用词

对检索没有区分意义的词（"的"、"是"、"the"、"is"）称为**停用词（stopword）**，通常在词元过滤器阶段被丢弃，既不进倒排表，也不出现在分词结果里。

## 5. 安装 IK 分词器并观察分词

### 5.1 安装

ES 官方不提供中文分词，需要安装插件。IK 最常用，关键词 `analysis-ik`，现由 INFINI Labs 维护。

**插件版本必须与 ES 版本一致**，这是最容易踩的坑。推荐用命令行安装，从发布页找到对应版本的地址：

```bash
# Linux / macOS
bin/elasticsearch-plugin install https://get.infini.cloud/elasticsearch/analysis-ik/8.13.4

# Windows（在 ES 安装目录下）
bin\elasticsearch-plugin.bat install https://get.infini.cloud/elasticsearch/analysis-ik/8.13.4
```

也可以下载 zip 后用 `install file:///路径/插件.zip` 安装。手工解压到 `plugins/` 目录同样可行，但目录名必须唯一、结构正确，否则 ES 启动时会因插件加载失败直接退出，用命令装能省掉这类问题。

安装完**重启 ES**，确认插件已加载：

```text
GET _cat/plugins?v
```

响应里出现 `analysis-ik` 一行即成功；没生效时后续所有 `ik_smart` 请求都会报 `failed to find analyzer [ik_smart]`。

### 5.2 用 `_analyze` 直接看分词结果

测试接口不需要先建索引：

```text
POST /_analyze
{
  "analyzer": "ik_smart",
  "text": "This is ik分词器"
}
```

![Kibana Dev Tools 中执行 POST _analyze，analyzer 为 ik_smart，text 写成单元素数组](/images/es/image-20251202152417686.png)

截图里 `"text"` 写成了单元素数组 `["This is ik分词器"]`——`text` 既接受字符串，也接受字符串数组，结果一致。Dev Tools 里省略了 `http://localhost:9200` 前缀，用 curl 调用时要写全：

```bash
curl -XPOST 'http://localhost:9200/_analyze' -H 'Content-Type: application/json' -d '
{"analyzer":"ik_smart","text":"This is ik分词器"}'
```

返回（`token` 是词条，`start_offset`/`end_offset` 是它在原文中的字符区间，`position` 是序号，高亮和短语查询依赖这些值）：

```json
{
  "tokens": [
    { "token": "ik", "start_offset": 8, "end_offset": 10, "type": "ENGLISH", "position": 0 },
    { "token": "分词器", "start_offset": 10, "end_offset": 13, "type": "CN_WORD", "position": 1 }
  ]
}
```

![ik_smart 的返回结果：只有 ik（8–10，ENGLISH，position 0）和 分词器（10–13，CN_WORD，position 1）两个词元](/images/es/image-20251202152713668.png)

这句话本身有 4 个词（This、is、ik、分词器），结果只剩 2 个：`This` 和 `is` 命中 **IK 内置的停止词表 `config/stopword.dic`**，被词元过滤器丢弃。可以打开插件目录确认：

```bash
grep -n '^is$' plugins/analysis-ik/config/stopword.dic
```

```powershell
Select-String -Path plugins\analysis-ik\config\stopword.dic -Pattern '^is$'
```

### 5.3 两种粒度

换成 `ik_max_word` 再测同一句话：

```text
POST /_analyze
{
  "analyzer": "ik_max_word",
  "text": "This is ik分词器"
}
```

![同一个请求把 analyzer 换成 ik_max_word](/images/es/image-20251206204418001.png)

![ik_max_word 的返回结果：ik、分词器、分词、器 四个词元，position 依次 0→3，偏移量允许重叠](/images/es/image-20251206204447237.png)

"分词器"在细粒度模式下被额外切出"分词"和"器"（类型 `CN_CHAR`），偏移量允许重叠、position 依次递增。

两种粒度的定位：

| 分词器 | 粒度 | "中华人民共和国国歌" 的结果 | 适用场景 |
| --- | --- | --- | --- |
| `ik_smart` | 粗粒度 | 中华人民共和国、国歌 | 查询时减少无关词、提高精度 |
| `ik_max_word` | 细粒度 | 中华人民共和国、中华人民、中华、华人、人民共和国、人民、人、民、共和国、共和、和、国国、国歌 | 写入时尽量多切，提高召回 |

要注意**两种结果互不包含**：`ik_max_word` 拆得细，但不等于把 `ik_smart` 的结果再切一遍。比如"2022年"在 `ik_smart` 下是一个数量词 `2022年`，在 `ik_max_word` 下却拆成 `2022` 和 `年`——倒排表里就没有"2022年"这个词条。原因是 IK 内部由 `LetterSegmenter`（字母数字）、`CN_QuantifierSegmenter`（中文数量词）、`CJKSegmenter`（中日韩词典词）协作，两种模式对这些组件的取舍不同。实际影响是：**建索引用 `ik_max_word`、查询用 `ik_smart` 时，某些合成词可能搜不到**，这时把查询也换成 `ik_max_word`，或把这些词加进扩展词典。

## 6. 扩展词与扩展停止词

### 6.1 为什么要扩展词

IK 内置词典收的是通用词。网络热词、新品牌、人名、产品型号往往不在其中，会被拆成单字，导致搜索结果被单字干扰、目标文档反而排在后面。解决办法是把它们加进**扩展词（ext dict）**。

### 6.2 配置

配置文件在插件目录下：

```text
plugins/analysis-ik/config/IKAnalyzer.cfg.xml
```

![IKAnalyzer.cfg.xml 的原始内容：ext_dict 与 ext_stopwords 两个空值 entry，末尾还有被注释掉的远程词典示例](/images/es/image-20251202153831133.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
    <comment>IK Analyzer 扩展配置</comment>
    <!-- 用户可以在这里配置自己的扩展字典 -->
    <entry key="ext_dict"/>
    <!-- 用户可以在这里配置自己的扩展停止词字典 -->
    <entry key="ext_stopwords"/>
    <!-- 用户可以在这里配置远程扩展字典 -->
    <!-- <entry key="remote_ext_dict">words_location</entry> -->
    <!-- 用户可以在这里配置远程扩展停止词字典 -->
    <!-- <entry key="remote_ext_stopwords">words_location</entry> -->
</properties>
```

- `ext_dict`：扩展词文件名，多个用分号 `;` 分隔；
- `ext_stopwords`：**自己追加**的扩展停止词，和内置的 `stopword.dic` 一起在词元过滤阶段生效；
- 末尾两行注释是远程词典，对应 6.3 节的热更新，默认不启用。

文件名是相对 `config` 目录的路径。直接在 `config` 下建文件，把名字填进去即可：

![把 ext_dict 的值改成 ext.dic](/images/es/image-20251202154758594.png)

官方 README 的示例写成 `custom/ext.dic`（放在子目录里），两种都行，关键是路径写对。文件内容一行一个词：

![ext.dic 内容：王源、蔡徐坤、理塘丁真](/images/es/image-20251202155700729.png)

```text
# config/ext.dic
王源
蔡徐坤
理塘丁真
```

**文件必须是 UTF-8 编码且不带 BOM**，否则第一个词会被当成乱码失效，这是最常见的"配了没生效"原因。改完重启 ES（或用下一节的热更新）。

### 6.3 热更新（无需重启）

频繁加词又不想重启，可以让 IK 从 HTTP 地址拉词典：取消 6.2 节里 `remote_ext_dict` / `remote_ext_stopwords` 的注释并填地址。

```xml
<entry key="remote_ext_dict">http://your-host/dict/ext.dic</entry>
<entry key="remote_ext_stopwords">http://your-host/dict/ext_stopword.dic</entry>
```

这个 HTTP 响应必须带 `Last-Modified` 和 `ETag` 头，内容一行一词、换行为 `\n`。插件会定期请求，响应头一变就拉新词典重建，无需重启——把文件放在 Nginx 静态目录下即可满足。

### 6.4 验证

加词前后各执行一次同一段文本，对比 `tokens` 即可。把三个名字拼成一句话来测：

```text
POST /_analyze
{
  "analyzer": "ik_max_word",
  "text": "蔡徐坤 王源 理塘丁真"
}
```

加词生效后返回三个完整词元：

![加扩展词后的分词结果：蔡徐坤（0–3）、王源（4–6）、理塘丁真（7–11）三个 CN_WORD](/images/es/image-20251202161727957.png)

```json
{
  "tokens": [
    { "token": "蔡徐坤", "start_offset": 0, "end_offset": 3, "type": "CN_WORD", "position": 0 },
    { "token": "王源", "start_offset": 4, "end_offset": 6, "type": "CN_WORD", "position": 1 },
    { "token": "理塘丁真", "start_offset": 7, "end_offset": 11, "type": "CN_WORD", "position": 2 }
  ]
}
```

加词之前，这些名字很可能被拆成单字（"蔡""徐""坤"）。**判断标准不是整句结果一模一样，而是目标词条是否作为一个完整 `token` 出现**，具体输出会随词典版本变化。

## 7. 完整示例：建索引、写数据、搜索

以下语句在 Kibana 的 Dev Tools 中执行（curl 调用时补 `http://localhost:9200` 前缀并加 `Content-Type: application/json`）。

### 7.1 创建索引和映射

```text
PUT /product
{
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "ik_max_word",
        "search_analyzer": "ik_smart"
      },
      "description": {
        "type": "text",
        "analyzer": "ik_max_word",
        "search_analyzer": "ik_smart"
      },
      "brand": {
        "type": "keyword"
      },
      "price": {
        "type": "integer"
      }
    }
  }
}
```

- `name`、`description` 要全文搜索，用 `text` 并显式指定 IK 的两个分析器；不指定会用默认的 `standard`，中文被按单字切分。
- `brand` 是整体值（"华为"、"Apple"），用 `keyword` 做精确过滤和聚合；需要全文搜索时可再配 `text` 子字段。
- `price` 是数值，范围查询和聚合走专门结构，不分词。
- 映射生效后**已有字段的类型不能直接改**，只能新建索引再 `_reindex` 迁移，所以字段类型要在建索引时想清楚。

### 7.2 写入两条文档

```text
POST /product/_doc/1
{
  "name": "无线降噪耳机",
  "description": "支持主动降噪，续航 30 小时",
  "brand": "华为",
  "price": 899
}

POST /product/_doc/2
{
  "name": "有线入耳耳机",
  "description": "入门款，性价比高",
  "brand": "小米",
  "price": 69
}
```

`_id` 不指定时 ES 自动生成 UUID；显式指定便于后续按 id 更新（`POST /product/_update/1`）。

### 7.3 搜索

```text
POST /product/_search
{
  "query": {
    "match": {
      "name": "耳机"
    }
  },
  "highlight": {
    "fields": {
      "name": {}
    }
  }
}
```

- `match` 先分析查询文本再用词条匹配：输入"耳机"被 `search_analyzer`（`ik_smart`）切成 `["耳机"]`，两条文档的 `name` 都包含该词条，都命中。
- `_score` 是相关性得分，受字段长度和词频影响，结果按得分降序。
- `highlight` 把命中词包成 `<em>` 返回，常用于关键词标红。
- 换成 `term` 查询则**不分析查询文本**，要求完全等于词条：查 `"耳机"` 能命中，查 `"耳机降噪"` 会 0 命中。

### 7.4 预期结果与常见现象

- **正常结果**：`hits.total.value` 为 2，`hits.hits[]._source` 是写入的 JSON，`highlight.name` 形如 `["无线降噪<em>耳机</em>"]`。
- **刚写完搜不到**：需要等一次 refresh，默认 1 秒；调试时可手动 `POST /product/_refresh`。
- **报错 `failed to find analyzer [ik_smart]`**：IK 没装、版本不匹配，或装完没重启。
- **中文查询 0 命中但数据存在**：先看字段是不是 `text`（`keyword` 字段用 `match` 时整体当词条匹配），再对比 `analyzer` 和 `search_analyzer` 是否把同一句话切成了不同的词。

## 8. 概念对照

![MySQL 与 Elasticsearch 概念对照表：Table/Index、Row/Document、Column/Field、Schema/Mapping、SQL/DSL](/images/es/image-20251202163310603.png)

| ES 概念 | 说明 | 关系数据库类比 | 类比的边界 |
| --- | --- | --- | --- |
| 索引 Index | 同类文档的集合，操作数据的单位 | 表 Table | 7.0 起一个索引只有一种映射，无 type 概念 |
| 文档 Document | 一条 JSON 记录 | 行 Row | 半结构化，字段可以不同 |
| 字段 Field | 文档里的键值对 | 列 Column | 类型由映射决定，未定义时动态推断 |
| 映射 Mapping | 字段类型与分析器配置 | 表结构 DDL | 已存在字段的类型不能直接改 |
| 分片 Shard | 索引的物理切分 | 分库分表 | 主分片数创建后不可改 |
| DSL | JSON 查询语句 | SQL | 表达查询和聚合，不是通用计算语言 |

注意"索引"一词在 ES 里有多重含义：逻辑上是文档的集合，物理上又是 Lucene 索引（分片、段）。早期版本还允许一个索引下多种 type，6.0 起限制、7.0 起移除，看到老资料里的 `_type` 忽略即可。

## 9. 小结

倒排索引把索引的键从"文档 id"换成了"词条"，查询从扫描变成查找，代价转移到写入和存储；分词决定检索边界，索引分析和搜索分析切出的词必须一致；ES 是近实时系统，数据通常以 MySQL 为准、同步一份到 ES 做检索。

下一篇可以继续看 DSL 查询（`match`、`term`、`range`、`bool`）与映射设计（`text` 与 `keyword`、多字段、动态映射）。
