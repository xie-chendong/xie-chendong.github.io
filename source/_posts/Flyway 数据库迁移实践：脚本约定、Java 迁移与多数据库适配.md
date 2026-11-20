---
title: "Flyway 数据库迁移实践：脚本约定、Java 迁移与多数据库适配"
description: "把手工核对的建表 SQL 变成随应用启动自动执行的迁移：介绍迁移脚本格式、schema history 表与 checksum 校验、Java 迁移的适用场景，以及 Flyway常见的启动失败。"
date: 2026-11-20
tags: [Flyway]
categories:
  - 工具
  - Flyway
---

# Flyway 数据库迁移实践：脚本约定、Java 迁移与多数据库适配

## 1. 没有迁移工具时，数据库结构靠人肉同步

一个项目要"第一次拉下来就能跑起来"，除了代码，还得有数据库。手工步骤通常是：打开客户端 → 找到建表 SQL → 按顺序执行 → 再跑一遍初始化数据。问题出在换环境之后：

- 新同事本地少执行了一个 `ALTER TABLE`，报错信息跟真实原因隔着三层；
- 测试库和生产库的表结构不一样，谁也说不清差在哪；
- 上线时要执行的 DDL 散落在聊天记录里，漏一条就是一次事故。

**Flyway** 解决的就是这件事：把数据库变更写成有版本号的脚本放进代码仓库，应用启动时自动检查"哪些脚本还没执行过"，按顺序执行掉，并把执行记录写进一张表。这样数据库结构和代码版本一起走 Git，环境差异变成"迁移到第几个版本"的差异。

一个前提要先说清：**Flyway 社区版不会帮你创建数据库本身**（`CREATE DATABASE`）。它只在已存在的库里建表、改表、插数据。所以目标库得先建好，或者用 MySQL 的 `createDatabaseIfNotExist=true` 之类的手段预置。

## 2. 它做什么：启动时的三步

应用启动时，Flyway 拿到数据源后会依次做三件事：

```
读取 locations 下的脚本
        │
        ├─► 1. 读 flyway_schema_history（不存在就创建）
        │        拿到已执行过的脚本版本与 checksum
        │
        ├─► 2. 校验：本地脚本 vs 历史记录
        │        有未执行的 → 待执行列表
        │        已执行的脚本内容变了 → checksum 不匹配，启动失败
        │
        └─► 3. 执行：按版本升序逐个跑，每跑完一个往历史表插一行
```

三个结论直接决定了后面所有用法：

- **状态存在数据库里**，不在代码里。所以同一套脚本对着不同库跑，各自的进度互不影响；
- **已执行的脚本不能改**。改了就触发 checksum 校验失败，这是 Flyway 防止"脚本和线上库对不上"的核心机制；
- **执行顺序由版本号决定**，不是文件的时间顺序，也不是你提交的顺序。

那张记录表叫 `flyway_schema_history`（旧版本叫 `schema_version`），里面存版本号、描述、脚本名、checksum、执行时间、是否成功。排查"这个库到底迁移到哪一步"时，先看它。

## 3. 接入：依赖与最小配置

### 3.1 Maven 依赖

Flyway 10 把各数据库的支持拆成了独立模块，MySQL 必须额外加 `flyway-mysql`：

```xml
<!-- 核心包必须 -->
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-core</artifactId>
  <version>10.12.0</version>
</dependency>
<!-- MySQL 适配，从 Flyway 10 开始必须单独引入 -->
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-mysql</artifactId>
  <version>10.12.0</version>
</dependency>
```

两个版本的注意点：`flyway-mysql` 的版本**必须和 `flyway-core` 完全一致**，否则会出现类找不到或方法签名不匹配。如果用 Spring Boot 的 parent/BOM 统一管理版本，两者都别手写版本号；一旦决定手写，就两个一起写。

### 3.2 配置

以 MySQL 为例：

```yml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: ${FILEMANAGE_DB_URL:jdbc:mysql://localhost:3306/zfile-study?serverTimezone=Asia/Shanghai}
    username: ${FILEMANAGE_DB_USER:root}
    password: ${FILEMANAGE_DB_PASSWORD:}

  flyway:
    enabled: true                        # 默认就是 true，写上是为了便于临时关闭
    clean-disabled: true                 # 禁止 clean（会清空整个库），Flyway 9 起默认值也是 true
    out-of-order: true                   # 允许补执行版本号小于当前最大版本的脚本
    ignore-migration-patterns: versioned:missing   # 忽略"已执行过的脚本被删除"这类校验错误
    locations: classpath:db/migrate      # 脚本目录
```

每一项都在改行为，重点是后三项：

**`out-of-order`**：为 `true` 时，如果你新加了一个版本号比当前最大值小的脚本，它仍然会执行。适合"给老分支补一个漏掉的脚本"，但会让不同环境的执行顺序不一致。团队协作时建议保持默认的 `false`，让版本号顺序等于执行顺序。

**`ignore-migration-patterns`**：开发阶段删掉或重命名一个已经执行过的脚本很常见，Flyway 会因此报 `Validate failed`。`versioned:missing` 表示忽略"有版本号的脚本在本地缺失"这一类问题。它只是让校验放行，不会从历史表里删记录。

**`locations`** 支持三个进阶用法：

```yml
# 同时读类路径 + 服务器外部目录（外部目录便于不改镜像就能热修脚本）
locations: classpath:db/migration,filesystem:/opt/sql/migrate

# 按数据库厂商自动选子目录：{vendor} 会被解析成 mysql / sqlite / postgresql 等
locations: classpath:db/migration/{vendor}
```

`{vendor}` 是按 JDBC 连接推断出来的数据库名，所以 `db/migration/mysql/V1__init.sql` 和 `db/migration/sqlite/V1__init.sql` 可以并存，同一份代码连哪种库就读哪个目录。这是**同一项目适配多种数据库时成本最低的做法**。

### 3.3 给已有库接入 Flyway

如果库里已经有表（比如从别的项目迁过来的），直接启动 Flyway 会因为"表已存在"而失败。这时用 baseline：

```yml
spring:
  flyway:
    baseline-on-migrate: true
    baseline-version: 1        # 把现有结构视为版本 1，之后的脚本从 1.x 或 2 开始
```

`baseline` 会在历史表里写一条"起点"记录，表示"当前库已经是最新到某个版本了"，之后新增的脚本才会执行。

## 4. 迁移脚本的三种前缀

脚本放在 `locations` 指的目录下，命名规则决定了 Flyway 怎么处理它。

### 4.1 V：版本化脚本（最常用）

```
V<版本>__<描述>.sql
```

例如 `V1__create_user_table.sql`、`V1.1__add_user_email_index.sql`。

- 版本号后是**两个下划线**，描述里用下划线分词；
- 按版本升序执行，每个版本**只执行一次**；
- 版本支持多段：`1`、`1.1`、`1_1` 都是合法版本号，全局唯一即可（注意 `1.1` 和 `1_1` 是同一个版本，别两个都用）；
- 执行成功后**禁止修改和删除**。改内容会 checksum 不匹配，删文件会触发 missing 校验（除非配了 `ignore-migration-patterns`）。

### 4.2 R：可重复脚本

```
R__<描述>.sql        # 注意：没有版本号
```

适合视图、存储过程、函数、触发器这类"每次都要是最新定义"的对象。

- 每次**文件内容变化（checksum 变了）就在启动时重跑一次**，内容不变则跳过；
- 因此 SQL 必须**幂等**：用 `CREATE OR REPLACE VIEW`，别用裸 `CREATE VIEW`；
- 执行顺序在所有版本化脚本之后，多个 R 脚本之间按文件名 ASCII 排序。

### 4.3 U：回滚脚本（社区版没有）

```
U<版本>__<描述>.sql
```

用来撤销对应 V 版本的变更。需要说清楚的是：**这是商业版（Teams / Enterprise）的功能，社区版不支持**。社区版没有"一键回滚"，回滚就是再写一个 V 脚本把变更改回去。与其指望 undo，不如让每个脚本的变更粒度足够小、可逆。

## 5. 用 Java 写迁移

有些迁移不只是 SQL，还要调用项目里的方法，比如"把明文配置加密后写回"。这时可以写一个 Java 迁移类，让 Flyway 直接执行它：

```java
// 类名必须符合 V<版本>__<描述> 的规则，Flyway 从类名解析版本与描述
@Component
public class V29__Encrypt_existing_agent_api_key extends BaseJavaMigration {

    private final AgentApiKeyCipher cipher;

    public V29__Encrypt_existing_agent_api_key(AgentApiKeyCipher cipher) {
        this.cipher = cipher;
    }

    @Override
    public void migrate(Context context) throws Exception {
        try (PreparedStatement select = context.getConnection().prepareStatement(
                     "SELECT id, value FROM system_config WHERE name = 'agentApiKey' AND value IS NOT NULL");
             PreparedStatement update = context.getConnection().prepareStatement(
                     "UPDATE system_config SET value = ? WHERE id = ?");
             ResultSet rows = select.executeQuery()) {
            while (rows.next()) {
                String plaintext = rows.getString("value");
                if (!plaintext.isBlank()) {
                    update.setString(1, cipher.encrypt(plaintext));
                    update.setLong(2, rows.getLong("id"));
                    update.addBatch();
                }
            }
            update.executeBatch();
        }
    }
}
```

几个关键点：

- **类名就是版本号**。`V29__Encrypt_existing_agent_api_key` 对应版本 `29`、描述 `Encrypt existing agent api key`，和 SQL 脚本共用同一套版本序列，不能重号；
- 加 `@Component` 后 Spring Boot 会自动收集容器里的 `JavaMigration` Bean 注册给 Flyway，所以能直接注入 `AgentApiKeyCipher` 这类业务 Bean——这正是纯 SQL 做不到的事；
- `context.getConnection()` 拿到的就是本次迁移使用的连接，不要自己再建数据源；
- Java 迁移**通常不参与 checksum 校验**（历史表里的 checksum 为空），改类内容不会触发校验失败，但也**不会重跑**。想重跑只能提升版本号，或手工删掉历史表里的对应记录。

批量更新那段用 `addBatch` + `executeBatch` 而不是逐行 `executeUpdate`，数据量大时差别很明显。

## 6. 多数据库：`{vendor}` 还是自己写代码

`{vendor}` 已经覆盖了绝大多数"按厂商选目录"的场景。只有在目录结构与 vendor 名对不上时才需要自己写，比如 MySQL 的脚本目录叫 `migration/mysql-sql`：

```java
@Configuration
public class FlywayConfig {

    @Bean
    public FlywayConfigurationCustomizer flywayLocationsCustomizer(Environment env) {
        return configuration -> {
            String url = env.getProperty("spring.datasource.url", "");
            if (url.startsWith("jdbc:mysql")) {
                configuration.locations("classpath:db/migration/mysql");
            } else if (url.startsWith("jdbc:sqlite")) {
                configuration.locations("classpath:db/migration/sqlite");
            }
        };
    }
}
```

和"读 `driver-class-name` 再比较类名"的写法相比，这里改成**判断 JDBC URL 前缀**，原因有两个：

- `driver-class-name` 可以不配置——Spring 会从 URL 推出驱动，此时读配置得到 `null`，按类名分支的代码会静默落进默认分支（通常是 MySQL），在 SQLite 环境下用错脚本；
- URL 是 `DataSource` 的唯一来源，判断它比判断派生属性更接近事实。

另外注意：`@Bean` 的 `FlywayConfigurationCustomizer` 是在 Flyway 属性绑定之后执行的，所以它**覆盖** `spring.flyway.locations` 的值。两种方式不要同时配，否则看到的行为和你预期的不一致。

## 7. 常见失败与运维要点

**`Validate failed: Migrations have failed validation`**：最典型的原因是改了一个已执行脚本的内容。处理方式二选一——把脚本内容改回去，或者用 `flyway repair`（Maven 插件目标是 `flyway:repair`，Flyway CLI 是 `flyway repair`）重算历史表里的 checksum。要记住 `repair` 只修"记录和文件不一致"的表象，不会补跑数据，逻辑层面已经错的地方仍需手动处理。

**MySQL 的 DDL 不在事务里**。Flyway 会尽量把单个迁移放进事务，但 MySQL 的建表、改表语句是隐式提交的，脚本执行到一半失败会留下"改了一半"的结构。所以一个 V 脚本要么足够小，要么写成可重入的，别把十几个 DDL 塞进一个脚本。

**多实例同时启动**。Flyway 用数据库里的锁协调并发，正常情况下只会有一个实例执行迁移，其他实例等待。但如果迁移脚本执行很久，会拖慢所有实例的启动——把耗时长的数据迁移从启动流程里拆出去，用独立任务执行。

**生产环境的几条习惯**：

- 只用 `V` 和 `R`，不用 `clean`，不依赖 undo；
- 已执行的脚本不改，只加新的（要改结构就新增一个版本）；
- `out-of-order` 保持 `false`，版本号顺序等于执行顺序；
- 上线前在预发库完整跑一遍，看 `flyway_schema_history` 里有没有失败记录。

## 8. 小结

- Flyway 把"数据库变更"变成有版本号的代码，靠 `flyway_schema_history` 记录进度、靠 checksum 防止已执行脚本被偷改。
- 脚本就三种：`V` 版本化（执行一次、不可改）、`R` 可重复（内容变了才重跑、必须幂等）、`U` 回滚（社区版没有）。
- 只有 SQL 表达不了的迁移才用 Java 迁移类：类名即版本号，`@Component` 让它能注入业务 Bean，但它不参与 checksum 校验、也不会因改动而重跑。
- 多数据库优先用 `{vendor}`；自己写 `FlywayConfigurationCustomizer` 时判断 JDBC URL 而不是 `driver-class-name`。
- 上线失败的高频原因就三类：改了已执行脚本、MySQL DDL 半途失败、社区版做了商业版才能做的事。

下一步如果想继续深入，可以看看 Flyway 与 Gradle/Maven 插件在 CI 里的用法（把校验放到构建阶段，而不是等应用启动才炸），以及 `repeatable` 脚本怎么配合视图做灰度。
