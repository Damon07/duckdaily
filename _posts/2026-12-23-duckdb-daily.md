---
title: "DuckDB 日报 · 2026-12-23：DuckLake 升级、元数据压实与 HTTP 重构"
date: 2026-12-23 12:00:00 +0800
description: "DuckLake 固定版本更新，检查点元数据压实和 HTTP 响应重构合并；多项 Parquet 正确性修复落地。官网介绍 Hex 4.0 基于 Rust、DuckDB 与 Arrow 的执行架构。"
coverage_date: "2026-12-23"
---

覆盖窗口：北京时间 2026-12-23 00:00 至 2026-12-24 00:00（左闭右开，即 UTC 12-22 16:00 至 12-23 16:00）。

核查时间：北京时间 2026-12-24 09:03。合并、创建与审查事件按上述窗口归类；窗口外的状态变化单独标注。

## 今日速览

- DuckLake 在 DuckDB main 中更新至 6ee71c5，移除 27 份旧补丁，恢复 50 项测试；新增湖的目录格式存在兼容边界。
- 存储和 I/O：元数据压实、旧格式 WAL 兼容性、HTTP 响应重构以及多个 Parquet 正确性修复合并。
- 官方 Hex 案例：不再要求纯 SQL 项目启动 Python；此前 UNION ALL 的显著小分支收益也收到了大分支性能退化的审查反馈。

## 重要 PR

### 已合并至 main

- [#30722 · Update DuckLake to 6ee71c5 and remove its 27 patches](https://github.com/duckdb/duckdb/pull/30722) — PeterVanHolland，12 月 23 日 16:41（北京时间）合并。DuckDB main 的 DuckLake pin 追上带分支、标签及 REST catalog 支持的上游，恢复 50 项测试并新增自动加载的 25 个函数和 3 项设置。仍新增五份对齐测试及 Windows 兼容的补丁。新湖使用 catalog 版本 2.0-dev1，旧 pin 无法读取；现有 1.1 湖保持 1.1。[PR CI](https://github.com/duckdb/duckdb/actions/runs/51247573948) 成功；并非稳定版发布。
- [#29518 · Compact mostly-free metadata blocks by rewriting all metadata chains in a checkpoint](https://github.com/duckdb/duckdb/pull/29518) — carlopi，12 月 23 日 23:51 合并。继 #29393 的检查点安全修复后，解决旧链长期固定部分空闲元数据块的空间问题。当至少两个磁盘元数据块的总体使用率不超过四分之一时，检查点重写全部元数据链，可靠同步新头部之后才释放旧块；metadata_compaction 默认启用。作者 60 行组、60 次单行删除检查点测试的元数据块 61→2，平均检查点耗时 5.4→6.5 ms。它是在空间与重写成本之间取舍，并非单纯加速；[CI](https://github.com/duckdb/duckdb/actions/runs/51293265150) 成功。
- [#30715 · Only write db_identifier and checkpoint_iteration in the WAL header for storage v1.4.0+](https://github.com/duckdb/duckdb/pull/30715) — sohamm20，12 月 23 日 20:07 合并。修复面向 v1.3 存储格式时 WAL 头字段版本判断错误，降低旧版 DuckDB 回放不兼容的风险；作者验证了 1.3.2 读取修复后产生的对应 WAL。
- [#30655 · Centralize HTTP response delivery](https://github.com/duckdb/duckdb/pull/30655) — HendrikLambert，12 月 23 日 03:13 合并。核心 HTTP 层统一流式交付、缓存及主动停止，主动停止不重试，传输错误保留已接收的响应元数据。HTTPFS 的新回调路径目前只涵盖 GET；POST 响应改从 HTTPResponse 读取。后续 [#30712 · Simplify HTTP response diagnostics](https://github.com/duckdb/duckdb/pull/30712)（HendrikLambert，19:52 合并）统一诊断格式、区分原始错误与重试注释，并适配扩展。对依赖内部 HTTP 接口的扩展是兼容变化。
- Parquet 正确性集中修复：[#30478](https://github.com/duckdb/duckdb/pull/30478)（sankarreddy-atlan）当 VARIANT 的 overlay 仍有真实值时保持字段统计未知，避免不安全裁剪；[#29723](https://github.com/duckdb/duckdb/pull/29723)（xiaoxuandev）按 field ID 读取时跳过无 ID 列而非提前结束映射，Iceberg name mapping 也受益；[#29682](https://github.com/duckdb/duckdb/pull/29682)（xiaoxuandev）多文件 COPY 保留显式和分析得到的 VARIANT shredding 配置，避免后续文件写入布局不符。三项均于当天晚间合并。
- [#30658 · Stop including table_function_input.hpp from the table_function.hpp umbrella](https://github.com/duckdb/duckdb/pull/30658) — carlopi，12 月 23 日 18:44 合并。配合 [#30698](https://github.com/duckdb/duckdb/pull/30698)、[#30699](https://github.com/duckdb/duckdb/pull/30699)、[#30700](https://github.com/duckdb/duckdb/pull/30700)（smvv）显式声明核心、函数及扩展的头文件依赖。以前通过公共 umbrella 间接得到完整 TableFunction 输入和状态类型的第三方扩展，应检查直接 include。作者未测得明确的 clean-build 耗时改善；[PR CI](https://github.com/duckdb/duckdb/actions/runs/51276389819) 成功，并不意味着所有树外扩展均已验证。
- 两项优化器正确性修复：[#30239](https://github.com/duckdb/duckdb/pull/30239)（AllyNav）禁止对 product 聚合状态做双侧提前聚合后的重复组合，避免溢出与 NaN；单侧下推仍保留。[#30242](https://github.com/duckdb/duckdb/pull/30242)（AllyNav）抽样、动态过滤或分区扫描存在时，不再将 ROW_NUMBER 直接替换为存储行号，避免结果出现不连续编号。均为窗口内合并。

### 新建／实质进展：尚未合并

- [#30739 · Reorder joins around extension operators and keep them in the plan](https://github.com/duckdb/duckdb/pull/30739) — Dtenwolde，12 月 23 日 16:47 新建，open。扩展逻辑算子作为独立关系参与外部连接排序，保持其自身语义边界；子树单独优化。作者在 DuckPGQ 的特定图路径连接计划中测得 2.216→0.008 秒（边表路径搜索），原计划有大量无用笛卡尔积。[窗口内审查](https://github.com/duckdb/duckdb/pull/30739#pullrequestreview-6480619257)指出没有估计值的扩展算子可能造成退化及测试失败；核查时[窗口外后续审查](https://github.com/duckdb/duckdb/pull/30739#pullrequestreview-6484554476)认为原 blocker 已处理，但仍指出 ASOF JOIN 的计划性能问题。仍需扩展场景验证。
- [#30714 · Keep aggregate arenas resident under a sink-wide byte budget](https://github.com/duckdb/duckdb/pull/30714) — DinosL，12 月 23 日 05:56 新建，open。尝试以整个哈希聚合 sink 的统一字节预算保留 arena，而非各线程固定配额下频繁导出可变长聚合状态。[审查](https://github.com/duckdb/duckdb/pull/30714#pullrequestreview-6472708306)指出部分受限内存查询出现 OOM，且部分 spill 查询退化，即使当前 CI 成功也不能认为内存预算策略已经成熟。
- [#30747 · Batch consecutive same-table DELETE_TUPLE entries in WALWriteState](https://github.com/duckdb/duckdb/pull/30747) — dentiny，12 月 23 日 19:33 新建，open。将同表连续稀疏删除的行 ID 汇总到现有缓冲，在表切换或其他类型记录前刷新，保持记录顺序且不改变格式。作者 500 个向量、每个删除 1 行的场景，WAL 27,594→4,143 字节；密集删除对照基本不变。核查时[CI](https://github.com/duckdb/duckdb/actions/runs/51321883901)成功，仍是提案。
- [#30752 · Avoid in-place RowGroup truncation during concurrent RevertAppend](https://github.com/duckdb/duckdb/pull/30752) — jallen，12 月 23 日 20:32 新建，open。提议让失败追加的回滚避免修改仍被扫描持有的行组。涉及行组生命周期和 WAL 回放一致性；当前 CI 未通过，窗口外审查仍有正确性和并发阻塞意见，暂不能据此认定已修复。
- **昨日性能提案的后续**：[#30704 · Perf/union shared sink state](https://github.com/duckdb/duckdb/pull/30704)（krleonid）仍 open。[12 月 23 日 22:24 的审查](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6481016409)针对旧提交 86c1603：确认大量小分支提速，但 Arm Linux 单线程 48 个较大有序分支的排序从 0.61 秒变成 1.21 秒，互不重叠分组也出现退化。不能将先前的 24.5→0.23 秒推广到所有 UNION ALL。**窗口外状态（北京时间 12 月 24 日 05:48）**：[作者回应](https://github.com/duckdb/duckdb/pull/30704#discussion_r5039015075)已为部分 sink 加源估算行数限制，并报告两项退化回到基准，新 head [CI](https://github.com/duckdb/duckdb/actions/runs/51463709008)成功；尚无独立复测结论，新进展留待下一期。

## 官方博客

[From SQL Bridge to Agent Infrastructure: DuckDB at Hex](https://duckdb.org/2026/12/23/hex-agent-infrastructure)（2026-12-23，Caitlin Colgrove、Sam Harkness、Geertjan Wielenga、Tim Cox）。Hex 4.0 将执行协调层重建为 Rust Hub，独立的仓库、DuckDB 和 Python worker 按项目依赖图并行运行，以 Arrow 保存中间结果；纯 SQL 项目不再必须启动 Python。文章所列四个内部分析应用快了约 4–15 倍，是整个架构调整的效果，不能归因于 DuckDB 单一优化。实践意义在于嵌入式 SQL 引擎可以作为 Agent 多步骤分析的执行基础，不必让每个操作都经过 Python 运行时。Iceberg 与浏览器 WASM 属于文中探讨的未来方向，并非已发布功能。

## 方向观察（推测）

元数据压实、WAL 兼容以及 DuckLake pin 对齐显示存储维护和跨版本可靠性是重要工作；HTTP 和头文件接口整理也直接关系扩展升级成本。多个聚合、连接优化的反例提醒：不能只按单 workload 的加速比评价优化，内存、数据分布和分支规模同样重要。这是基于当日 PR 的观察，不是已确认的官方路线图。

## 覆盖与限制

GitHub 按 UTC 创建、合并、更新时间分别检索获得 30、37、87 条结果（检索时快照，不相加；更新时间不等于全部讨论事件，后续更新可能移出集合）。筛选重点条目并核对详情与审查。[官网博客索引](https://duckdb.org/news/)与[Atom feed](https://duckdb.org/feed.xml)交叉核查（最新条目 Hex，日期 12 月 23 日），未见当日新稳定版正式发布。性能数字来自作者或审查者，未独立复测；main 合并与稳定版发布不同，CI 通过也不证明每个扩展或工作负载均通过验证。
