---
title: "DuckDB 日报 · 2026-12-01：预读按消费节奏扩张，Atlan 分享 S3 迁移"
date: 2026-12-01 12:00:00 +0800
description: "Parquet 和 Delta 的 LIMIT 预读方案补上自动回退，旧库 WAL 与嵌套 PREPARE 出现正确性修复提案；Atlan 披露 DuckDB + S3 的迁移经验。"
coverage_date: "2026-12-01"
---

**覆盖窗口：** 北京时间 2026-12-01 00:00 至 2026-12-02 00:00（左闭右开），即 UTC 2026-11-30 16:00 至 2026-12-01 16:00。  
**实际核查：** 2026-12-02 09:00–09:07（北京时间）。

## 今日速览

- 小 LIMIT 仍可按可靠行数安排预读；行数未知或不适用时，新方案从一个后台任务起步，随消费扩张。
- 1.5 建库文件升级后的 WAL 重放、嵌套 PREPARE 在数据变动后沿用旧计划，分别有修复提案。
- Atlan 用进程内 DuckDB 处理 S3 上的 Parquet/Iceberg，并分享了用短生命周期计算实例替换 StarRocks 的成本数据。

## 重要 PR

### 扫描与存储

- [#29190：为有序扫描增加按领取任务增长的预读窗口](https://github.com/duckdb/duckdb/pull/29190#issuecomment-7303193553) · kevintruong · **14:43 更新，open**。小 `LIMIT + OFFSET` 在批次行数可靠时仍按行数预算；用不上该提示时，从一个预读任务开始，消费者每领取任务再逐步放开窗口，而不是等读取完成才扩张。作者对比的是 **PR 旧版与修订版**：Parquet 或 Delta 的 `LIMIT 2049` 从 8.665 MB、4 个数据任务降到 2.218 MB、1 个；Parquet 全扫仍为 34.436 MB，中位耗时从 15.541 升至 16.188 ms。这是提交多少读请求的调度策略，不是更换 I/O 后端。
- [#29653：修复 1.5 数据库升级文件头后无法重放 WAL](https://github.com/duckdb/duckdb/pull/29653) · ywelsch · **23:29 新建，open**。旧文件在检查点升级文件头后，若继续写入并在下次检查点前关闭，重新挂载可能因数据库标识不一致而拒绝重放 WAL。提案保留原有标识、标志和加密字段，只更新版本。作者指出 v2.0 分支也有同一段代码，未核实修复进入发布版。
- [#29608：S3 导出显式关闭 schema.sql 和 load.sql](https://github.com/duckdb/duckdb/pull/29608) · harel-e · **00:19 新建，open**。[原报告](https://github.com/duckdb/duckdb/issues/29231)中，2.0.1 向 S3 兼容服务导出了表数据却缺两份 SQL，随后导入遇到 404。提案显式关闭句柄完成 multipart 上传；未核实其他 S3 兼容实现。
- [#29622：减少可空 Parquet 字典列的解码开销](https://github.com/duckdb/duckdb/pull/29622) · bbg12345 · **当日新建，open**。分组统计定义级别并批量构造选择向量。作者的 M5 单线程测试中，1 亿行、10% 随机 NULL 的查询耗时从 184.1 降至 156.0 ms；聚簇 NULL 和其他分布收益不同。这是扫描解码，不是聚合的字典快路径。

### 正确性与执行接口

- [#29638：数据依赖的嵌套 PREPARE 需要重新绑定](https://github.com/duckdb/duckdb/pull/29638) · DinosL · **18:36 新建，open**。作者发现 `EXPLAIN ANALYZE PREPARE` 或通过 API 再准备一条 SQL `PREPARE` 时，内部计划可能继续依赖插入前的统计信息。提案把重绑定标记从计划根扩展到内部读取表的 PREPARE 节点；v2.0 回移标签不是已合并。
- [#29642：LEFT JOIN 的空右侧替代节点保留原列编号](https://github.com/duckdb/duckdb/pull/29642) · carlopi · **18:55 新建，open**。替换不可能匹配的右侧时，按原编号补齐 NULL 列，避免上层仍引用已被重新编号的位置；针对 [#29545](https://github.com/duckdb/duckdb/issues/29545)。
- [#29611：一次物化小结果的 C++ 表函数辅助接口](https://github.com/duckdb/duckdb/pull/29611) · carlopi · **22:29 合入 main**。声明列后直接追加行，辅助接口负责分块输出与投影；大结果、流式、并行及依赖过滤条件的扫描仍需完整 TableFunction API。
- [#29619：TPC-DS 生成器支持按步骤生成数据](https://github.com/duckdb/duckdb/pull/29619) · Robinho-MR · **22:54 合入 main，Mytherin 参与合并**。`dsdgen` 新增 `children`、`step`，可按进程或机器分摊数据生成；按顺序追加所有步骤应与单次生成一致。这是分片生成，不是通用分布式查询。
- [#29233：PEG 解析器减少重复前瞻和栈帧](https://github.com/duckdb/duckdb/pull/29233) · Dtenwolde · **22:29 合入 main**。不改语法，减少已覆盖的前瞻检查和重复结构的中间帧；作者报告解析基准整体指令数下降 6.9%，不是查询运行时间。

## 官方博客

- [Atlan 如何把数据平台从 Spark 和 StarRocks 迁到 DuckDB on S3](https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html) · Mustafa Hasan Khan、Geertjan Wielenga、Tim Cox · **12 月 1 日**，官网[重新发布提交](https://github.com/duckdb/duckdb-web/commit/4e90654d)在北京时间 16:08。Atlan 在 Kubernetes/Temporal 的 Python worker 中运行 DuckDB，读取 S3 上的 Parquet/Iceberg 处理元数据与血缘；查询服务也换成按租户隔离、用短生命周期计算读取对象存储的 DuckDB 实例。案例所述约 40% 降本是替换 StarRocks 的结果，不是 DuckDB 对 Spark 的通用比较。
- 官网也把 Athena/Scales 标成 12 月 1 日，但 Atom 的日期按午夜标记，官网[加入实质公告正文的提交](https://github.com/duckdb/duckdb-web/commit/b2c71932)在 UTC 16:31、北京时间 12 月 2 日 00:31；按北京时间留给下一期。

## 方向观察（推测）

Atlan 的案例把横向编排放在独立 worker 上，而不是要求每条查询跨节点执行；它仍把清单缓存、对象存储往返和过滤下推列为下一步。#29190 的数据也说明，远端文件的读取量会随预读策略变化，不能只看扫描吞吐。对这类存算分离负载，先分别测量请求次数、实际字节和吞吐，比直接比较引擎或网络后端更有解释力；这些证据不构成官方路线图。

## 覆盖与限制

GitHub 时间窗查询返回 34 个新建、4 个合并、51 个最近更新时间落在窗口内的 PR，三组有重叠；合并及实质评论单独核验，后续修改可能覆盖 `updated_at`。未独立复跑性能或正确性实验。核查时 [公开最新稳定发布](https://github.com/duckdb/duckdb/releases/latest)仍为 2.0.1；主线合并不等于稳定版已包含。
