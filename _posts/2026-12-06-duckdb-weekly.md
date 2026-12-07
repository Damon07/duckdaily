---
title: "DuckDB 周报 · 2026-11-30 至 2026-12-06：Athena 托管预览，主线聚焦内存与扫描"
date: 2026-12-06 12:00:00 +0800
description: "DuckDB Scales 首次随 Athena 托管预览，尚未开源；主线合并精确聚合溢写、连接过滤与 Parquet 热读优化。"
coverage_date: "2026-12-06"
permalink: /weekly/2026/12/06/
---

**覆盖窗口：** 北京时间 2026-11-30 00:00 至 2026-12-07 00:00（左闭右开），即 UTC 2026-11-29 16:00 至 2026-12-06 16:00。  
**实际核查：** 2026-12-07 09:01–09:02（北京时间）。

## 本周速览

- **DuckDB Scales 首次可用，但入口是 Athena 托管预览。** 尚不能安装 Scales 自托管；更高的计算上限也不代表每条查询都跨节点执行。
- **引擎主线一边降低内存门槛，一边减少不必要的工作。** 精确分位数可溢写，连接过滤能在更多阶段生效，Parquet 热读减少统计合并、缓存争用和任务交接。
- **正确性修复与发布状态要分开看。** 几何裁剪和对象存储导出修复已合入主线，但维护回移仍开放；公开最新稳定版仍为 v2.0.1。

## 托管执行与存算分离

12 月 1 日官网发布 [DuckDB Scales 与 Amazon Athena](https://duckdb.org/2026/12/01/duckdb-scales) 公告。Scales 的开源版本计划在 **2027 年上半年**发布，并非已经可下载。按 [AWS 执行规则](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-execution.html)，符合条件的 Glue Catalog Parquet Hive 或 Iceberg 只读查询，在计算上限至少 8 DPU（或未设置）时才有机会用多个 worker；直接 `read_parquet('s3://…')` 即使与目录表混用仍是单 worker，单 worker 最多 4 DPU。做横向扩展对比时，应固定表、文件和 SQL，用 [实际峰值 DpuCount](https://docs.aws.amazon.com/athena/latest/ug/duckdb-usage-and-costs.html) 核实是否跨节点，而不是把配置上限当作实际用量。

同日的 [Atlan 案例](https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html) 展示的是另一条路：让进程内 DuckDB 读取 S3 上的 Parquet/Iceberg，在查询之外按租户和任务编排计算。案例中约 40% 的降本针对替换 StarRocks 的查询服务，不是 Scales 的实测，也不是 DuckDB 对 Spark 的通用结论。

## 聚合、连接与扫描

- **聚合：内存上限和 CPU 开销是两个问题。** DinosL 的 [#29217](https://github.com/duckdb/duckdb/pull/29217) 与 Laurens Kuiper 的 [#29593](https://github.com/duckdb/duckdb/pull/29593) 均于 11 月 30 日合入 main。前者让分组精确 `quantile`、`median`、`mad` 的状态可溢写；后者交错普通哈希表探测并缩短并行合并持锁时间，不是 perfect hash 改动。12 月 6 日新建的 [#29887](https://github.com/duckdb/duckdb/pull/29887) 仍是提案：避免可选 DISTINCT 改写为混合聚合物化全部输入。
- **连接：分清扫描裁剪、连接内部过滤和基数估算。** [#29591](https://github.com/duckdb/duckdb/pull/29591) 扩展运行时过滤可安全穿过的连接；[#29738](https://github.com/duckdb/duckdb/pull/29738) 与 [#29768](https://github.com/duckdb/duckdb/pull/29768) 在普通内存哈希连接内部减少不必要的探桶和哈希计算，仍保留外连接需要的未匹配行。这三项均已合入 main。[#29584](https://github.com/duckdb/duckdb/pull/29584) 让 LEFT JOIN 可计入未匹配左行；[#29845](https://github.com/duckdb/duckdb/pull/29845) 分别估算连接和其后过滤的输出，连接枚举仍使用完整谓词条件。这两项也已合入 main，但不直接证明读取量下降。
- **Parquet：热缓存优化不等于冷读带宽。** Laurens 的 [#29755](https://github.com/duckdb/duckdb/pull/29755)、[#29778](https://github.com/duckdb/duckdb/pull/29778)、[#29826](https://github.com/duckdb/duckdb/pull/29826) 与 [#29839](https://github.com/duckdb/duckdb/pull/29839) 均已合入 main，分别复用 reader 内的合并列统计、减少驻留范围的任务交接、并发查找缓存、改善无序预读的内存亲和性。作者的暖缓存 SF100 Parquet Q6 在 192 线程、启用本地文件缓存而保留默认元数据缓存配置时，缓存查找一项为 368→287 ms；不能与亲和性结果直接相加。另有 [#29654](https://github.com/duckdb/duckdb/pull/29654) 合入 main，替换原生 gzip 文件与 Parquet GZIP 页的 DEFLATE 实现，这是编解码层，而不是调度层。
- **异步打开失败不能悄悄结束扫描。** Robinho-MR 的 [#29882](https://github.com/duckdb/duckdb/pull/29882) 12 月 6 日提出在扫描锁内记录错误、释放锁后再唤醒，避免重调度或进度轮询形成锁顺序反转。贡献者的非 TSan RelDebug 对照中，旧版有 8/20 次超时，补丁版 40/40 次通过；不是独立复测，PR 仍开放。

## 正确性、扩展与发布边界

- **统计何时可信。** [#29669](https://github.com/duckdb/duckdb/pull/29669) 合入 main，失败追加回滚后不再把受影响行组的 min/max 当作精确统计。[#29587](https://github.com/duckdb/duckdb/pull/29587) 同样合入 main，拆列 GEOMETRY 的计算谓词不再错误地使用底层列段裁剪；直接 NULL 判断仍能裁剪，[v2.0 回移 #29883](https://github.com/duckdb/duckdb/pull/29883) 仍开放。[#29889](https://github.com/duckdb/duckdb/issues/29889) 和 [#29890](https://github.com/duckdb/duckdb/issues/29890) 则是另两个开放报告：等价谓词在各自 Iceberg 用例中读了 10 对 1、5 对 1 个文件。这里是扫描量差异，不是已证实的结果错误。
- **对象存储写入与重试。** [#29608](https://github.com/duckdb/duckdb/pull/29608) 主线修复显式关闭 `EXPORT DATABASE` 生成的两个 SQL 文件，避免数据对象写出后这两个文件未上传却不报错；[v2.0 回移 #29800](https://github.com/duckdb/duckdb/pull/29800) 仍开放。[#29759](https://github.com/duckdb/duckdb/pull/29759) 另行区分 HTTP 返回的传输失败和直接传播的异常，这不等同于所有上层错误都停止重试。
- **扩展接口。** [#29700](https://github.com/duckdb/duckdb/pull/29700)、[#25762](https://github.com/duckdb/duckdb/pull/25762) 和 [#29794](https://github.com/duckdb/duckdb/pull/29794) 已合入 main。C++ 表输入/输出算子可用同步回调流式推进并选择报告进度；C API V2 扩展可以并行准备 `COPY TO` 输出。Mark Raasveldt（Mytherin）参与推动进度回调入队；这些改动没有提供任意外部 I/O 完成事件的唤醒接口，也不表示单个文件可并发写入。
- **维护与稳定版。** 多匹配 `UPDATE … FROM` 的结果一致性及部分约束检查修复 [#29599](https://github.com/duckdb/duckdb/pull/29599) 已合入 v2.0 维护分支；不是同一周的 [MERGE 多匹配行为报告 #29861](https://github.com/duckdb/duckdb/issues/29861) 的已验证修复。核查时 [公开最新稳定发布](https://github.com/duckdb/duckdb/releases/latest) 仍为 v2.0.1。

## 方向观察（推测）

本周更有说服力的信号不是「所有负载都分布式化」，而是**把执行成本按层拆开**：Atlan 在查询之外编排，Athena 对符合条件的查询才跨 worker；引擎主线则继续打磨本地扫描、内存压力和逐阶段过滤。判断一个改动有没有帮助，应分别看扫描字节、连接探测、溢写和尾延迟，不能只看节点数、EXPLAIN 行数或一项峰值跑分。这是从本周公告与补丁得出的推测，不是项目路线图。

## 覆盖与限制

读取仓库 11 月 30 日至 12 月 5 日日报为线索；核查时 12 月 6 日日报尚无远端文件，已从官方 GitHub 时间窗、PR 和问题报告补查。对选入的改动复核实际合并记录、目标分支及当前状态，不把最近更新时间当成事件时间。[官方新闻页](https://duckdb.org/news/)及发布记录用于核对公告和稳定版。周报是精选，不穷举所有评论、扩展仓库与回移；所有性能和复现数字均来自上游，未独立运行。
