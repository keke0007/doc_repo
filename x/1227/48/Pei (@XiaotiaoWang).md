---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2135669807139684847"
date: 2026-12-23T09:32:15.000Z
type: tweet
likes: 13
reposts: 2
replies: 8
bookmarks: 3
views: 628
---
# Pei (@XiaotiaoWang)

接口一到高峰期就超时，先别急着花大钱给数据库升配。  
  
整理了 20 项 PostgreSQL 慢查询排查清单：  
  
一、定位元凶  
  
1、开 pg_stat_statements  
2、按总耗时抓 Top 5 SQL  
3、跑 EXPLAIN ANALYZE  
4、看 BUFFERS 查磁盘读  
5、盯紧大表 Seq Scan  
  
二、索引治理  
  
6、核对复合索引最左列  
7、索引列禁止包函数  
8、外键列补齐对应索引  
9、用部分索引减体积  
10、清理长期零扫描索引  
  
三、查询写法  
  
11、深分页改游标翻页  
12、消灭业务层 N+1 查询  
13、避免 SELECT * 拉大列  
14、批量写入改 COPY 语法  
15、合理拆解超大 JOIN  
  
四、连接与维护  
  
16、查长事务与锁等待  
17、盯死元组与表膨胀  
18、校准 autovacuum 阈值  
19、前端套 PgBouncer 池  
20、设 statement_timeout  
  
先把慢 SQL 清干净再谈加硬件，能省下大把云账单。  
  
收藏这份清单，下次数据库飙红照着排一遍。