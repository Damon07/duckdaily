---
title: "DuckDB 日报 · 2026-11-29：文件系统上下文合入，空间过滤报告漏行"
date: 2026-11-29 12:00:00 +0800
description: "主干统一文件系统上下文并增加 C API V2 连接状态回调；Parquet 错计数有待审补丁，原生空间过滤另报漏行。"
coverage_date: "2026-11-29"
---

覆盖窗口：北京时间 2026-11-29 00:00 至 2026-11-30 00:00（左闭右开；UTC 11-28 16:00 至 11-29 16:00）。实际核查：北京时间 2026-11-30 09:02 起。

## 今日速览

1. **两项扩展接口工作合入 main**：底层文件系统调用改用明确的上下文，C 扩展可注册连接生命周期回调；位置读仍是同步的。
2. **两个漏行问题要分开看**：Parquet 字典过滤错计数已有开放补丁；持久化拆分空间列的过滤漏行是 2.0.0 的另一条报告。
3. **两项窗口函数修复待审**：带二级排序的 `IGNORE NULLS` 一处用错排名空间，另一处越界时漏用显式默认值。

## 重要 PR

### 扩展与文件系统

- [#29503：文件系统用必需的 Context 取代 FileOpener / QueryContext](https://github.com/duckdb/duckdb/pull/29503)（@Robinho-MR，@Mytherin 合并，**已合入 main**，北京时间 09:02）。原始文件系统后端不再靠可空的 FileOpener 参数取得操作上下文；上层绑定的文件系统仍负责传参。对外部文件系统扩展而言，这改变的是后端签名和上下文传递，不是新增异步位置读，也不是 [#29501](https://github.com/duckdb/duckdb/pull/29501) 的任务等待接口。
- [#29417：C API V2 连接状态回调](https://github.com/duckdb/duckdb/pull/29417)（@Robinho-MR，@Mytherin 合并，**已合入 main**，22:30）。将已有引擎连接状态暴露给 C 扩展，支持按连接和键惰性创建状态、释放用户数据，以及挂接查询、事务和 profiling 回调。它不是新的事务模型，不能据此假定稳定版已有该入口。

### 正确性与剪枝

- [#29540：校验字典表达式缓存的常量前提](https://github.com/duckdb/duckdb/pull/29540)（@carlopi，**开放**，目标 main，有 v2.0 回补标签）。承接 [#29527](https://github.com/duckdb/duckdb/issues/29527) 的 2.0.1 错计数：可折叠表达式在维护分支上不一定真的生成常量向量，补丁要求非字典实参实际为常量向量才复用整字典结果。作者报告在未修补的 v2.0 上回归用例三次均失败，补丁后通过；还不是已合并回补或稳定版修复。
- [#29554：原生 GEOMETRY 下推过滤漏行](https://github.com/duckdb/duckdb/issues/29554)（Afonso Lima，**开放报告**）。在报告者的 2.0.0、持久化拆分存储且带 CRS 的空间列用例中，推到扫描的空间函数只保留 **27,120/150,000** 行；聚合 FILTER、不拆分存储等对照返回 150,000。这不是 #29527 的 Parquet 字典路径，未确认其他版本范围。
- [#29553：正向 IN 带 NULL 时丢失扫描剪枝](https://github.com/duckdb/duckdb/issues/29553)（Weiwei Su，**开放报告**）。在其 2.0.0 的五项列表用例中，查询改写为 MARK JOIN 后失去扫描过滤，Iceberg 读取 **13/13** 文件；带下推的分区列或数据列对照分别为 **4/13** 和 **7/13**。这是有实测文件数的 Iceberg 性能报告，不是已证实的 Parquet 回退，也不是已合并 [#29505](https://github.com/duckdb/duckdb/pull/29505) 所针对的 NOT IN。
- [#29544：修正非 NULL 值的排名](https://github.com/duckdb/duckdb/pull/29544) 与 [#29546：越过非 NULL 值时使用显式默认值](https://github.com/duckdb/duckdb/pull/29546)（均 @kevintruong，**开放**）。前者处理 `LAG/LEAD` 的窗口顺序和二级顺序不一致时，把全体行排名误用于非 NULL 值的索引；后者单独修复查不到值时返回 NULL 而非调用者指定的默认值。两个 PR 分别关联 [#29537](https://github.com/duckdb/duckdb/issues/29537) 与 [#29538](https://github.com/duckdb/duckdb/issues/29538)。
- [#29545：恒假 LEFT JOIN 构造 NULL 投影时丢失绑定](https://github.com/duckdb/duckdb/issues/29545)（Jiacheng Ding，**开放报告**）。右侧过滤引用未输出列、上层还有连接时，报告者在 1.5.6、2.0.1 和一个开发版遇到绑定错误；禁用特定优化可恢复报告用例。另有 [#29556](https://github.com/duckdb/duckdb/pull/29556)（@dev-erebus，**开放**）修复物化 CTE 下连接重排导致的位置列错配；这是另一个触发条件，不是 #29545 的跟进补丁。
- [#29555：移除不会改变输出行数的未引用 UNNEST](https://github.com/duckdb/duckdb/pull/29555)（@h4nsmuller，**开放**）。可证明删去相应表达式不改变行数时，避免为无用输出拉入额外列或计算；例如只取 `SUMMARIZE` 部分指标时有机会省掉其他指标。不是任意未使用的 UNNEST 都能删除。

## 官方博客

[官网索引](https://duckdb.org/news/)和 [Atom](https://duckdb.org/feed.xml) 未见北京时间 11 月 29 日发布的新文章，最近一篇仍是 11 月 25 日 Hannes Mühleisen 的[交互 SQL 示例](https://duckdb.org/2026/11/25/star-trek-queries-duckdb.html)。

## 方向观察（推测）

连续的主干合并显示，扩展与存储调用正更多依赖显式上下文和生命周期接口。但今天两项合并没有更改底层读取的同步语义；是否能对接外部完成事件仍需独立证据。正确性验证方面，字典编码、拆分存储和窗口二级排序的案例都提示：验收应让待测路径与等价对照使用同一数据，分别核对行数、具体值和默认值。

## 覆盖与限制

按窗口筛查 GitHub 得到 10 条新建、2 条合并及 29 条最近更新记录（有重叠，更新结果会受后续活动影响），另补查公开问题及合并记录。文中的复现、测试及文件数来自报告者或作者，未独立运行。合入 main 不等于已发布；开放提案与维护标签也不等于回补。
