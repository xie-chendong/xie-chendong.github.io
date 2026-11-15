---
title: "初识 Elasticsearch：倒排索引、IK 分词器与核心概念"
description: "从 MySQL 模糊查询的瓶颈出发，讲清倒排索引为什么能让全文搜索变快，用一条商品文档走完写入、分词、建索引、查询的完整生命周期，并完成 IK 分词器的安装、两种粒度测试与扩展词配置。"
date: 2026-11-15
tags: [ElasticSearch]
categories: [JAVA后端]
---

# 初识 Elasticsearch：倒排索引、IK 分词器与核心概念

![Elasticsearch 品牌 Logo：黄、黑、蓝、青四色组成的三叶圆形图案，下方是 elasticsearch 字样](/images/es/image-20260106165555252.png)

## 1. 为什么需要 Elasticsearch

### 1.1 一个"查不快"的需求

假设商品表有 300 万行，用户在搜索框输入"无线耳机"，希望标题、描述、品牌里都能匹配到。用 MySQL 实现，最直接的写法是：

```sql
SELECT id, name, description, brand, price
FROM product
WHERE name LIKE '%无线耳机%' OR description LIKE '%无线耳机%';
```

这条 SQL 能查到结果，但有两个问题。

第一是**用不上索引**。B+ 树索引是按值排序的，`LIKE '无线%'` 这种"开头匹配"可以沿索引定位；而 `'%无线耳机%'` 要求"任意位置出现"，排序帮不上忙，只能逐行取出文本、逐个字符比对，也就是全表扫描。数据量一大，查询时间随行数线性增长。

第二是**需求本身超出 SQL 的表达范围**。真实搜索还要：标题命中比描述命中更重要（相关性排序）、命中词高亮、按品牌聚合数量、拼写一错也能给相近结果。这些用 SQL 写会越写越长，而且每查一次都要重新扫一遍数据。

### 1.2 Elasticsearch 做的事有什么不同

Elasticsearch（下文简称 ES）是一个**开源的、分布式的、RESTful 风格的搜索和分析引擎**。它特别擅长全文检索，也能对大量数据做快速统计分析。

它和 MySQL 的根本差别在**写入时**：ES 不保存"整行文本然后运行时包含判断"，而是写入时先调用**分析器（analyzer）**把文本切成一个个**词条（term）**，再为每个词条建立"词条 → 包含它的文档编号"的索引表，这张表就是**倒排索引（inverted index）**。于是查询"无线耳机"变成了"拿词条去索引里取出文档编号"，不再需要读文档内容。

在动手之前，先记住它的三个代价，避免后面踩坑：

- **近实时而非实时**：文档写入后约 1 秒（默认 `refresh_interval`）才能被搜索到。
- **不是事务型数据库**：没有跨文档事务，默认也不支持传统意义上的 join，不适合当唯一主存储。
- **需要额外的同步成本**：数据通常仍以 MySQL 为准，再同步一份到 ES，一致性要自己设计。

## 2. 核心对象与一条数据的生命周期

### 2.1 对象之间的关系

先看结构的整体形状，术语随后逐个解释：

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

逐个解释（第一次出现时同时给出中文名、英文名和白话定义）：

- **文档（Document）**：一条数据，就是一个 JSON 对象，比如一件商品。**注意文档不是字段**，文档是整条记录，里面才包含字段。
- **字段（Field）**：文档里的一个键值对，比如 `"price": 299`。
- **索引（Index）**：同类文档的集合，同时也是你操作数据的单位——建索引、写文档、搜文档都要指定索引名。
- **映射（Mapping）**：索引里每个字段的约束，规定类型（`text`、`keyword`、`integer`、`date` 等）以及文本字段用哪个分析器。
- **词条（Term）**：文本被分析器切出来的一个词，是倒排索引的键。
- **分片（Shard）**：索引在物理上的切分，一个分片是一个独立的 Lucene 索引（也就是一份完整的倒排索引）。**副本（Replica）**是分片的拷贝。
- **DSL**：ES 提供的 JSON 风格请求语句，作用相当于 SQL。
- **分析器（Analyzer）**：把文本变成词条的组件，是倒排索引的原料车间。

**逻辑与物理要分开理解。** 你只会说"往 `product` 索引写一条文档"，不会指定写进哪个分片；ES 按文档 `_id` 哈希决定落到哪个主分片。可以类比成"账本"和"账本分册"：账本是逻辑上的一个整体，实际存在多册里，第几条记录固定在哪一册由编号算出来。类比的局限：ES 用的是哈希而不是顺序分配，所以相邻 `_id` 并不在同一个小册子里。

### 2.2 一条商品数据的完整生命周期

以商品 `"name": "无线降噪耳机"` 为例，走一遍从写入到被搜到的过程：

1. **发送请求**：`POST /product/_doc/1`，请求体是商品的 JSON。
2. **路由**：ES 用 `_id` 的哈希值决定这条文档进入哪个主分片，然后写入该分片的内存索引缓冲区（同时写 translog 日志，保证宕机后可恢复）。
3. **分析**：`name` 字段声明为 `text` 并使用 `ik_max_word`，分析器把文本切成 `["无线", "降噪", "耳机"]`；`price` 是数值类型，不进倒排表，而是进数值索引结构；`brand` 声明为 `keyword`，原样保存成一个词条，不做切分。
4. **建倒排索引**：为每个词条记录"出现在编号为 1 的文档中"（还会记录词频和位置，用于打分和高亮）。
5. **保存原文**：原始 JSON 存在 `_source` 字段里，返回搜索结果时直接回显给你。
6. **refresh**：默认每 1 秒，内存缓冲区被写成一个新的段（segment）并打开给搜索，此时文档才**可被搜到**。这就是"近实时"的来源。段一旦生成就不允许修改，后续的更新和删除都是"标记旧段失效 + 写新段"，后台再合并小段。
7. **查询**：`POST /product/_search` 带 `match` 查询"耳机" → 查询词也走分析器变成 `["耳机"]` → 在倒排表里取到文档编号 → 计算相关性得分 → 按编号取回 `_source` 返回。

用一张数据流图总结（箭头表示数据方向，不是网络跳数）：

```text
写入：客户端 ──JSON──> 主分片 ──> 分析器分词 ──> 倒排索引(新段) + _source ──复制──> 副本分片
查询：客户端 ──DSL───> 全部分片并行查倒排表 ──> 文档编号 + 得分 ──> 取 _source ──> 合并排序返回
```

## 3. 倒排索引：为什么"模糊查询"也能快

### 3.1 正向索引的瓶颈

传统数据库和 ES 都维护**正向索引**：以文档 `id` 为键，定位到这条数据的存储位置。按 `id` 取数据几乎是常数时间。

但"找出包含某个词的所有文档"恰好相反：正向索引的建索引方向帮不上忙，只能把每条文档的内容取出来逐行判断（`LIKE '%词%'`）。这就是 1.1 节里那个问题的本质——**索引的键和查询的条件不在同一个维度上**。

### 3.2 倒排索引：以词条为键

ES 在写入时额外建一张反向的表，把"词条"作为键：

| 文档 id | name |
| --- | --- |
| 1 | 无线降噪耳机 |
| 2 | 有线耳机 |

分词后的倒排表大致是：

| 词条（term） | 文档 id 列表（posting list） |
| --- | --- |
| 无线 | [1] |
| 降噪 | [1] |
| 耳机 | [1, 2] |
| 有线 | [2] |

查询"耳机"时，直接在词条表里找到 `耳机 → [1, 2]`，取出这两条文档即可。整个过程的代价取决于**词条表的规模**，与文档总数基本无关。

所以原文说的"经过两次查询"是成立的，可以补充得更清楚：

1. 第一次查的是**倒排表**：词条 → 文档编号。词条本身有索引（有序词典/前缀结构），是查找而不是扫描。
2. 第二次查的是**文档存储**：用编号取回可用字段（`_source` 或列存结构）。这同样是有索引的定位。

两次都是索引访问，所以虽然步骤多了，整体比全表扫描快几个数量级。

### 3.3 为什么这样"任意位置"也能命中

关键在于它**并不做字符串包含判断**，而是查"有没有这个词条"。`name LIKE '%耳机%'` 的等价操作变成了 term 查询。

但这也带来一个明显的边界：**只有能被分出来的词才能搜到**。如果用户只输入"机"，而"机"不是词典里的词条，那么用 `match` 查询会 0 命中。需要单字、子串级别的匹配时，得换手段：使用 `ngram` 分词器、`wildcard` 查询，或额外建一个按单字切分的字段。**分词粒度直接决定了检索能力的边界**，这一点后面会反复出现。

### 3.4 倒排索引的代价

- **写入放大**：每条文档都要分词并写入倒排表，写入比"直接存一行"慢，占空间也可能更大。
- **更新与删除更贵**：段不可变，改一条等于删旧写新，删除只是标记，靠后台合并（merge）回收空间。
- **只对"按词查文档"有效**：数值范围、聚合统计走的是另外的结构，倒排索引不负责这些。

## 4. 分词器：倒排索引的原料

### 4.1 分析器由三部分组成

一个分析器（analyzer）按固定顺序处理文本：

```text
字符过滤器 character filter → 分词器 tokenizer → 词元过滤器 token filter
```

- **字符过滤器**：在分词前改写原始字符，如去掉 HTML 标签、替换 `&` 为 `and`。
- **分词器（tokenizer）**：必须存在，负责把文本切分成词元。
- **词元过滤器（token filter）**：对切出的词做统一化处理，如转小写、去掉停用词、加同义词。

例如 `<p>I Love 中国</p>` 经过 `html_strip` + `standard` 分词器 + `lowercase`：

```text
<p>I Love 中国</p> → I Love 中国 → [I, Love, 中国] → [i, love, 中国]
```

英文分词相对"简单"，因为单词之间有空格和标点；中文没有天然分隔符，且"不同切法表达不同含义"（"南京市长江大桥"的经典歧义），所以需要基于词典或统计模型的中文分词器。

### 4.2 索引时和搜索时都会分词

同一个字段，同一段文本，会在两个时刻经过分析器：

- **写入**（索引分析）：决定倒排表里有哪些词条。
- **查询**（搜索分析）：把用户输入切成词条，再去倒排表里找。

两者切出来的词必须**对得上**，否则查不到。举个反例：字段写入时用 `ik_max_word`，把"中华人民共和国国歌"切成 `中华人民共和国 / 中华人民 / 中华 / 华人 / 人民共和国 / 人民 / 人 / 民 / 共和国 / 共和 / 和 / 国国 / 国歌`；如果查询时用了 `standard` 分析器，用户输入的"中华人民共和国"会被切成单字，倒排表里没有"中"这个单独的条目，结果就是 0 命中——数据明明在，却搜不到。

因此映射里可以分别指定：

- `analyzer`：写入时使用；
- `search_analyzer`：查询时使用，不写就复用 `analyzer`。

### 4.3 停用词

对检索没有区分意义的词（如"的"、"是"、"the"、"is"）称为**停用词（stopword）**，通常在词元过滤器阶段被丢弃，因此不会进入倒排表，也不会出现在分词结果里。

## 5. 安装 IK 分词器并测试

### 5.1 安装

ES 官方没有中文分词，需要安装插件。IK 是目前最常用的选择，关键词 `analysis-ik`，现由 INFINI Labs 维护（原作者的文档见 [IK 项目 README](https://github.com/infinilabs/analysis-ik)）。

**插件版本必须与 ES 版本一致**，这是最容易踩的坑。推荐用官方命令行安装，从 [INFINI 发布页](https://release.infinilabs.com/) 或 README 找到对应版本地址：

```bash
# Linux / macOS
bin/elasticsearch-plugin install https://get.infini.cloud/elasticsearch/analysis-ik/8.13.4

# Windows（在 ES 安装目录下）
bin\elasticsearch-plugin.bat install https://get.infini.cloud/elasticsearch/analysis-ik/8.13.4
```

也可以先下载 zip，再用 `install file:///路径/插件.zip` 安装。手工解压到 `plugins/` 目录下（原文说的"es-plugin 插件"目录，实际名称是 `plugins`）同样可行，但目录名必须唯一且结构正确，否则 ES 启动时会因插件加载失败直接退出——用命令安装能避免这类问题。

安装完**重启 ES**，然后确认插件已加载：

```text
GET _cat/plugins?v
```

响应里出现 `analysis-ik` 一行即成功；插件没生效时，后续所有用到 `ik_smart` 的请求都会报 `failed to find analyzer [ik_smart]`。

### 5.2 用 `_analyze` 直接观察分词结果

ES 提供了分析器测试接口 `POST /_analyze`，不需要先建索引，可以直接看一段文本被切成什么：

```text
POST /_analyze
{
  "analyzer": "ik_smart",
  "text": "This is ik分词器"
}
```

![Kibana Dev Tools 中执行 POST _analyze，analyzer 为 ik_smart，text 写成单元素数组](/images/es/image-20251202152417686.png)

注意截图里 `"text"` 写成了单元素数组 `["This is ik分词器"]`——`text` 既接受字符串，也接受字符串数组，两者结果一致。

原文在 Kibana Dev Tools 中执行时只写了 `POST` 和 `/_analyze`，因为 Dev Tools 会自动补上 `http://localhost:9200`；用 curl 调用时路径要写全：

```bash
curl -XPOST 'http://localhost:9200/_analyze' -H 'Content-Type: application/json' -d '
{"analyzer":"ik_smart","text":["This is ik分词器"]}'
```

响应结构大致如下（`token` 是词条，`start_offset`/`end_offset` 是它在原文中的字符位置区间，`position` 是词元序号，高亮和短语查询都依赖这些偏移量）：

```json
{
  "tokens": [
    { "token": "ik", "start_offset": 8, "end_offset": 10, "type": "ENGLISH", "position": 0 },
    { "token": "分词器", "start_offset": 10, "end_offset": 13, "type": "CN_WORD", "position": 1 }
  ]
}
```

![ik_smart 的返回结果：只有 ik（8–10，ENGLISH，position 0）和 分词器（10–13，CN_WORD，position 1）两个词元](/images/es/image-20251202152713668.png)

这句话本身有 4 个词（This、is、ik、分词器），结果只剩 2 个。原因是 `This` 和 `is` 命中 **IK 内置的停止词表**（发行包 `config/stopword.dic` 中收录了常见英文虚词），被词元过滤器丢弃了。

推测不如验证，可以打开插件目录确认：

```bash
grep -n '^is$' plugins/analysis-ik/config/stopword.dic
```

```powershell
Select-String -Path plugins\analysis-ik\config\stopword.dic -Pattern '^is$'
```

如果某个业务关键词莫名消失，第一件事就是查这张表（以及你后来添加的扩展停止词）里有没有它。

### 5.3 `ik_smart` 与 `ik_max_word` 的粒度差异

IK 提供两种粒度，同一个接口换 `analyzer` 就能对比：

```text
POST /_analyze
{
  "analyzer": "ik_max_word",
  "text": "中华人民共和国国歌"
}
```

![同一个请求把 analyzer 换成 ik_max_word](/images/es/image-20251206204418001.png)

![ik_max_word 的返回结果：ik、分词器、分词、器 四个词元，position 依次 0→3，偏移量允许重叠](/images/es/image-20251206204447237.png)

同一条"分词器"，细粒度模式下被额外切出"分词"和"器"（类型 `CN_CHAR`），而粗粒度模式只保留"分词器"。

按 IK 官方 README 的说明：

| 分词器 | 粒度 | "中华人民共和国国歌" 的结果 | 适用场景 |
| --- | --- | --- | --- |
| `ik_smart` | 粗粒度（最粗） | 中华人民共和国、国歌 | 查询时减少无关词、提高精度 |
| `ik_max_word` | 细粒度（最细） | 中华人民共和国、中华人民、中华、华人、人民共和国、人民、人、民、共和国、共和、和、国国、国歌 | 写入时尽可能多切，提高召回 |

注意这里有个容易搞错的地方：**`ik_smart` 的结果并不是 `ik_max_word` 结果的子集**（官方 README 明确写了这一点，实测"2022年"在 `ik_smart` 下是一个数量词 `2022年`，在 `ik_max_word` 下却被拆成 `2022` 和 `年`）。原因在于 IK 内部由多个子分词器协作：英文和数字、中文数量词、中日韩字符分别由不同组件切分，粗粒度模式和细粒度模式对这些组件的取舍不同，所以不构成简单的包含关系。这个细节会在第 9 节展开。注意上面那张截图里 `ik_smart` 的两个词元恰好都被 `ik_max_word` 覆盖，看着像子集——那只是"This is ik分词器"这一句话的巧合，不能当规律用。

实践中的常见组合是**写入用 `ik_max_word`、查询用 `ik_smart`**：写入时多切词让更多词条能命中（召回高），查询时少切词避免把查询词拆得太碎导致相关性下降（精度高）。

## 6. 配置扩展词与扩展停止词

### 6.1 为什么需要扩展词

IK 内置词典收录的是通用词。网络热词、新品牌、人名、产品型号（比如"折叠屏"、"遥遥领先"）往往不在其中，会被拆成单字或错误组合，导致搜索结果里那些单字互相干扰，真正的目标文档反而排在后面。解决办法是把这些词加进**扩展词（ext dict）**。

### 6.2 修改配置文件

IK 的配置文件位于插件目录：

```text
plugins/analysis-ik/config/IKAnalyzer.cfg.xml
```

原文提到的两个 `key` 就写在这里。

![IKAnalyzer.cfg.xml 的原始内容：ext_dict 与 ext_stopwords 两个空值 entry，末尾还有被注释掉的远程词典示例](/images/es/image-20251202153831133.png)

文件原始内容如下：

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

- `ext_dict`：扩展词文件名，多个文件用英文分号 `;` 分隔；
- `ext_stopwords`：扩展停止词文件名，同样用分号分隔；
- 末尾被注释掉的两项是远程词典，对应 6.3 节的热更新，默认不启用。

文件名写的是相对 `config` 目录的路径。原文作者把那行改成了文件名本身：

![把 ext_dict 的值改成 ext.dic](/images/es/image-20251202154758594.png)

```xml
<entry key="ext_dict">ext.dic</entry>
```

也就是在 `config` 目录下直接建 `ext.dic`（官方 README 的示例用 `custom/ext.dic` 放在子目录，两种都行，关键是路径写对）。文件内容一行一个词，原文的 `ext.dic` 只有三行：

![ext.dic 内容：王源、蔡徐坤、理塘丁真](/images/es/image-20251202155700729.png)

```text
# config/ext.dic
王源
蔡徐坤
理塘丁真
```

**文件必须是 UTF-8 编码且不带 BOM**，否则第一个词会被当成乱码而失效，这是最常见的"配了没生效"原因。改完重启 ES（或用 6.3 的热更新方式）后生效。

### 6.3 热更新（无需重启）

频繁加词又不想重启，可以让 IK 从 HTTP 地址拉取词典。6.2 节那张 `IKAnalyzer.cfg.xml` 的原图里，末尾两行被注释掉的 `remote_ext_dict` / `remote_ext_stopwords` 就是给这个功能预留的（示例值写着 `words_location`）；取消注释并填上真实地址即可：

```xml
<entry key="remote_ext_dict">http://your-host/dict/ext.dic</entry>
<entry key="remote_ext_stopwords">http://your-host/dict/ext_stopword.dic</entry>
```

这个 HTTP 响应必须带 `Last-Modified` 和 `ETag` 头，内容一行一词、换行为 `\n`。插件会定期请求，任一响应头变化就拉取新词典并重建，无需重启 ES——把文件放在 Nginx 静态目录下就能满足这两个头。这部分是原笔记之外的扩展内容，配置细节见 [IK README 的 Hot-reload Dictionary 一节](https://github.com/infinilabs/analysis-ik#hot-reload-dictionary)。

### 6.4 验证扩展词是否生效

加词前后各执行一次同一段文本，对比 `tokens` 即可。原文把刚加进去的三个名字拼成一句话来测。从结果里的偏移量（0、4、7）倒推，请求的文本应是 `蔡徐坤 王源 理塘丁真`，名字之间各有一个空格：

```text
POST /_analyze
{
  "analyzer": "ik_max_word",
  "text": "蔡徐坤 王源 理塘丁真"
}
```

加词生效后，同样的请求返回三个完整词元：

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

加词之前，这些名字很可能被拆成单字（"蔡""徐""坤"）或错误组合。**判断标准不是整句结果一模一样，而是目标词条是否作为一个完整 `token` 出现在 `tokens` 里**——具体输出会随词典版本变化，不必逐字比对。

## 7. 一次完整的建索引、写数据、搜索

前面都是孤立的概念，现在用一个能直接跑通的小例子把它们串起来。以下语句在 Kibana 的 Dev Tools 中执行（curl 调用时补上 `http://localhost:9200` 前缀，并加 `Content-Type: application/json`）。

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

逐行理解：

- `name`、`description` 是**需要全文搜索**的文本，所以用 `text`，并显式指定 IK 的两个分析器。不指定的话会用默认的 `standard` 分析器，中文会被按单字切分。
- `brand` 用 `keyword`：它是一个整体值（"华为"、"Apple"），要做精确过滤和聚合，切碎反而坏事。`keyword` 也可以再配一个 `text` 类型的子字段，同时满足精确匹配和全文搜索，这里为简洁先省略。
- `price` 用 `integer`：数值比较和范围查询由专门的结构处理，不需要分词。
- 映射一旦生效，**已有字段的类型不能直接修改**，要改类型只能新建索引再 `_reindex` 迁移。所以字段类型要在建索引时想清楚，这是比"表结构设计"更硬的一次性决策。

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

`_id` 也可以不指定，ES 会自动生成 UUID；显式指定便于后续按 id 更新（`POST /product/_update/1`）。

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

- `match` 表示"先分析查询文本，再用得到的词条去倒排表匹配"。用户输入"耳机"被 `search_analyzer`（`ik_smart`）切成 `["耳机"]`，两条文档的 `name` 都包含该词条，于是都命中。
- 返回结果里的 `_score` 是相关性得分，两条文档的得分可能略有差异（字段长度、词频都会影响），按得分降序排列。
- `highlight` 会把命中的词包上 `<em>` 标签返回，常用于搜索页的关键词标红。
- 如果换成 `term` 查询，则**不会分析查询文本**，要求值完全等于词条；查询 `"耳机"` 能命中，查询 `"耳机降噪"` 则 0 命中。

### 7.4 预期结果与常见失败

- **正常结果**：`hits.total.value` 为 2，`hits.hits[]._source` 是写入时的 JSON，`highlight.name` 形如 `["无线降噪<em>耳机</em>"]`。
- **刚写完立刻搜不到**：写入需要等一次 refresh 才对搜索可见（默认 1 秒）。调试时可以手动刷新 `POST /product/_refresh`。
- **报错 `failed to find analyzer [ik_smart]`**：IK 没装、版本与 ES 不匹配，或装完没重启。
- **中文查询 0 命中但数据存在**：先检查字段是不是 `text`（`keyword` 字段用 `match` 时整体当词条匹配），再检查 `analyzer` 和 `search_analyzer` 是否把同一句话切成了不同的词。
- **只命中部分数据**：多半是分词粒度差异，用户的词和文档的词没切成同一个词条，可以先用 `_analyze` 分别看两边结果。

## 8. 基本概念对照

原文用数据库做类比，方向是对的，但要注意 ES 和关系库不是一一对应，尤其是"索引"这个词在 ES 里有多重含义（逻辑上的索引、物理上的 Lucene 索引）。

![MySQL 与 Elasticsearch 概念对照表：Table/Index、Row/Document、Column/Field、Schema/Mapping、SQL/DSL](/images/es/image-20251202163310603.png)

这张图是五行三列（MySQL / Elasticsearch / 说明）：`Table → Index`（索引是文档的集合，类似表）、`Row → Document`（文档就是一条数据，类似行，JSON 格式）、`Column → Field`（字段是 JSON 文档中的键，类似列）、`Schema → Mapping`（映射是索引中文档的约束，例如字段类型约束，类似表结构）、`SQL → DSL`（DSL 是 ES 提供的 JSON 风格请求语句，用来定义搜索条件）。

| ES 概念 | 说明 | 关系数据库类比 | 类比的边界 |
| --- | --- | --- | --- |
| 索引 Index | 同类文档的集合，操作数据的单位 | 表 Table | ES 7.0 起一个索引只有一种映射，不再有 type 概念 |
| 文档 Document | 一条 JSON 记录 | 行 Row | 文档是半结构化的，字段可以不同 |
| 字段 Field | 文档里的键值对 | 列 Column | 字段类型由映射决定，未定义时动态推断 |
| 映射 Mapping | 字段类型与分析器配置 | 表结构 DDL | 已存在字段的类型不能直接改 |
| 分片 Shard | 索引的物理切分 | 分库分表 | 分片数是索引级配置，主分片数创建后不可改 |
| DSL | JSON 查询语句 | SQL | DSL 表达的是查询和聚合，不是通用计算语言 |

关于 type：早期 ES 允许一个索引下定义多种 type（类似"表里的子表"），从 6.0 开始限制、7.0 起彻底移除。今天看到"索引 ≈ 表"就够用了，见到老资料里的 `_type` 不用纠结，详见 [Removal of mapping types](https://www.elastic.co/docs/manage-data/data-store/mapping/removal-of-mapping-types)。

## 9. 误区、校正与边界

这一节区分三类信息：原文的表述、经过核对的结论、以及原笔记没有涉及但容易误解的地方。

### 9.1 文档和字段不能混用

原文"基本概念"里写的是 `字段（Document）：JSON文档中的某一行字段，相当于数据库中的一列`，这里把两个概念叠在了一起。正确的是：**文档（Document）是整条 JSON 记录，字段（Field）是记录里的一个键值对**。写作时把英文名当唯一锚点，就不容易混：`Document` 只有行，`Field` 只有列。

有意思的是，同一份笔记配的对照图（第 8 节那张）写得是对的——"文档（Document）…类似数据库中的行"、"字段（Field）…类似列"。所以这是正文的一句话笔误，不是理解错误。

### 9.2 `ik_max_word` 不是 `ik_smart` 的"进一步细分"

原文说"由结果可知该分词器是对 ik_smart 分词结果的进一步的细分结果"，这个观察在"中华人民共和国国歌"这类纯中文名词上成立，但不是普遍规律。IK 官方 README 特意注明 **`ik_smart` 不是 `ik_max_word` 的子集**：

- `ik_smart` 把"2022年"当作一个数量词，输出 `["2022年"]`；
- `ik_max_word` 把它拆成 `["2022", "年"]`，倒排表里就没有"2022年"这个词条。

原因是 IK 内部由多个子分词器分工：`LetterSegmenter` 处理字母和阿拉伯数字，`CN_QuantifierSegmenter` 处理中文数量词，`CJKSegmenter` 处理中日韩字符形成词典词。两种模式对"数量词要不要合成"的处理不同，所以结果集合互有出入。由此还能推出一个实际影响：**用 `ik_max_word` 建索引、`ik_smart` 查询时，如果查询词恰好是 `ik_max_word` 不认识的合成词（如"2022年"），可能搜不到**，这时要么把查询也换成 `ik_max_word`，要么把该词加入扩展词。原理细节可参考 [IK 分词器实现原理剖析](https://developer.aliyun.com/article/1551677)。

### 9.3 停用词的来源要分清

原文说 `This`、`is` "配置在了默认扩展停止词字典中"。更准确的说法是：它们命中的是 **IK 内置的停止词表 `config/stopword.dic`**；而配置文件里的 `ext_stopwords` 是**你自己追加**的扩展停止词，两者都会在词元过滤阶段生效。排查"某个词莫名消失"时，这两张表都要查。

### 9.4 ES 是近实时，不是实时

写入成功的响应不代表立刻能搜到。文档先进入内存缓冲，默认 1 秒一次的 refresh 才让它对搜索可见（[Near real-time search](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search)）。这意味着"下单后立刻按订单号搜索"可能短暂查不到。需要更快的可见性时可以调小 `refresh_interval` 或写入时指定 `refresh=true`，代价是写入吞吐下降——refresh 会频繁产生小段，加重合并压力。

### 9.5 不要拿 ES 当唯一主存储

它是搜索和聚合引擎，不是事务数据库：没有跨文档事务，更新和删除代价高，refresh 有延迟，一致性需要自己保证。常见架构是 **MySQL 存权威数据，同步一份到 ES 只做检索**，同步方式有双写、Canal 订阅 binlog、Logstash 等。引入 ES 后要额外设计"数据不一致时如何重建索引"，这是比分词器更影响生产稳定性的问题。

### 9.6 "两次查询"仍然很快，但有前提

原文的结论成立：一次查倒排表、一次按编号取文档，两次都是索引访问。前提是**查的词条确实在倒排表里**。如果查询退化成 `wildcard`（`*耳机*`）或前导通配的模式查询，倒排索引就只能退化为逐词遍历，性能会显著下降——这也是为什么分词质量直接决定检索效果和性能。

## 10. 总结与下一步

可以迁移到其他检索系统的几条要点：

1. **倒排索引换的是索引的键**：从"文档 id → 内容"变成"词条 → 文档 id"，代价在写入和存储，收益在查询。
2. **分词决定检索边界**：能搜到的永远是"能切成词条"的东西，分词粒度、词典、`analyzer`/`search_analyzer` 的一致性共同决定召回与精度。
3. **逻辑与物理分开看**：索引是逻辑单位，分片/段是物理结构；你能控制的是索引级配置（分片数、刷新间隔、映射），不能直接控制段。
4. **近实时是设计约束不是 bug**：需要实时一致性时，答案通常在 MySQL 一侧，而不是把 ES 的 refresh 调到 0。

接下来值得按顺序深入的方向：

- **DSL 查询**：`match`、`term`、`range`、`bool` 组合，以及 `match_phrase`（依赖词条位置）与 `term` 的区别；
- **映射设计**：`text` 与 `keyword`、多字段（`fields`）、动态映射的风险，以及字段数量爆炸对集群的影响；
- **聚合分析**：`terms`、`date_histogram` 等，这是 ES 叫"分析引擎"的另一半能力；
- **数据同步**：Canal / Logstash 把 MySQL 数据同步到 ES，以及别名（alias）+ 重建索引如何实现无损切换；
- **中文分词进阶**：同义词、拼音、自定义词典热更新，以及向量检索（`dense_vector`）替代关键词匹配的场景。

## 11. 参考资料

- [Elasticsearch index fundamentals](https://www.elastic.co/docs/manage-data/data-store/index-basics)：索引、文档、映射、分片组成的官方说明
- [Near real-time search](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search)：refresh、段与近实时的机制
- [Text analysis: anatomy of an analyzer](https://www.elastic.co/docs/manage-data/data-store/text-analysis/anatomy-of-an-analyzer)：字符过滤器、分词器、词元过滤器
- [Test an analyzer](https://www.elastic.co/docs/manage-data/data-store/text-analysis/test-an-analyzer) 与 [Analyze API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-analyze)：`_analyze` 的用法
- [Removal of mapping types](https://www.elastic.co/docs/manage-data/data-store/mapping/removal-of-mapping-types)：type 概念的演进
- [IK Analysis for Elasticsearch（GitHub）](https://github.com/infinilabs/analysis-ik)：安装方式、两种粒度差异、词典与热更新配置
- [IK 分词器实现原理剖析](https://developer.aliyun.com/article/1551677)：`ik_smart` 与 `ik_max_word` 为何互不包含
