# 7.3 SQL 优化
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 全景：三条面试主线与环境约定](#1-全景三条面试主线与环境约定)
- [2. 一条 SQL 的完整旅程](#2-一条-sql-的完整旅程)
- [3. EXPLAIN：三种输出格式与两个兄弟命令](#3-explain三种输出格式与两个兄弟命令)
- [4. EXPLAIN 十二列逐列读懂](#4-explain-十二列逐列读懂)
- [5. type 访问类型排行榜：面试的及格线](#5-type-访问类型排行榜面试的及格线)
- [6. Extra：好好先生与坏家伙](#6-extra好好先生与坏家伙)
- [7. 实验一：建库灌数据，亲眼看执行计划变化](#7-实验一建库灌数据亲眼看执行计划变化)
- [8. 索引失效八大场景：背后的统一逻辑](#8-索引失效八大场景背后的统一逻辑)
- [9. 优化器选错了怎么办](#9-优化器选错了怎么办)
- [10. 慢查询日志：原理与参数](#10-慢查询日志原理与参数)
- [11. 一条 SQL 进慢日志的四步判定与日志字段](#11-一条-sql-进慢日志的四步判定与日志字段)
- [12. 实验二：开慢日志、造一条慢 SQL、读日志](#12-实验二开慢日志造一条慢-sql读日志)
- [13. mysqldumpslow 与 pt-query-digest：日志要聚合着看](#13-mysqldumpslow-与-pt-query-digest日志要聚合着看)
- [14. 深分页与 COUNT：两大经典慢查询](#14-深分页与-count两大经典慢查询)
- [15. ORDER BY、GROUP BY 与 JOIN 优化](#15-order-bygroup-by-与-join-优化)
- [16. 什么时候才轮到分库分表](#16-什么时候才轮到分库分表)
- [17. 垂直拆分与水平拆分](#17-垂直拆分与水平拆分)
- [18. 分片键选择与路由算法](#18-分片键选择与路由算法)
- [19. 分布式 ID：雪花算法与它的替代者](#19-分布式-id雪花算法与它的替代者)
- [20. 实验三：用 Python 模拟分片路由与雪花算法](#20-实验三用-python-模拟分片路由与雪花算法)
- [21. 分库分表后的四大难题](#21-分库分表后的四大难题)
- [22. 中间件选型：客户端模式与代理模式](#22-中间件选型客户端模式与代理模式)
- [23. 踩坑清单](#23-踩坑清单)
- [24. 面试真题](#24-面试真题)
- [25. 参考资料](#25-参考资料)
- [26. 上一节 | 下一节](#26-上一节--下一节)

---

## 1. 全景：三条面试主线与环境约定

7.1 讲了索引和事务的原理，7.2 讲了用 Redis 把请求挡在数据库前面。这一章回答剩下的三个问题，正好对应面试的三条主线：

- **执行计划线**：这条 SQL，MySQL 到底打算怎么执行？走没走索引、扫了多少行、有没有额外排序？工具是 `EXPLAIN`。面试官从"EXPLAIN 看哪几列"一路追问到 type 排行榜、key_len 计算、索引失效场景。
- **慢查询线**：线上哪些 SQL 慢？怎么找到它们、怎么读懂日志、怎么改？工具是慢查询日志加 `mysqldumpslow`。这条线考的是真实排障能力，深分页和 COUNT 是两道必考的应用题。
- **分库分表线**：单机实在扛不住了怎么办？什么时候拆、按什么拆、拆完主键怎么生成、跨库查询和事务怎么办？这条线考的是架构视野，C/C++ 后端和系统软件岗位尤其爱问。

三条线是递进关系：**先看懂执行计划，再定位慢查询，优化到极限了才考虑分库分表**。顺序反了就是过度设计。

本章环境约定：

1. 命令基于 **MySQL 8.0**（个别特性标注引入版本），用 `mysql` 客户端连接你自己的实例逐条粘贴执行。没有环境的话，用系统包管理器装 `mysql-server`，或用 Docker 起一个 `mysql:8.0` 容器（root 口令自行设置，本文不出现任何口令）。
2. 实验统一在 **`sql_lab` 库**里做，表名、数据都是演示用的，做完可以整库删除，不碰任何业务数据。
3. 观察类命令（`EXPLAIN`、`SHOW VARIABLES`、`SELECT`）全部**只读**，随便跑；`SET GLOBAL`、`ALTER TABLE`、`EXPLAIN ANALYZE`、`DROP DATABASE` 这类会改实例状态或真正执行语句的命令都标了**慎用**，只在你自己的实验实例上做。
4. 实验三是纯 Python 脚本，不依赖 MySQL，`python3` 直接运行。
5. 下文代码块里，sql 块是可直接粘贴的客户端语句，`--` 后面是中文注释；bash 块是 shell 命令；text 块是示意图或预期输出。

## 2. 一条 SQL 的完整旅程

面试热身题："一条 SELECT 语句从敲下回车到返回结果，中间发生了什么？"能把这条链路讲顺，后面所有优化手段你都知道作用在哪一环：

```text
客户端（mysql 命令 / 程序里的驱动）
   │ ① 连接管理：TCP 握手、账号认证、分配会话线程
   ▼
连接器
   │ ② 解析器：词法分析 + 语法分析，把 SQL 变成解析树
   │ ③ 预处理器：检查表和列是否存在、检查权限
   ▼
优化器
   │ ④ 生成执行计划：选哪个索引、多表按什么顺序连、
   │    子查询怎么改写——基于成本（cost）比较多个候选方案
   ▼
执行器
   │ ⑤ 按计划一行一行调用存储引擎接口，汇总结果
   ▼
InnoDB 存储引擎
     ⑥ 缓冲池、B+ 树、undo/redo log（7.1 讲过的那一套）
```

几个必须知道的细节：

1. **优化器是基于成本的**。它估算每个候选方案要读多少页、比较多少行，挑一个"算起来最便宜"的。注意是"估"——统计信息不准时它会选错（第 9 节）。
2. **MySQL 8.0 彻底移除了查询缓存**。老版本会把 SELECT 结果整段缓存，但表一有写入整个缓存就失效，写多读少的场景命中率极低还添锁竞争，8.0 直接删掉了这个功能。面试再说"MySQL 有查询缓存"就露怯了，缓存这件事交给了应用层的 Redis（7.2）。
3. **执行器和引擎是分层的**。`Rows_examined` 这类指标统计的是服务层检查的行数，引擎内部的处理不完全计入——读慢日志时会用到这个区别。
4. 优化发生在第④步，所以 `EXPLAIN` 看到的正是优化器的产出；而慢不慢要到第⑤⑥步真正执行才知道，所以有了 `EXPLAIN ANALYZE` 和慢查询日志。

## 3. EXPLAIN：三种输出格式与两个兄弟命令

`EXPLAIN` 加在语句前面，让 MySQL 展示"我打算怎么执行"，**不真正执行**。它支持 SELECT、DELETE、INSERT、REPLACE、UPDATE（8.0.19 起还支持 TABLE 语句）。

三种输出格式：

| 格式 | 写法 | 特点 | 什么时候用 |
|------|------|------|-----------|
| TRADITIONAL | `EXPLAIN SELECT ...` | 默认，一行一张表的表格 | 日常快速看一眼 |
| JSON | `EXPLAIN FORMAT=JSON SELECT ...` | 信息最全，带 cost 明细、used_key_parts | 想看优化器算的成本 |
| TREE | `EXPLAIN FORMAT=TREE SELECT ...` | 8.0.16 引入，树状展示迭代器嵌套，唯一能显示 hash join 的格式 | 看多表 join 的真实执行结构 |

8.0.32 起可以用系统变量 `explain_format` 改默认格式，`FORMAT=` 选项优先级更高。

两个兄弟命令，面试爱考它们的区别：

1. **`EXPLAIN ANALYZE SELECT ...`**（8.0.18 引入）：**真正执行语句**，在 TREE 格式上叠加每个迭代器的实际耗时（毫秒）、实际行数、循环次数，和预估值并排显示。这是核对"优化器估得准不准"的最直接手段。**慎用**：它会真的跑，对 UPDATE/DELETE 使用会真的改数据，生产上只对 SELECT 用，且大查询本身就有负载。
2. **`EXPLAIN FOR CONNECTION 连接ID`**：不重新优化，直接看某个连接**正在执行**的语句的执行计划。线上有条 SQL 跑了十分钟还没完，用它在另一个会话里看计划，不用等它跑完。

```sql
-- 只读：看一条语句的三种计划
EXPLAIN SELECT * FROM orders WHERE user_id = 42;
EXPLAIN FORMAT=JSON SELECT * FROM orders WHERE user_id = 42;
EXPLAIN FORMAT=TREE SELECT * FROM orders WHERE user_id = 42;
```

`EXPLAIN ANALYZE` 的输出长这样（TREE 结构，每个节点两组数字）：

```text
-> Filter: (orders.user_id = 42)  (cost=... rows=100)
                                  (actual time=0.05..0.31 rows=100 loops=1)
   -> Index lookup on orders using idx_user_status (user_id=42)
      (cost=... rows=100) (actual time=0.04..0.28 rows=100 loops=1)
```

读法：`cost/rows` 是优化器的**预估**，`actual time=首行耗时..总耗时 rows=实际行数 loops=循环次数` 是**实测**。预估 100 行、实际 10 万行，说明统计信息失真，优化器就是被这个误差带偏的。

## 4. EXPLAIN 十二列逐列读懂

默认表格输出一共十二列，每一行对应计划里的一张表。逐列过一遍：

| 列 | 含义 | 重点记什么 |
|----|------|-----------|
| id | SELECT 的编号 | 子查询/UNION 会有多个 id；id 相同从上往下执行，不同则大的先执行 |
| select_type | 查询类型 | SIMPLE 简单查询；PRIMARY 最外层；SUBQUERY 子查询；DERIVED 派生表；DEPENDENT 开头=相关子查询，警惕 |
| table | 表名 | `<derivedN>` 是 id=N 的派生表结果；`<unionM,N>` 是合并结果 |
| partitions | 命中的分区 | 非分区表为 NULL |
| type | 访问类型 | **最重要的一列**，下一节专门讲 |
| possible_keys | 候选索引 | 优化器"考虑过"哪些索引 |
| key | 实际选中的索引 | NULL 就是没走索引；可能出现不在 possible_keys 里的覆盖索引 |
| key_len | 使用的索引长度（字节） | 判断联合索引实际用了几列 |
| ref | 与索引比较的对象 | const 常量、具体列名、func 函数结果 |
| rows | 预估要检查的行数 | InnoDB 里是估计值，不是精确值 |
| filtered | 条件过滤后剩余行的百分比 | rows × filtered ≈ 传给下一张表的行数 |
| Extra | 附加信息 | 好坏信号都在这，第 6 节专门讲 |

三个高频追问点：

**① key_len 怎么算？** 它告诉你联合索引实际用到了前几列。计算规则（以 utf8mb4 为例）：

| 列类型 | 占用字节 | 说明 |
|--------|---------|------|
| INT NOT NULL | 4 | 定长整数 |
| INT（可 NULL） | 5 | 可 NULL 的列多 1 字节标记位 |
| TINYINT NOT NULL | 1 | |
| BIGINT NOT NULL | 8 | |
| DATETIME NOT NULL | 5 | 8.0 的 DATETIME 占 5 字节 |
| VARCHAR(32) NOT NULL | 32×4+2=130 | utf8mb4 每字符按 4 字节算，变长列再加 2 字节长度前缀 |

比如联合索引 `(user_id INT NOT NULL, status TINYINT NOT NULL)`：key_len=4 说明只用了 user_id；key_len=5 说明两列都用上了。**建索引时列尽量 NOT NULL**，省空间也省 key_len，这是能直接说给面试官听的细节。

**② rows 是估的。** InnoDB 的 rows 来自统计信息采样，和真实行数可能有数量级偏差。多表 join 时把各行 rows **相乘**，能粗略判断这个 join 总共要检查多少行——官方文档就是这么教的。乘积上亿，计划肯定有问题。

**③ key 可能不在 possible_keys 里。** 当候选索引都不适合定位行、但查询要的列恰好全在另一个索引里时，优化器会直接扫那个索引（覆盖扫描），此时 key 显示它而 possible_keys 里没有它。看到这个别以为是 bug。

## 5. type 访问类型排行榜：面试的及格线

type 描述"怎么从表里找行"，官方从最好到最坏排序如下（省略极少见的 fulltext 等，保留主干）：

| 排名 | type | 含义 | 典型场景 |
|------|------|------|---------|
| 1 | system | 表只有一行 | const 的特例，几乎见不到 |
| 2 | const | 主键/唯一索引等值匹配，最多一行 | `WHERE id = 1` |
| 3 | eq_ref | join 时被驱动表用主键/唯一非空索引等值匹配，每组合一行 | `a JOIN b ON a.id = b.a_id`，b.a_id 是主键 |
| 4 | ref | 普通索引等值匹配，可能多行 | `WHERE user_id = 42`（普通索引） |
| 5 | ref_or_null | ref 基础上再补查 NULL | `WHERE k = 42 OR k IS NULL` |
| 6 | index_merge | 多个索引各查一遍再合并 | OR 两边各有索引 |
| 7 | range | 索引范围扫描 | `BETWEEN`、`>`、`IN()`、`LIKE 'abc%'` |
| 8 | index | **全索引扫描**：把整棵索引树扫一遍 | 覆盖索引但无定位条件，或按索引顺序读全表 |
| 9 | ALL | **全表扫描**：把整张表扫一遍 | 没索引可用 |

（完整榜单里还有 unique_subquery / index_subquery 两个 IN 子查询专用类型，排在 index_merge 和 range 之间，见到知道是子查询被优化成索引查找即可。）

面试口径：

1. **核心业务查询至少到 range，争取 ref，const/eq_ref 最好**。这是广为流传的及格线，说的时候补一句"小配置表全扫无所谓"，显得你真懂而不是背的。
2. **index 不是好消息**。名字里有 index 不代表快——它是把整棵索引树从头扫到尾，只比 ALL 少了读数据行的开销（覆盖时）。十万行的表 type=index 照样慢。
3. **const 和 eq_ref 的区别**：const 是优化阶段就拿常量定位读一次，整行当常量用；eq_ref 是执行阶段对前面表的每一行组合去被驱动表定位一次。都走唯一索引，但一个发生在优化期一个在执行期。
4. range 的 ref 列是 NULL（没有固定比较对象，比较的是范围）；ref 的 ref 列是 const 或具体列。

## 6. Extra：好好先生与坏家伙

Extra 一列是信号密度最高的地方。先记两个坏家伙，官方原话就是"想快就盯着它们"：

| Extra 值 | 好/坏 | 含义 | 怎么消除 |
|----------|-------|------|---------|
| Using filesort | 坏 | 无法借助索引顺序，需要额外一趟排序 | 让 ORDER BY 的列接在索引等值列后面（第 15 节） |
| Using temporary | 坏 | 需要建临时表存中间结果，常见于 GROUP BY 和 ORDER BY 列不一致 | 调整索引或改写 SQL |
| Using index | 好 | **覆盖索引**：要的列全在索引里，不用回表 | 保持住，别随手加 SELECT * |
| Using index condition | 好 | **索引条件下推（ICP）**：先在索引层过滤，不满足就不回表 | 5.6 引入，自动生效 |
| Using where | 中性 | 服务层还要按 WHERE 再过滤一遍 | 配合 type 看：ALL + Using where 说明在全表里挑行 |
| Using join buffer (hash join) | 中性 | join 列没索引，8.0.18 起用哈希连接兜底 | 给被驱动表 join 列建索引，升级成 ref/eq_ref |
| Using index for skip scan | 中性 | 8.0.13 引入的跳跃扫描：联合索引首列基数很低时，跳过首列直接用第二列 | 是兜底优化，不如正经满足最左前缀 |
| Backward index scan | 中性 | 8.0 降序索引，反向扫索引 | 混合升降序排序时建对应方向的索引 |

三个容易讲错的点：

1. **Using filesort 不一定写磁盘文件**。数据量小于 sort_buffer_size 时在内存里排，也叫 filesort。它的本质是"额外一趟排序"，不是"一定落盘"。面试说"filesort 就是磁盘排序"会被追问翻车。
2. **Using index 和 Using index condition 不是一回事**。前者是覆盖索引（压根不回表），后者是 ICP（还是要回表，但先用索引里的列把不合格的行筛掉，少回表）。一字之差，机制完全不同。
3. **hash join 是 8.0.18 的新兜底**。等值 join 且 join 列没索引时，老版本用 Block Nested-Loop（被驱动表反复全扫），8.0.20 起 BNL 被移除，统一用 hash join：小表建哈希表、大表探测，一遍扫完。看到 `Using join buffer (hash join)` 说明该建索引了，但也要知道它比老版本的 BNL 快得多。

## 7. 实验一：建库灌数据，亲眼看执行计划变化

光看表格没感觉，建一张十万行的表，亲手把执行计划从 ALL 优化到 ref。全程在 `sql_lab` 实验库操作。

**① 建库建表（慎用：创建实验库表）**

```sql
-- 实验专用库，做完可整库删除
CREATE DATABASE IF NOT EXISTS sql_lab DEFAULT CHARACTER SET utf8mb4;
USE sql_lab;

-- 订单演示表：先故意不建二级索引，一会儿对比
CREATE TABLE orders (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  user_id     INT NOT NULL,                -- 买家 ID，0~999
  status      TINYINT NOT NULL,            -- 订单状态，0~3
  amount      DECIMAL(10,2) NOT NULL,      -- 金额
  remark      VARCHAR(64) NOT NULL DEFAULT '',
  create_time DATETIME NOT NULL
) ENGINE=InnoDB;
```

**② 灌十万行数据（慎用：写入实验表）**

```sql
-- 递归 CTE 默认最多递归 1000 层，先调大会话级上限（只影响当前连接）
SET SESSION cte_max_recursion_depth = 200000;

-- 用递归 CTE 生成 1~100000 的序列，一次插入十万行
INSERT INTO orders (user_id, status, amount, create_time)
WITH RECURSIVE seq(n) AS (
  SELECT 1
  UNION ALL
  SELECT n + 1 FROM seq WHERE n < 100000
)
SELECT n % 1000,                          -- user_id 均匀分布在 0~999
       n % 4,                             -- status 均匀分布在 0~3
       ROUND(RAND() * 1000, 2),           -- 随机金额
       NOW() - INTERVAL (n % 86400) SECOND
FROM seq;
```

**③ 没有索引时的计划（只读）**

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 42;
```

预期：`type=ALL`，`key=NULL`，`rows` 接近 100000，`Extra=Using where`——在全表里一行行挑。

**④ 建联合索引，再看计划（慎用：DDL；只读：EXPLAIN）**

```sql
ALTER TABLE orders ADD KEY idx_user_status (user_id, status);

EXPLAIN SELECT * FROM orders WHERE user_id = 42;
```

预期：`type=ref`，`key=idx_user_status`，`key_len=4`（INT NOT NULL），`rows` 降到一百左右，`ref=const`。

**⑤ 验证 key_len 与最左前缀（只读）**

```sql
-- 两列都命中：key_len 应为 4+1=5
EXPLAIN SELECT * FROM orders WHERE user_id = 42 AND status = 1;

-- 跳过首列只用第二列：不满足最左前缀
EXPLAIN SELECT * FROM orders WHERE status = 1;
```

第二条预期大概率回到 `ALL`（status 只有 4 种取值，选择率太差，优化器算账后宁可全扫）。个别版本/数据分布下可能出现 skip scan，那也是优化器的兜底而非常规路径。

**⑥ 覆盖索引与 ICP（只读）**

```sql
-- 要的列全在索引里（二级索引自带主键 id）：Extra 应出现 Using index
EXPLAIN SELECT id, user_id, status FROM orders WHERE user_id = 42;

-- status 在索引里但不参与定位：条件被下推到索引层过滤
-- Extra 应出现 Using index condition
EXPLAIN SELECT * FROM orders WHERE user_id = 42 AND status <> 1;
```

**⑦ 排序走不走索引（只读）**

```sql
-- ORDER BY 的列正好接在索引等值列后面：无 filesort
EXPLAIN SELECT * FROM orders WHERE user_id = 42 ORDER BY status;

-- amount 不在索引里：Extra 出现 Using filesort
EXPLAIN SELECT * FROM orders WHERE user_id = 42 ORDER BY amount;
```

**⑧ 预估 vs 实测（慎用：真正执行）**

```sql
-- EXPLAIN ANALYZE 会真的跑这条 SELECT，对比 rows 预估和 actual rows
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42 AND status = 1;
```

看 `actual time=首行..总耗时 rows=实际行数`，和前面的预估 rows 对照，体会"rows 是估计值"这句话。

**⑨ 清理（慎用：删除整个实验库）**

```sql
DROP DATABASE sql_lab;
```

## 8. 索引失效八大场景：背后的统一逻辑

"索引失效"是面试必考题，但死背八条清单不如抓住统一逻辑：**B+ 树的有序性是建立在"列的原始值"上的；一旦对列做了变换，有序性就没了；或者优化器算出来走索引反而更贵，主动放弃**。八大场景全是这两句话的实例：

| # | 场景 | 反例 | 正解 |
|---|------|------|------|
| 1 | 对索引列做函数/运算 | `WHERE YEAR(create_time)=2026` | 改范围：`WHERE create_time >= '2026-01-01' AND create_time < '2027-01-01'`；8.0.13 起也可建函数索引 |
| 2 | 隐式类型转换 | phone 是 VARCHAR，`WHERE phone=13800000000` | 常量加引号：`WHERE phone='13800000000'` |
| 3 | 字符集/排序规则不一致 | join 两表一个 utf8mb4 一个 utf8 | 统一字符集，否则被驱动表列被转换、索引失效 |
| 4 | LIKE 前导通配符 | `WHERE remark LIKE '%关键词'` | 改后缀匹配 `'关键词%'` 可走 range；真要全文检索用 FULLTEXT 或 ES |
| 5 | OR 连接无索引列 | `WHERE user_id=42 OR remark='x'`（remark 无索引） | 两边都有索引才可能 index_merge；否则全扫 |
| 6 | 不满足最左前缀 | 索引 (a,b,c)，`WHERE b=1` | 调整索引列顺序或补建索引 |
| 7 | 否定/不等条件 | `!=`、`NOT IN`、`IS NOT NULL` | 并非绝对失效：能走索引，但命中行太多时优化器按成本放弃 |
| 8 | 选择率太差 | 查走索引要回表半张表 | 不是"失效"，是优化器算出全扫更便宜 |

三个最容易讲反的细节：

1. **隐式转换的方向性**。字符串列和数字比较：MySQL 把**列**转成数字，索引失效；整数列和字符串比较：把**常量**转成数字，索引照样能用。`WHERE int_col = '42'` 没问题，`WHERE varchar_col = 42` 才是事故。方向说反是高频翻车点。
2. **范围查询截断联合索引**。索引 (a,b,c)，`WHERE a=1 AND b>10 AND c=3`：a、b 用于定位，b 是范围所以 c 无法继续定位（key_len 只算 a+b），但 c 若在索引里可以被 ICP 过滤。"范围之后的列失效"精确说是"无法参与定位"，不是"完全没用"。
3. **第 7、8 条本质是成本问题**。`status != 1` 命中 75% 的行，回表 75% 不如直接全扫——优化器没坏，是索引不划算。面试把这两条讲成"优化器基于成本的选择"，比背"不等于一定失效"高一个段位。

## 9. 优化器选错了怎么办

优化器靠统计信息估成本，统计信息会过时、会失真。官方文档里有个经典案例：join 两表的关联列一个 CHAR(10) 一个 CHAR(15)，长度不一致导致索引利用不起来，多表 rows 乘积高达几百亿；把列改成同类型同长度后乘积骤降几个数量级，再 `ANALYZE TABLE` 修正数据分布的统计偏差，计划才彻底正常。这个案例浓缩成三个手段：

**① 更新统计信息（首选，代价小）**

```sql
-- 慎用：会重新采样统计信息，大表上有短暂开销
ANALYZE TABLE orders;
```

rows 预估和实际差几个数量级、数据大批量增删之后，先做这个。InnoDB 的统计是采样来的，列值分布不均匀（比如某个大客户的订单占一半）时尤其容易估歪。

**② 索引提示（明确知道它错了再用）**

```sql
-- 只读：强制/建议/忽略某个索引
SELECT * FROM orders FORCE INDEX (idx_user_status) WHERE user_id = 42;
SELECT * FROM orders USE INDEX (idx_user_status) WHERE user_id = 42;
SELECT * FROM orders IGNORE INDEX (idx_user_status) WHERE user_id = 42;
```

FORCE INDEX 是"别算了，就用它"。风险：数据分布变化后你可能强制了一个更差的索引，属于把优化器的判断权收回来自己负责。

**③ 固定连接顺序**

```sql
-- 只读：强制按 FROM 顺序连接（先 o1 后 o2），禁止优化器重排
SELECT STRAIGHT_JOIN o1.id, o2.id
FROM orders o1 JOIN orders o2 ON o1.user_id = o2.user_id
WHERE o1.id = 42;
```

注意官方提醒：STRAIGHT_JOIN 会禁用半连接（semijoin）变换，可能反而让某些子查询变慢，不是无脑更快。

想深挖"优化器为什么这么选"，开 optimizer trace 看它的完整算账过程：

```sql
SET SESSION optimizer_trace = 'enabled=on';   -- 会话级，只影响当前连接
SELECT * FROM orders WHERE user_id = 42;      -- 正常执行
-- 只读：查看刚才那条语句的优化器决策全过程（JSON，含每个候选方案的成本）
SELECT trace FROM information_schema.OPTIMIZER_TRACE\G
SET SESSION optimizer_trace = 'enabled=off';
```

## 10. 慢查询日志：原理与参数

执行计划是"事前分析"，慢查询日志是"事后取证"：把执行超时的 SQL 记下来，供你秋后算账。核心参数：

| 参数 | 默认值 | 含义 |
|------|--------|------|
| slow_query_log | OFF | 总开关，**默认关闭** |
| slow_query_log_file | 主机名-slow.log | 日志文件路径，默认在数据目录 |
| long_query_time | 10（秒） | 超过这个时长才算慢；最小可设 0，精度到微秒（如 0.5） |
| min_examined_row_limit | 0 | 检查行数不足这个值的语句不记录 |
| log_queries_not_using_indexes | OFF | 没走索引的语句也记录（不看时长） |
| log_throttle_queries_not_using_indexes | 0 | 上一条的限流：每分钟最多记几条，0 不限 |
| log_slow_admin_statements | OFF | ALTER/ANALYZE 等管理语句也记录 |
| log_output | FILE | 输出目的地：FILE 文件 / TABLE 表 / NONE 不输出 |
| log_slow_extra | OFF | 8.0.14 起，FILE 输出追加排序、临时表、读写行数等明细字段 |

四个必须讲清楚的机制：

1. **锁等待时间不计入执行时长**。`long_query_time` 衡量的是拿到锁之后的执行时间；语句在**执行完、锁全部释放之后**才写入日志，所以日志顺序不一定等于执行顺序。推论：一条被锁卡了十分钟的 SQL，可能根本不进慢日志——排查锁问题要看 `SHOW PROCESSLIST` 和 performance_schema，不能只盯慢日志。
2. **log_output=NONE 时开了开关也不记**。开关、目的地、文件名三个参数要配套。
3. **log_queries_not_using_indexes 会让日志暴涨**。小表全扫本来就快，也全被记进来。两个保护：少于两行的表不记；配 throttle 限流，每分钟只记前 N 条，窗口结束补一条"被抑制了多少条、共耗时多少"的汇总。
4. **从库默认不记回放过来的慢语句**。8.0.26 起用 `log_slow_replica_statements` 打开（之前叫 log_slow_slave_statements），且只对 STATEMENT 格式的二进制日志生效，ROW 格式下开了也没用。

另外两个安心丸：慢日志里的密码会被服务端改写，不会明文落盘；8.0.29 起解析失败（比如语法错误）的语句不写入慢日志。

## 11. 一条 SQL 进慢日志的四步判定与日志字段

官方给出的判定顺序，面试可以直接背这四步：

1. 不是管理语句，或者开了 `log_slow_admin_statements`；
2. 执行时长 ≥ `long_query_time`，**或者**开了 `log_queries_not_using_indexes` 且该语句没走索引；
3. 检查行数 ≥ `min_examined_row_limit`；
4. 没有被 throttle 限流抑制。

四关全过才落盘。每条记录的核心字段（FILE 格式，`#` 开头那行）：

| 字段 | 含义 | 排障怎么用 |
|------|------|-----------|
| Query_time | 执行耗时（秒），不含初始锁等待 | 和 long_query_time 对照 |
| Lock_time | 获取锁耗时（秒） | 偏大说明锁竞争，不是 SQL 本身慢 |
| Rows_sent | 返回给客户端的行数 | |
| Rows_examined | 服务层检查的行数 | **Rows_examined 远大于 Rows_sent = 扫描放大**，典型如深分页、索引失效 |

开了 `log_slow_extra` 还会追加 Sort_rows、Created_tmp_disk_tables、Read_rnd_next 等字段，能直接看出这条语句有没有磁盘临时表、排了多少行——和 EXPLAIN 的 Extra 信号互相印证。

**Rows_examined / Rows_sent 的比值是慢日志里最有含金量的指标**：返回 10 行却检查了 100 万行，比值 10 万倍，闭着眼也知道扫描出了问题。

## 12. 实验二：开慢日志、造一条慢 SQL、读日志

**① 看当前配置（只读）**

```sql
SHOW VARIABLES LIKE 'slow_query_log%';
SHOW VARIABLES LIKE 'long_query_time';
SHOW VARIABLES LIKE 'log_output';
```

**② 打开慢日志、把阈值调到 1 秒（慎用：改全局变量）**

```sql
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;
```

**注意：`long_query_time` 的 GLOBAL 修改只对新建连接生效**，当前会话要么重连，要么再执行 `SET SESSION long_query_time = 1;`。这是实验时最常见的"怎么没记上"的原因。

**③ 造一条慢 SQL（只读）**

```sql
SET SESSION long_query_time = 1;  -- 确保当前会话也生效
SELECT SLEEP(2);                  -- 睡 2 秒，必然超过阈值
```

**④ 找到日志文件并查看（只读）**

```sql
SHOW VARIABLES LIKE 'slow_query_log_file';  -- 拿到实际路径
```

```bash
# 路径以上一步输出为准，常见是 /var/lib/mysql/主机名-slow.log
# 只读：看最后 20 行（数据目录通常需要 root 权限）
sudo tail -n 20 /var/lib/mysql/$(hostname)-slow.log
```

预期能看到类似这样一条记录（数值随环境浮动）：

```text
# Time: 2026-12-06T...
# User@Host: root[root] @ localhost []
# Query_time: 2.000214  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 0
SET timestamp=...;
SELECT SLEEP(2);
```

注意 **Rows_examined=0**：SLEEP 没扫任何行也照样慢——慢不一定等于扫描多，还可能是函数、锁、网络。这个反例正好说明第 11 节比值指标的适用边界。

**⑤ 恢复配置（慎用：改全局变量）**

```sql
SET GLOBAL long_query_time = 10;
-- 实验实例可以关掉；生产实例建议慢日志常开，阈值按业务调
SET GLOBAL slow_query_log = OFF;
```

## 13. mysqldumpslow 与 pt-query-digest：日志要聚合着看

慢日志一天几万条，逐条看会淹死。正确姿势是**按语句模板聚合**：把 `WHERE user_id = 42` 和 `WHERE user_id = 43` 归成同一类，统计每类的次数、总耗时、平均耗时。

官方自带 `mysqldumpslow`：

```bash
# 只读：按总耗时排序，取前 5 类语句
# -s t 按总 Query_time 排序；-s at 按平均耗时；-s c 按次数
mysqldumpslow -s t -t 5 /var/lib/mysql/$(hostname)-slow.log

# 只读：只看包含 orders 表的语句
mysqldumpslow -s t -t 5 -g "orders" /var/lib/mysql/$(hostname)-slow.log
```

输出里 `Count: 320  Time=2.15s (688s)  Lock=0.00s (0s)  Rows=10.0 (3200)` 的读法：这类语句出现 320 次，平均 2.15 秒，**总共吃掉 688 秒**。

排障价值观：**优先优化"总耗时 = 次数 × 平均耗时"最大的语句，而不是单条最慢的**。一条 0.5 秒但每秒跑 200 次的 SQL，对系统的伤害远大于一天跑一次的 30 秒报表。面试把这个优先级讲出来，立刻和背参数的候选人拉开差距。

更强的第三方工具是 Percona Toolkit 的 `pt-query-digest`，能输出每类语句的耗时分布、占比、样例，还支持直接分析 processlist 和 tcpdump 抓的 MySQL 流量，生产上更常用。用法：

```bash
# 只读：分析慢日志，输出聚合报告（需先安装 percona-toolkit）
pt-query-digest /var/lib/mysql/$(hostname)-slow.log
```

## 14. 深分页与 COUNT：两大经典慢查询

**深分页：`LIMIT 1000000, 10` 为什么慢？**

MySQL 的执行方式是：老老实实扫描并丢弃前 100 万行，再取 10 行返回。Rows_examined=1000010，Rows_sent=10，扫描放大 10 万倍。两种改法：

```sql
-- 改法一：游标法（记住上一页最后一条的 id，下一页从它之后开始）
-- 只读：走主键 range，扫 10 行就是 10 行，和页码无关
SELECT * FROM orders WHERE id > 1000000 ORDER BY id LIMIT 10;

-- 改法二：延迟关联（先用覆盖索引把 id 翻出来，再回表取整行）
-- 只读：内层只扫索引树（窄），比直接翻整行（宽）便宜得多
SELECT o.* FROM orders o
JOIN (SELECT id FROM orders ORDER BY id LIMIT 1000000, 10) t
  ON o.id = t.id;
```

游标法最快但只能连续翻页、不能跳页；延迟关联支持跳页，改善但不根治。产品层面"禁止跳到第 10 万页"（搜索引擎都这么干）也是正经答案。

**COUNT：`SELECT COUNT(*) FROM orders` 为什么慢？**

InnoDB 因为 MVCC，**不同事务同一时刻看到的行数可能不同**，所以没法像 MyISAM 那样存一个全局计数器，只能真数一遍。优化器会挑最小的可用索引来数（二级索引比聚簇索引窄），但一千万行还是要扫一千万个索引项。

| 写法 | 语义 | 性能 |
|------|------|------|
| COUNT(*) | 数行数 | 优化器专门优化，**推荐** |
| COUNT(1) | 每行放个常量 1 再数非 NULL | 和 COUNT(*) 等价，不更快 |
| COUNT(id) | 数 id 非 NULL 的行 | 要取 id 值判断，略慢 |
| COUNT(列) | 数该列非 NULL 的行 | **语义不同**：会跳过 NULL，别乱替换 |

"count(1) 比 count(*) 快"是流传很广的谣言，官方明确 COUNT(*) 有专门优化。真要快：计数需求用汇总表、Redis 计数器（7.2 的 INCR）维护，或者接受 EXPLAIN 的 rows 估算值（不精确但免费）。

## 15. ORDER BY、GROUP BY 与 JOIN 优化

**ORDER BY：让索引替你排好序**

索引 (user_id, status) 里，同一个 user_id 下的条目天然按 status 有序。所以：

```sql
-- 只读：等值定位 user_id 后，status 顺着索引读就是有序的，无 filesort
SELECT * FROM orders WHERE user_id = 42 ORDER BY status;

-- 只读：amount 不在索引里，只能把结果集捞出来额外排序（Using filesort）
SELECT * FROM orders WHERE user_id = 42 ORDER BY amount;
```

口诀：**ORDER BY 的列要紧跟在索引的等值列之后，且方向一致**。8.0 支持降序索引，`ORDER BY a ASC, b DESC` 这种混合方向可以建 `(a ASC, b DESC)` 的索引精确匹配。filesort 内部有两种模式：只排 rowid 再回表取行（多一次回表），或把要用的列全放进 sort_buffer 一次排完（费内存）——sort_buffer_size 影响走哪条路。

**GROUP BY：两个 8.0 的变化**

1. GROUP BY 列有索引时可能出现 `Using index for group-by`（松散索引扫描），每组只读几个索引项，极快。
2. **8.0 起 GROUP BY 不再隐式排序**。老版本 GROUP BY 默认按分组列排序，8.0 移除了这个行为——依赖隐式排序的老代码升级后顺序就乱了，要排序必须显式写 ORDER BY。

**JOIN：被驱动表的 join 列必须有索引**

嵌套循环连接（NLJ）的执行模型：驱动表每拿出一行，去被驱动表匹配一次。被驱动表 join 列有索引，每次匹配是 eq_ref/ref 的索引定位；没索引，每次匹配都是全扫——驱动表 1 万行就是 1 万次全扫，灾难。

1. **小结果集驱动大表**：这里"小"指过滤后的结果集行数×列宽，不是表的总行数。优化器一般自己会选，选错了用 STRAIGHT_JOIN。
2. **join 列类型、长度、字符集一致**：第 9 节官方案例的教训，CHAR(10) 对 CHAR(15) 都能让索引失效。
3. **实在没索引，8.0.18+ 的 hash join 兜底**：等值 join 时小表建哈希表、大表一遍探测，比老版本 BNL 的反复全扫快得多。但它是兜底，正解仍是建索引。
4. **IN 子查询别再背老口诀**。"外大用 IN、外小用 EXISTS"是 5.5 时代的经验；8.0 的半连接变换会把 IN 子查询改写成物化、FirstMatch 等高效形态，多数场景两者计划趋同，以 EXPLAIN 实测为准。

## 16. 什么时候才轮到分库分表

先把两个概念钉死（面试高频辨析）：

- **分库解决的是并发问题**：单实例连接数、CPU、IO 到顶了，拆成多个实例提供更多连接和处理能力。微服务按业务拆库就是典型。
- **分表解决的是数据量问题**：单表行数太大，B+ 树变高、缓冲池命中率下降，查询和维护都变慢。拆成多张表让每张表变小。
- 两者常常同时发生，所以合称"分库分表"，但**它们治的不是同一种病**。

"单表超过 500 万行或 2GB 就要分表"是业界流传的经验值，**不是官方硬阈值**。真正的判断依据是行宽、B+ 树高度、缓冲池能不能装下热点数据——窄表几千万行照样飞快，宽表几百万行就可能吃力。面试引用经验值时补上这句限定，严谨度立刻不同。

**分库分表是最后的手段**。动手前先把这串清单走完，每一项都比拆分便宜：

1. SQL 与索引优化（本章前半部分的全部内容）；
2. 硬件与参数升级（内存加大让缓冲池装下热点）；
3. 读写分离（主库写、从库读，7.2 提过主从复制）；
4. 冷热分离与归档（历史订单挪去历史库，主表瘦身）；
5. 缓存挡读（7.2 整章）；
6. 单机分区表（对应用透明，但分区键限制多，治标）。

全走完还不行，再拆。因为拆分引入的复杂度（第 21 节四大难题）是长期成本，开弓没有回头箭。

## 17. 垂直拆分与水平拆分

两个维度、四种组合，一张表说清：

| 拆法 | 切的方向 | 做法 | 解决什么 | 典型例子 |
|------|---------|------|---------|---------|
| 垂直分库 | 按业务纵切 | 不同业务的表放不同库 | 业务解耦 + 并发分摊 | 电商库拆成订单库、商品库、会员库 |
| 垂直分表 | 按列纵切 | 一张宽表拆成主表 + 扩展表 | 行变窄，单页装更多行，缓冲池命中率高 | 商品表把大字段"详情富文本"拆去扩展表 |
| 水平分表 | 按行横切 | 同一张表的数据按规则分到多张结构相同的表 | 单表数据量 | 订单表拆成 order_0000 ~ order_0127 |
| 水平分库 | 按行横切 | 数据按规则分到多个实例 | 数据量 + 并发 | 订单按买家 ID 分到 8 个库 |

垂直分表的底层逻辑值得展开：InnoDB 以页（默认 16KB）为单位读写，行越宽单页装的行越少，同样的查询要读更多页；把不常用的大字段拆出去，主表行变窄，热点数据更容易全部驻留缓冲池——这是 7.1 页结构知识的直接应用。

垂直拆分的代价：原来一条 JOIN 搞定的查询变成跨库，只能接口聚合；跨库事务变复杂。水平拆分的代价：第 21 节四大难题全套。**垂直拆分治"业务耦合与行宽"，水平拆分治"行数与并发"**，别混着答。

## 18. 分片键选择与路由算法

水平拆分的第一个决策：**按哪个字段拆（分片键/Sharding Key）**。选错了后患无穷。

以订单表为例，候选有买家 ID、卖家 ID、订单号、时间。主流答案是**买家 ID**，推理链条要能完整讲出来：

1. **为什么不按卖家 ID？** 大卖家一天几十万单，全落在同一张表——**数据倾斜**，那张表越来越大、越来越慢，拆分白拆。买家侧天然分散，很难有一个买家把数据买倾斜。
2. **买家查询**：请求天然带买家 ID，直接路由到对应表，完美。
3. **卖家查询怎么办？** 异构索引表：通过 binlog 订阅准实时同步一份**按卖家 ID 分片的只读副本**，专供卖家查询。写仍走买家表，副本只读所以没有事务负担，甚至可以放 HBase、ES 这类擅长海量读的存储。空间换时间。
4. **只有订单号怎么查？** **基因法**：生成订单号时，把买家 ID 的路由结果作为固定几位编码进订单号。按订单号查询时解析出这几位，直接路由，不用广播全部表。
5. **什么 ID 都没有的查询**（运营后台多条件检索）：低频非核心，交给 ES 等搜索引擎。

路由算法对比：

| 算法 | 做法 | 优点 | 缺点 |
|------|------|------|------|
| 直接取模 | `user_id % 表数` | 简单、均匀 | 扩容要大规模迁移数据 |
| 哈希取模 | 字符串先哈希再取模 | 支持非数字键 | 注意哈希值可能为负（Java hashCode） |
| 范围 | 按 ID 区间/时间段分 | 扩容只加新段、归档方便 | 写入集中在最新段，热点 |
| 一致性哈希 | 哈希到 2^32 的环上，顺时针找节点 | 扩容只影响环上相邻一段 | 实现复杂，仍需少量迁移 |
| 基因法 | 路由结果编码进业务 ID | 多种 ID 都能路由 | 基因位数要提前规划 |

**扩容友好的工程实践**：逻辑分片数一次定死（比如 1024），基因里存的是逻辑分片号；物理表先建 8 张，1024 个逻辑片按取模映射到 8 张表。扩容 8→16 时，逻辑片号不变（基因不用改），每个旧物理表的数据按 `逻辑片号 % 16` 干净地一分为二——这就是"2 的幂次翻倍扩容"的原理。表数一开始就取 2 的幂，是为这一步铺路。

## 19. 分布式 ID：雪花算法与它的替代者

拆完表第一个撞上的问题：各表独立自增主键必然冲突，全局唯一 ID 从哪来？

| 方案 | 思路 | 优点 | 致命缺点 |
|------|------|------|---------|
| UUID | 随机 128 位字符串 | 本地生成、绝对唯一 | **无序**：InnoDB 主键有序追加的假设被打破，插入随机落页导致频繁页分裂；36 字符太长，二级索引全跟着变胖 |
| 单表自增 | 所有表都来这张表取号 | 简单、递增 | 单点 + 性能瓶颈，它挂了全系统不能写 |
| 号段模式 | 每个实例一次取一段（如 1000 个）回去慢慢用 | 把取号频率降千倍，DB 压力小 | 仍依赖 DB；实例重启浪费号段；多实例间趋势递增而非严格递增 |
| Redis INCR | 原子自增计数器 | 快 | 引入 Redis 依赖，持久化时机影响唯一性 |
| 雪花算法 | 时间戳+机器号+序列号拼 64 位整数 | 本地生成、趋势递增、long 型紧凑 | 依赖时钟，**时钟回拨会重复** |

雪花算法（Snowflake，Twitter 开源）的 64 位布局，必须能徒手画出来：

```text
 0 | 00000000 00000000 00000000 00000000 00000000 0 | 00000 00000 | 00000000 0000
 ↑ |←———————————— 41 bit 时间戳 ————————————→|←— 10 bit —→|←— 12 bit —→
符号位            毫秒级，约可用 69 年              机器号        序列号
恒为 0                                        5bit 机房+5bit 机器   每毫秒 0~4095
                                              共 1024 个节点
```

- **41 bit 毫秒时间戳**：2^41 毫秒 ≈ 69.7 年，从自定义纪元起算；
- **10 bit 机器号**：常拆成 5 bit 数据中心 + 5 bit 机器，共 1024 个节点，**每个节点的编号必须全局唯一**；
- **12 bit 序列号**：同一毫秒内从 0 累加，单节点每毫秒最多 4096 个 ID；
- 理论上限：1024 节点 × 4096/毫秒 ≈ 每秒 41.9 亿个，远超绝大多数业务。

两个必考追问：

1. **时钟回拨怎么办？** NTP 校时可能把机器时间往回拨，同一毫秒可能重发 ID。处理策略：回拨幅度小（几毫秒）就自旋等待时钟追上来；幅度大就拒绝发号并报警，或切换备用机器号。装作没看见=等着主键冲突。
2. **为什么它比 UUID 适合当 InnoDB 主键？** 时间戳在高位，ID 整体趋势递增，新行基本追加在 B+ 树最右侧的页上，顺序写、少页分裂——正好契合 7.1 讲的聚簇索引物理组织。UUID 无序插入则随机打散到各页，页分裂和缓冲池污染都来了。

## 20. 实验三：用 Python 模拟分片路由与雪花算法

不用 MySQL，一个脚本把本章分库分表线的三个核心机制跑起来：取模路由、基因法订单号、雪花算法。保存为 `shard_demo.py`，`python3 shard_demo.py` 直接运行。

```python
#!/usr/bin/env python3
# shard_demo.py —— 模拟分片路由 + 基因法订单号 + 雪花算法（纯标准库）
import time
import zlib

LOGICAL_SHARDS = 1024   # 逻辑分片数：一次定死，基因里存的就是它
PHYSICAL_TABLES = 8     # 物理表数：2 的幂，方便翻倍扩容

def logical_shard(user_id: int) -> int:
    """买家 ID -> 逻辑分片号（0~1023），扩容时这个映射永远不变"""
    return user_id % LOGICAL_SHARDS

def physical_table(logical: int) -> int:
    """逻辑分片号 -> 物理表号；8 扩 16 时每个旧表干净地一分为二"""
    return logical % PHYSICAL_TABLES

def route_str(key: str) -> int:
    """字符串键：先哈希再取模。用 crc32 而不是内置 hash()：
    Python 对 str 的 hash 默认带随机种子，进程重启结果就变了"""
    return zlib.crc32(key.encode()) % LOGICAL_SHARDS

def make_order_id(user_id: int, seq: int) -> int:
    """基因法：订单号末 4 位 = 逻辑分片号（4 位十进制装得下 0~1023）"""
    return seq * 10000 + logical_shard(user_id)

def route_by_order(order_id: int) -> int:
    """只有订单号也能路由：解析末 4 位基因 -> 物理表"""
    return physical_table(order_id % 10000)

class Snowflake:
    EPOCH = 1700000000000   # 自定义纪元（毫秒），41 bit 从这一刻起算约 69 年

    def __init__(self, worker_id: int):
        assert 0 <= worker_id < 1024, "机器号 10 bit，范围 0~1023"
        self.worker = worker_id
        self.last_ms = -1   # 上次发号的毫秒
        self.seq = 0        # 当前毫秒内的序列号

    def next_id(self) -> int:
        now = int(time.time() * 1000)
        if now < self.last_ms:
            # 时钟回拨：演示里直接拒绝；生产可小幅等待、大幅报警
            raise RuntimeError("时钟回拨，拒绝发号")
        if now == self.last_ms:
            self.seq = (self.seq + 1) & 0xFFF   # 12 bit，最大 4095
            if self.seq == 0:                    # 本毫秒 4096 个用完
                while now <= self.last_ms:       # 自旋等到下一毫秒
                    now = int(time.time() * 1000)
        else:
            self.seq = 0                         # 新的毫秒，序列归零
        self.last_ms = now
        # 拼接：41bit 时间戳 | 10bit 机器号 | 12bit 序列号
        return ((now - self.EPOCH) << 22) | (self.worker << 12) | self.seq

if __name__ == "__main__":
    uid = 10086
    ls = logical_shard(uid)
    print(f"买家 {uid} -> 逻辑分片 {ls} -> 物理表 order_{physical_table(ls):04d}")

    oid = make_order_id(uid, 20261206001)
    print(f"订单号 {oid}，按订单号路由 -> order_{route_by_order(oid):04d}")
    # 两条路径必须落到同一张表，这就是基因法的意义
    assert route_by_order(oid) == physical_table(ls)

    sf = Snowflake(worker_id=1)
    ids = [sf.next_id() for _ in range(5)]
    print("雪花 ID：", ids)
    print("趋势递增：", ids == sorted(ids))
    x = ids[0]   # 拆解位布局，验证三段拼接
    print(f"时间戳偏移 {x >> 22} ms | 机器号 {(x >> 12) & 0x3FF} | 序列号 {x & 0xFFF}")
```

预期输出（ID 数值随时间变化）：

```text
买家 10086 -> 逻辑分片 870 -> 物理表 order_0006
订单号 202612060010870，按订单号路由 -> order_0006
雪花 ID： [ ..., ..., ..., ..., ... ]
趋势递增： True
时间戳偏移 ... ms | 机器号 1 | 序列号 0
```

可以动手改两处加深理解：把 `PHYSICAL_TABLES` 改成 16，观察每个逻辑分片的新归属验证"翻倍扩容一分为二"；把 `next_id` 里的回拨检查注释掉，再手动把 `sf.last_ms` 设成一个未来时间（模拟时钟被往回拨），体会为什么会发出重复 ID。

## 21. 分库分表后的四大难题

拆分不是终点，是四个新问题的起点。面试问"分库分表有什么问题"，按这四条答：

**① 跨库 JOIN 没了**

数据在两个实例上，数据库层 JOIN 无能为力。解法按优先级：

- **字段冗余**：订单表直接存商品名快照，查订单不用再 JOIN 商品表（电商本来就该存快照，价格变了历史订单不能跟着变）；
- **应用层组装**：先查 A 再拿结果查 B，代码里拼——大厂 DBA 普遍建议线上少用 JOIN，就是为拆分留后路；
- **异构宽表**：binlog 同步到 ES/宽表，复杂查询走那边；
- **广播表**：字典类小表每个库放一份全量，本地 JOIN。

**② 跨库分页与聚合变复杂**

`ORDER BY create_time LIMIT 10000, 10` 在 4 个分片上执行：每个分片都得取前 10010 条（不能只取自己那 10 条，全局前 10010 可能全在一个分片里），中间件合并排序后再取 10 条——**查询放大 N 倍**，深分页在分片环境下雪上加霜。解法：业务上禁止深跳页；游标法；二次查询法（先各分片粗查再精确回查）；聚合类需求交给 ES/ClickHouse。COUNT/SUM 倒是好办：各分片算局部值再合并。

**③ 跨库事务没了**

本地 ACID 只管一个实例。方案光谱从强到弱：

| 方案 | 一致性 | 代价 | 适用 |
|------|--------|------|------|
| XA（两阶段提交） | 强 | 同步阻塞、协调者单点、性能差 | 传统金融少量场景 |
| Seata AT | 最终（自动补偿） | 需要部署协调服务，undo_log 反向补偿 | 业务改造少的常规选择 |
| TCC | 最终（业务补偿） | Try/Confirm/Cancel 三个接口全要自己写 | 资金类高要求场景 |
| 本地消息表 + MQ | 最终 | 有延迟，需要对账兜底 | 互联网最常用 |

更重要的架构观：**优先让一个事务落在同一个分片内**（同一买家的订单和订单明细都按买家 ID 分片，天然同库），从设计上避免跨库事务，比引入任何分布式事务框架都便宜。

**④ 扩容与数据迁移**

取模分片扩容 = 改模数 = 大规模数据搬家。两条路线：

- **翻倍扩容 + 逻辑分片**（第 18 节）：2 的幂次表数，旧表一分为二，迁移量减半且规则简单，配合主从复制把"从库提升为新分片"可以做到近零停机；
- **双写迁移**（通用但重）：① 业务双写新旧两套（以旧为准）→ ② 后台把历史数据搬到新库 → ③ 全量校验比对 → ④ 读流量灰度切到新库 → ⑤ 确认无误后停旧库写入。每一步可回滚，周期以周计。

## 22. 中间件选型：客户端模式与代理模式

路由、改写 SQL、合并结果这些脏活，自己写还是用中间件？两大流派：

| 维度 | 客户端模式（ShardingSphere-JDBC） | 代理模式（ShardingSphere-Proxy、MyCat） |
|------|----------------------------------|----------------------------------------|
| 形态 | 应用里的一个 jar 包，增强版 JDBC 驱动 | 独立进程，伪装成 MySQL 服务器 |
| 语言限制 | 仅 Java 生态 | 兼容 MySQL 协议，**任何语言都行** |
| 网络开销 | 直连数据库，无额外跳数 | 多一跳代理，延迟略增 |
| 部署运维 | 无额外组件，但升级要改应用依赖 | 独立部署、独立扩容、集中管控 |
| 故障面 | 无中心化瓶颈 | 代理自身要高可用 |
| 典型场景 | Java 技术栈、追求极致性能 | 多语言混合、DBA 统一治理 |

对 C/C++ 技术栈的读者：客户端模式用不了（那是 Java 的 jar），要么走代理模式——你的 libmysqlclient 连代理就像连普通 MySQL；要么在自研服务里实现轻量路由层（本章实验三就是它的雏形）。面试被问"你们 C++ 服务怎么分库分表"，这是标准答案。

## 23. 踩坑清单

1. **EXPLAIN ANALYZE 会真正执行**。对 UPDATE/DELETE 使用会真的改数据，生产上只对 SELECT 用；普通 EXPLAIN 才是纯分析。
2. **rows 是估计值**。和实际差几个数量级很正常，用 EXPLAIN ANALYZE 核对，别拿预估值当精确行数汇报。
3. **type=index 不是好消息**。它是全索引扫描，只比 ALL 强一点，十万行照样慢。
4. **Using filesort 不一定落盘**。内存排序也叫 filesort，本质是"额外一趟排序"；但即便在内存里，大结果集排序也贵。
5. **key_len 算错列数**。可 NULL 列 +1、utf8mb4 每字符 ×4、VARCHAR 再 +2，三个修正项漏一个就算错联合索引用了几列。
6. **SELECT * 毁覆盖索引**。多取一个不在索引里的列，Using index 就没了，全部回表。
7. **隐式转换方向记反**。字符串列=数字常量才失效；整数列=字符串常量不失效。
8. **SET GLOBAL long_query_time 对当前会话不生效**。重连或 SET SESSION，否则实验"怎么没记上"。
9. **被锁卡住的 SQL 可能不进慢日志**。锁等待不计入 Query_time，锁问题看 processlist 和 performance_schema。
10. **log_queries_not_using_indexes 裸开日志暴涨**。配 throttle 限流，小表全扫不值得记。
11. **只盯单条最慢的 SQL**。按"次数×平均耗时"的总耗时排序优化，高频小慢查询才是大头。
12. **深分页直接 LIMIT 1000000,10**。扫百万行丢百万行，改游标或延迟关联。
13. **信"count(1) 比 count(*) 快"**。等价且 COUNT(*) 有专门优化；COUNT(列) 语义不同会跳过 NULL。
14. **拿 500 万行当分表硬阈值**。经验值而已，行宽、树高、缓冲池命中率才是本质。
15. **分片键不带全**。核心 SQL 不带分片键就广播所有分片，拆分收益归零；分片键选卖家这类倾斜字段，拆了等于没拆。
16. **用 Python 内置 hash() 做路由**。str 的哈希带随机种子，进程重启路由就变；用 crc32 这类稳定哈希。Java 的 hashCode 则要小心负数。
17. **雪花算法无视时钟回拨**。NTP 一校时就可能发重复 ID，必须等待/拒绝/换机器号；容器环境机器号重复分配同样会撞 ID。
18. **GROUP BY 依赖隐式排序**。8.0 已移除该行为，要顺序显式写 ORDER BY。

## 24. 面试真题

**1. 一条 SELECT 从执行到返回经历了什么？**

连接器完成认证和会话管理，解析器做词法语法分析生成解析树，预处理器检查表列和权限。优化器基于成本在候选方案里选索引、定 join 顺序，产出执行计划；执行器按计划逐行调用存储引擎接口，InnoDB 通过缓冲池和 B+ 树取数据。MySQL 8.0 已彻底移除查询缓存，结果缓存交给应用层 Redis。

**2. EXPLAIN 重点看哪几列？EXPLAIN 和 EXPLAIN ANALYZE 什么区别？**

重点看 type（访问类型）、key/key_len（实际用的索引和用了几列）、rows（预估扫描行数）、Extra（filesort/temporary/覆盖索引信号）。EXPLAIN 只展示优化器计划不执行；EXPLAIN ANALYZE（8.0.18 起）真正执行并以 TREE 格式输出每个迭代器的实际耗时、行数、循环次数。后者能核对预估与实际的偏差，但会真跑，对写语句使用会真的改数据。

**3. type 有哪些级别？及格线是什么？**

从好到坏主干是 system > const > eq_ref > ref > range > index > ALL。const 是主键/唯一索引等值，eq_ref 是 join 时唯一索引匹配，ref 是普通索引等值，range 是索引范围扫描。核心查询至少 range、争取 ref；index 是全索引扫描、ALL 是全表扫描，大表上出现就要优化，小配置表除外。

**4. key_len 怎么算？有什么用？**

按索引列类型累加字节数：INT 4、BIGINT 8、TINYINT 1、DATETIME 5，可 NULL 列加 1，utf8mb4 字符每字符按 4 字节、VARCHAR 再加 2 字节长度前缀。用途是判断联合索引实际用到了前几列：索引 (user_id INT NOT NULL, status TINYINT NOT NULL) 的 key_len=4 只用了首列，=5 两列全用。它也是验证最左前缀和范围截断最直接的证据。

**5. Using filesort 和 Using temporary 说明什么？怎么消除？**

filesort 表示无法借索引顺序、需要额外一趟排序（不一定落盘，内存排也叫 filesort）；temporary 表示要建临时表存中间结果，常见于 GROUP BY 与 ORDER BY 列不一致。消除思路是让 ORDER BY/GROUP BY 的列紧跟索引等值列之后且方向一致，必要时建联合索引或 8.0 降序索引。改写 SQL 让分组排序列一致也能消掉临时表。

**6. 索引失效的常见场景？背后的统一原因？**

对索引列做函数或运算、字符串列与数字比较的隐式转换、join 两侧字符集不一致、LIKE 前导百分号、OR 连接无索引列、不满足最左前缀。另有两类"伪失效"：否定条件和低选择率查询能走索引但优化器按成本主动放弃。统一逻辑是 B+ 树有序性建立在列的原始值上，对列做变换就失去有序性；其余是成本权衡而非机制失效。

**7. 优化器选错索引怎么办？**

先 ANALYZE TABLE 更新统计信息，rows 预估失真多半是统计过时或数据分布倾斜。确认优化器仍选错，用 FORCE INDEX 强制指定，多表顺序错了用 STRAIGHT_JOIN 固定（注意它会禁用半连接变换）。想弄清它为什么这么选，开 optimizer trace 看每个候选方案的成本明细；join 列类型长度不一致也会带偏优化器，先对齐表结构。

**8. 慢查询日志怎么开？Query_time 包含锁等待吗？**

SET GLOBAL slow_query_log=ON，long_query_time 设阈值（默认 10 秒，精度到微秒，GLOBAL 修改只对新连接生效），确认 log_output 含 FILE。Query_time 不含初始锁等待，Lock_time 单独记录；语句执行完且锁释放后才写日志，顺序可能异于执行顺序。所以被锁卡死的 SQL 可能不进慢日志，锁问题要查 processlist。

**9. LIMIT 1000000, 10 为什么慢？怎么优化？**

MySQL 要扫描并丢弃前一百万行再取 10 行，Rows_examined 百万级而 Rows_sent 只有 10。游标法记住上页末尾 id，WHERE id > 上页末 id LIMIT 10，走主键范围扫描与页码无关，但不能跳页。跳页需求用延迟关联：内层覆盖索引只翻 id，外层按 id 回表取整行；产品上限制深跳页也是正经手段。

**10. InnoDB 的 COUNT(*) 为什么慢？count(1) 更快吗？**

MVCC 导致不同事务可见行数不同，InnoDB 无法缓存全局计数，只能遍历统计，优化器会选最小的可用索引来数。count(1) 与 count(*) 完全等价且后者有专门优化，"count(1) 更快"是谣言；count(列) 语义不同，会跳过 NULL。高频计数用汇总表或 Redis 计数器维护，近似值可用 EXPLAIN 的 rows 估算。

**11. 什么时候分库分表？分库和分表分别解决什么？**

分库解决并发瓶颈：连接数、CPU、IO 到顶，拆实例摊压力；分表解决数据量瓶颈：单表过大导致 B+ 树变高、缓冲池命中率下降。500 万行/2GB 是经验值不是硬阈值，本质看行宽与树高。它是最后手段：先做 SQL 索引优化、升配、读写分离、归档、缓存，全走完再拆，因为拆分引入的复杂度是长期成本。

**12. 分片键怎么选？卖家查询和订单号查询怎么办？**

订单表选买家 ID：买家天然分散不会数据倾斜，大卖家按卖家分片会把一张表撑爆。卖家查询用 binlog 准实时同步一份按卖家分片的只读异构表，空间换时间。订单号查询用基因法：生成订单号时把买家的路由结果编码进固定几位，解析即路由；逻辑分片数一次定死，物理表翻倍扩容时基因不变。

**13. 雪花算法的位布局？时钟回拨怎么处理？**

64 位 = 1 符号位 + 41 毫秒时间戳（约 69 年）+ 10 机器号（1024 节点）+ 12 序列号（每毫秒 4096 个），本地生成、趋势递增，适合 InnoDB 顺序追加的主键。时钟回拨会导致同一毫秒重发 ID：小幅回拨自旋等待，大幅回拨拒绝发号并报警或切备用机器号。机器号必须全局唯一，容器环境要防止重复分配。

**14. 分库分表后有哪些问题？怎么解决？**

四大难题：跨库 JOIN 用字段冗余、应用层组装、异构宽表；跨库深分页每分片都要取 offset+N 条再归并，用游标或禁深跳页，聚合交给 ES；跨库事务优先设计上让事务落同一分片，必须跨库时按一致性要求选 XA/Seata/TCC/消息表。扩容用 2 的幂翻倍加逻辑分片减少迁移，或双写迁移：双写、搬历史、校验、灰度切读、停旧写。中间件 Java 栈选 ShardingSphere-JDBC，多语言选 Proxy 类代理。

## 25. 参考资料

本章知识点覆盖对照了以下公开资料，正文与示例代码为作者原创重写，未整段复制原文：

- MySQL 8.0 官方手册《EXPLAIN Output Format》：十二列含义、key_len 与可 NULL 加一字节规则、type 从 system 到 ALL 的完整排序、rows 乘积判断 join 质量、Extra 各值（Using index/index condition/filesort/temporary/join buffer）、hash join 8.0.18 引入与 BNL 8.0.20 移除、CHAR 长度不一致导致索引失效的官方优化案例 —— https://dev.mysql.com/doc/refman/8.0/en/explain-output.html
- MySQL 8.0 官方手册《EXPLAIN Statement》：TRADITIONAL/JSON/TREE 三种格式与版本、explain_format 变量（8.0.32）、EXPLAIN ANALYZE 真正执行与实测字段（8.0.18）、FOR CONNECTION 用法、ANALYZE TABLE 更新统计信息与 STRAIGHT_JOIN 提示 —— https://dev.mysql.com/doc/refman/8.0/en/explain.html
- MySQL 8.0 官方手册《The Slow Query Log》：long_query_time 默认 10 秒最小 0 微秒精度、锁等待不计入执行时长、执行完才写日志、四步判定顺序、log_queries_not_using_indexes 与 throttle 限流、Query_time/Lock_time/Rows_sent/Rows_examined 字段、log_slow_extra、mysqldumpslow、从库慢日志与密码改写 —— https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html
- dbaplus 社群《分库分表很常见，但这些问题90%的人都答不全》（Hollis）：分库治并发/分表治数据量、500 万行 2GB 经验值、买家 ID 防数据倾斜、卖家维度异构表、基因法、取模/哈希/一致性哈希路由、UUID 与号段与雪花算法对比、1+41+10+12 位布局、ShardingSphere/TDDL/Mycat 中间件、跨库事务与分页难题 —— https://dbaplus.cn/news-160-4949-1.html
- 卡码笔记计算机基础题库：一条 SQL 如何执行、索引种类与创建时机、索引失效场景、MySQL 执行引擎与日志文件等高频考点覆盖对照 —— https://notes.kamacoder.com/base/

## 26. 上一节 | 下一节

- 上一节：[7.2 Redis](../02-redis/README.md)
- 下一节：8.1 设计模式（待写）

> 作者：青松与桑叶。SQL 优化这一章的三条线其实是同一个问题的三个尺度：一条语句慢，看执行计划；一个系统慢，看慢日志；一台机器扛不住，才谈拆分。顺序不能反——没看懂 EXPLAIN 就上分库分表，等于没学会走就想跑。愿你面试时能把"先定位、再优化、最后才架构"这条纪律讲给面试官听，那比背一百条失效场景更值钱。
