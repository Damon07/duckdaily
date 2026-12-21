---
title: "DuckDB 周报 · 2026-12-14 至 2026-12-20：扫描更早过滤，检查点更安全"
date: 2026-12-20 12:00:00 +0800
description: "Parquet 与 JOIN 在读出更多数据前排除不匹配行，自定义索引接入核心扫描，检查点恢复修复合并；官方发布 dux 桌面预览。"
coverage_date: "2026-12-20"
permalink: /weekly/2026/12/20/
---

覆盖窗口：北京时间 2026-12-14 00:00 至 2026-12-21 00:00（左闭右开）。核查时间：北京时间 2026-12-21 09:05 前后。

## 本周三件事

1. **减少无用扫描。** Parquet 跨列过滤、压缩键上的 JOIN 运行时过滤、整数 ANTI JOIN 扫描裁剪均已合并。
2. **检查点恢复有实质修复。** 写新元数据时保留旧 header 依赖的块；另有几项减少写放大、锁持有时间的工作，成熟度不同。
3. **应用端更容易直接查询数据。** 官方推出 dux 桌面预览，并介绍了一个用 DuckDB-Wasm 在浏览器查询医疗价格的案例。

## 查询执行：先确认是否需要一行，再读其余列

- **跨列比较与字典快路。** [#30369](https://github.com/duckdb/duckdb/pull/30369) 和 [#30361](https://github.com/duckdb/duckdb/pull/30361)（@lnkuiper，均在 12 月 15 日合并）分别让普通 Parquet 扫描在读出比较列后尽早判断 `a < b`，以及让 Parquet 或原生 DICT_FSST 的纯字典谓词只命中一个非 NULL 值时直接输出常量向量。前者少解码被过滤掉的行，后者减少下游重复处理；适用条件不同，不是每个过滤都受益。
- **JOIN 把更多工作交给扫描。** [#30406](https://github.com/duckdb/duckdb/pull/30406)、[#30402](https://github.com/duckdb/duckdb/pull/30402)、[#30466](https://github.com/duckdb/duckdb/pull/30466)（@lnkuiper，12 月 16–17 日合并）分别把运行时过滤推过匹配的压缩/解压对，用精确成员关系排除普通单整数等值 ANTI JOIN 的命中行，以及用 NULL 统计改进行组裁剪。NULL 处理和数据布局是收益边界：#30466 作者的聚簇示例扫描 96→3 个行组，交错分布对照仍是 96。
- **扫描与 SQL 接口。** [#30182](https://github.com/duckdb/duckdb/pull/30182)（@Maxxen，12 月 14 日合并）加入初版 V2 自定义索引接口，让核心扫描可消费扩展返回的行 ID；目前不提供自定义索引的持久化或缓冲管理。[#29786](https://github.com/duckdb/duckdb/pull/29786)（@Dtenwolde，同日合并）加入依赖 `ORDER BY` 的 `LIMIT … BY`，可表达“每台设备只取最新三条”；部分计划仍走窗口函数，不等于通用 Top-N 提速。[#30175](https://github.com/duckdb/duckdb/pull/30175)（@xproblematique，12 月 16 日合并）让适用的 shredded VARIANT 路径直接读类型化列，不适用的行仍走回退。

## 存储：守住恢复边界，再减少写回

- **保护旧检查点。** [#29393](https://github.com/duckdb/duckdb/pull/29393)（@carlopi，12 月 17 日合并）不再提前重写当前 header 仍引用的元数据块，避免写新 header 前中断时旧数据库状态无法打开。回归覆盖中断后重开，不改变文件格式。[#30266](https://github.com/duckdb/duckdb/pull/30266)（@dentiny，12 月 15 日合并）则缩短跳过 WAL 的自动检查点提交持有事务锁的时间；这是并发改进，不是同一个恢复修复。
- **减少无意义的 I/O。** [#30359](https://github.com/duckdb/duckdb/pull/30359)（@Robinho-MR，12 月 15 日合并）为压缩 CSV/JSON 写出并行压缩帧，并让自己的这类输出可并行读回。ART 侧，[#30405](https://github.com/duckdb/duckdb/pull/30405)（@artjomPlaunov）拟使空闲索引缓冲可淘汰，[#30612](https://github.com/duckdb/duckdb/pull/30612)（@dentiny）拟仅在需要搬迁时将 ART 节点标为修改。两项均在本周新建且仍开放，前者着眼于内存压力，后者着眼于检查点写放大。

## 官方博客与发布

- 12 月 15 日，[AccessMRF 医疗价格查询](https://duckdb.org/2026/12/15/accessmrf-browser-healthcare-prices)（Felix Haba、Geertjan Wielenga、Tim Cox）：用 DuckDB-Wasm 和 Frozen DuckLake 在浏览器查询约 10 TB 的远端数据，把查询计算放到用户设备；不是把整个数据集下载到浏览器。
- 12 月 16 日，[dux 桌面界面预览](https://duckdb.org/2026/12/16/dux-preview)（Hannes Mühleisen）：macOS 和 Windows 的原生本地界面，将 SQL 编辑、终端和本地自然语言分析放在一个应用里；这是应用预览，不是新的稳定引擎版本。
- [DuckDB GitHub Releases](https://github.com/duckdb/duckdb/releases) 未见窗口内新稳定版；核查时最新稳定条目为 11 月 20 日的 v2.0.1。上文“合并”不表示稳定版已包含。

## 下周观察

- [#30559](https://github.com/duckdb/duckdb/pull/30559)（@myrrc，开放）拟把表函数吸收谓词后的估计与上界交给连接规划器。值得看的是实际连接器能否提供独立验证的统计，以及接口改动如何处理兼容，不是优化器已经能从任意连接器得到准确行数。
- [#30542](https://github.com/duckdb/duckdb/pull/30542)（@leviathan0992，开放）拟把固定宽度 TIMESTAMP 分桶的重复计算移到批次外；具体查询收益还取决于后续聚合和执行路径。[#30506](https://github.com/duckdb/duckdb/pull/30506)（@Tishj，开放）则要厘清 COPY 文件何时归语句清理，尤其不能把提交成功后的报错误作回滚信号。

**方向观察（推测）：** 这一周最连贯的变化是让扫描更早拿到可用证据：列间比较、字典命中、JOIN 键成员关系和 NULL 统计各自能排除不同工作。但多数优化只对特定键、编码和布局生效；这不是通用加速，也不是官方路线图。

## 覆盖与限制

读取七期日报为线索，按北京时间日窗口补查公开 GitHub 合并记录并逐项核对关键 PR；官网索引、Atom 和稳定发布记录用于核对文章与版本。不穷举所有 PR 或评审，未独立复跑基准与 CI。跨周发生的进展只用于说明核查时状态，不计入上周事件。
