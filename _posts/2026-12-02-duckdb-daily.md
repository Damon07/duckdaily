---
title: "DuckDB 日报 · 2026-12-02：Scales 借 Athena 首次公开预览"
date: 2026-12-02 12:00:00 +0800
description: "DuckDB Scales 随 Athena 进入托管预览，尚未开源；主线修复行组统计和空间裁剪错误，并改进外连接运行时过滤与复杂 SQL 解析。"
coverage_date: "2026-12-02"
---

覆盖窗口：北京时间 2026-12-02 00:00 至 2026-12-03 00:00（左闭右开），即 UTC 2026-12-01 16:00 至 2026-12-02 16:00。核查时间：2026-12-03 09:03（北京时间）。

## 今日速览

- **DuckDB Scales 现在能用吗？** 随 Amazon Athena 提供托管预览；Scales 本体计划 2027 年上半年开源，目前不能把它当作可自托管的稳定扩展。
- **两个裁剪正确性修复进主线。** 失败提交留下的行组极值不能当作可见行的精确统计；按子字段存储的空间列也不能拿物理统计直接判断所有几何谓词。
- **主线扩展运行时过滤，并改善复杂 SQL 的解析。** 过滤可穿过部分右保留连接；深层 CTE 等语法的解析不再随嵌套程度超线性增长。

## 重要 PR

| PR | 作者 · 核查状态 | 变化与意义 |
|---|---|---|
| [#29669：回滚追加后的行组统计](https://github.com/duckdb/duckdb/pull/29669) | dentiny · 当日合并到 `main`，Mytherin 入队 | 失败提交可以撤销行，却留下被放宽的 min/max；行数正确不代表极值仍由可见行达到。标记受影响行组，在需要精确统计的路径上回退，避免把旧极值当作结果或裁剪依据。 |
| [#29587：修复按子字段存储的几何段裁剪](https://github.com/duckdb/duckdb/pull/29587) | kevintruong · 当日合并到 `main`，lnkuiper 入队 | 物理统计答不了的计算谓词回到逻辑几何求值；直接 NULL 检查仍可用外层有效位图。报告中的 checkpoint 后查询此前只返回 27,120 行，作者修复验证返回 150,000 行。 |
| [#29638：在计划树下层重绑依赖数据的 PREPARE](https://github.com/duckdb/duckdb/pull/29638) | DinosL · 当日合并到 `main` | 修复经 `EXPLAIN ANALYZE PREPARE` 等包装注册时内层计划保留旧统计的问题。数据追加后再次 `EXECUTE`，不能继续使用根据旧数据推导出的空结果。 |
| [#29591：运行时过滤穿过右保留连接](https://github.com/duckdb/duckdb/pull/29591)、[#28689：原始键过滤](https://github.com/duckdb/duckdb/pull/28689) | zoomxi、kryonix · 当日合并到 `main` | 前者允许过滤沿 RIGHT / RIGHT SEMI / RIGHT ANTI 的保留侧下推，不触碰补 NULL 侧或 FULL OUTER；后者在统计能证明整数窄化不改变键值时把过滤落在原始列，恢复使用 ART 索引的机会。两者分别改变过滤可达范围与落地方式。 |
| [#29690：用当前值域估算有限值过滤](https://github.com/duckdb/duckdb/pull/29690) | lnkuiper · 当日合并到 `main` | 结合当前值域与去重后的非 NULL 字面量估算 IN、同列 OR，减少跨物化 CTE 重复计算同一限制；保留通用选择率下限，不把去重数当作频率分布。 |
| [#29631：原生零列扫描](https://github.com/duckdb/duckdb/pull/29631) | carlopi · 当日合并到 `main` | 存储层能直接返回可见行数，不必为 `read_duckdb` 的空投影读取一列临时 row ID；不等于所有带条件的 `COUNT(*)` 都能只读元数据。 |
| [#29693：修复复杂 SQL 的解析增长](https://github.com/duckdb/duckdb/pull/29693) | Dtenwolde · 当日合并到 `main` | 对特定深层数据修改 CTE、NEAREST 连接和连续前缀运算符改为线性处理。作者的 9 层 CTE 用例从 1.60 秒降至约 0.02 毫秒，这是解析微基准，不是查询总耗时。 |
| [#29341：Arrow 默认输出格式升到 1.1](https://github.com/duckdb/duckdb/pull/29341) | h4nsmuller · 当日合并到 `main` | 宽 DECIMAL 默认可输出为 decimal256，UHUGEINT 用 decimal256(39,0) 保留完整无符号值；升级时值得复核下游 Arrow schema 假设。 |

**仍在报告阶段：** [#29676](https://github.com/duckdb/duckdb/issues/29676) 指出 v2.0.1 通过 HTTP 使用 `read_parquet(schema=…)` 按字段 ID 映射时，报告者的 1,500 万行输入被估成 1 行，导致连接选错哈希构建侧。名称映射对照得到正确量级，但语义不同，不是通用替代；目前是公开问题报告，不是已发布修复。

## 官方博客

**[DuckDB Scales and DuckDB in Amazon Athena](https://duckdb.org/2026/12/01/duckdb-scales)**（DuckDB 团队，页面及 Atom 标注 12 月 1 日；公告正文的[站点提交](https://github.com/duckdb/duckdb-web/commit/b2c7193296d0cec746f78a1772a2fecb9aecd6cb) 是北京时间 12 月 2 日 00:31，按实质更新纳入本期，不把提交时刻当作 AWS 开通时间）。

[DuckLabs 架构详解](https://ducklabs.com/news/2026/12/01/duckdb-scales)显示，协调器将逻辑计划拆成阶段，节点执行带明确输入文件的 SQL 任务，通过共享对象存储交接中间结果；先启动单机执行，延后启动分布式计划，先完成的一方获胜。当前可尝试的是[Athena 指定区域的托管预览](https://docs.aws.amazon.com/athena/latest/ug/duckdb-availability.html)；[Athena 客户端扩展](https://docs.aws.amazon.com/athena/latest/ug/connect-with-duckdb-extension.html)用来连接远端工作组，不是 Scales 自托管发行版。

## 方向观察

**推测：** Scales 先让单机和集群按查询竞争，而不是把所有查询搬到集群，说明首批设计想解决的是重查询的长尾。与此同时，主线仍在做零列扫描、运行时过滤和解析优化；这支持两条路径并行的判断，但不能据此断言未来自托管形态或非 S3 后端的表现。

## 覆盖与限制

GitHub 检索在覆盖窗口内返回 40 项新建、53 项合并；两组有密集活动的 `updated` 时间段拆到小时后仍触及上限，因此不报完整更新总数，重点条目以 PR 和合并记录为准。官网新闻页、Atom 与公告源交叉核对；[最新稳定发布](https://github.com/duckdb/duckdb/releases/tag/v2.0.1)仍为 v2.0.1，上表主线合并不等于已进入稳定版。未独立复跑作者测试或基准。
