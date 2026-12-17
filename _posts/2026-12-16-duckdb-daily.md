---
title: "DuckDB 日报 · 2026-12-16：dux 预览与 JOIN 过滤下推"
date: 2026-12-16 12:00:00 +0800
description: "DuckDB 公布原生桌面应用 dux 的开源预览；主干合并跨压缩投影的 JOIN 运行时过滤，以及 shredded VARIANT 的类型化读取。"
coverage_date: "2026-12-16"
---

覆盖窗口：北京时间 12 月 16 日 00:00 至 12 月 17 日 00:00（左闭右开）。核查时间：北京时间 12 月 17 日 09:01。

## 今日速览

- **dux 桌面预览**：macOS 和 Windows 11 可以试用本地 AI、即时 SQL 和终端；Mac 上可直接在 Finder 预览 Parquet。
- **JOIN 运行时过滤穿过压缩投影**：一个固定计划的 TPC-DS 查询中，过滤得以下推到原始扫描。
- **shredded VARIANT 直接读类型化列**：向量内能走快路径的行不再逐行从根解析，其他行继续回退。

## 重要 PR

### 已合并到主干

- [#30406：压缩物化后的 JOIN 运行时过滤](https://github.com/duckdb/duckdb/pull/30406)（lnkuiper，12 月 16 日合并）：优化器追踪过滤键穿过投影和分组键，只消去类型、编码宽度及适用偏移匹配的编解码对，避免把未完整还原的表达式下推。作者在固定 build 计划的 TPC-DS SF100 Q80 中，扫描输出从约 807 万行降到约 18 万行，七次热运行的中位数从 1.810 秒降至 0.908 秒，排序结果一致；这不是默认计划下的普遍提速。
- [#30392：单整数等值 FULL JOIN 基数估计](https://github.com/duckdb/duckdb/pull/30392)（lnkuiper，12 月 16 日合并）：结合键范围和不同值数量，分别估算匹配对和两侧未匹配行，避免直接取较大输入行数时低估一对多输出。改的是估算，不改连接语义。
- [#30175：从类型化列直接读取 shredded VARIANT 路径](https://github.com/duckdb/duckdb/pull/30175)（xproblematique，12 月 16 日合并）：每个向量先解析一次键路径，能从类型化列取值的行直接读，其余仍从根解析。作者的 200 万行单线程测试里，部分 shredded 数据上的 `variant_value` 从 142 降到 106 毫秒；缺失键和残余字段对照基本不变。
- [#30455：Parquet 缓存命中时避免为预取估速额外开文件](https://github.com/duckdb/duckdb/pull/30455)（RecurseAndDesist，12 月 16 日合并）：已有底层文件句柄才使用它估速，否则使用缓存句柄的读样本。全命中且关闭验证时可避免仅为估速触发的远端打开；缺块和缓存验证仍按需打开。
- [#30118：扩展测试发现的正确性和恢复问题](https://github.com/duckdb/duckdb/pull/30118)（h4nsmuller，12 月 16 日合并）：独立合并了涵盖错误结果、内部错误、数据库文件或 WAL 无法打开等问题的一批修复；原始更大改动的其余部分另行审阅。

### 新提案，仍开放

- [#30466：利用 NULL 统计改进 JOIN 行组裁剪](https://github.com/duckdb/duckdb/pull/30466)（lnkuiper，12 月 16 日新建）：支持单键 NULL 安全 JOIN 的过滤判断，以及可空复合等值键的候选枚举。作者的聚簇单键 Bloom 用例从扫描 96 个行组降到 3 个，交错布局对照仍为 96 个。
- [#30422：排序归并分区同时受字节和行数约束](https://github.com/duckdb/duckdb/pull/30422)（ardentperf，12 月 16 日新建）：用线程预算和平均行宽缩小宽行分区，针对已经 spill 却仍无法固定内存块的情况；不是对全部排序阶段的硬内存上限。
- [#30464：同机进程共享远程文件块缓存](https://github.com/duckdb/duckdb/pull/30464)（h4nsmuller，12 月 16 日新建）：建议增加可选本地缓存目录，让不同进程或重启后的进程复用已拉取的远程块，仍需校验文件版本。

## 官方博客

[The dux Local User Interface for DuckDB (Preview)](https://duckdb.org/2026/12/16/on-graphical-user-interfaces)（Hannes Mühleisen，12 月 16 日；[官网文章源提交](https://github.com/duckdb/duckdb-web/commit/326b4ce80663a3db871b1bc81f5fc73a7ac1a1cc)）。这是开源原生桌面应用的预览，提供 macOS 和 Windows 11（x86、ARM）下载。除了用 llama.cpp 运行本地 Qwen3.5 对话，还有即时执行的 SQL 编辑器和终端模式。Mac 上最容易用起来的是 Finder Quick Look：选中 Parquet 文件就能预览列结构和样例行，不必先编写查询。未实测安装或性能。

## 方向观察

**推测**：近期优化越来越重视让扫描端利用已有信息，避免中间表达式或通用读取路径抹掉这些机会。#30406 在能证明压缩往返可消去时把过滤送回扫描，#30175 在能确定行已有类型化值时直接读列。两者都有明确回退或不受益的对照，不代表任意压缩表达式、VARIANT 路径或数据分布都能提速，也不是官方路线图。

## 覆盖与限制

GitHub 搜索返回窗口内新建 53 项、合并 28 项，两组有重叠；另按三个 UTC 子窗口筛选最近更新，再以入选 PR 的合并或创建时间为准。最近更新索引不能还原后来又更新的全部历史讨论。官网新闻索引、文章检索结果及官网源提交相互核对，RSS 未能直接读取。PR 作者的测试数据不是独立复测；合并到主干不等于稳定版可用。
