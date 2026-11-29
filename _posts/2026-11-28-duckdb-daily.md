---
title: "DuckDB 日报 · 2026-11-28：扩展扫描可等待任务，Parquet 字典过滤曝出错计数"
date: 2026-11-28 12:00:00 +0800
description: "C API V2 数据源调度与 Parquet 逐文件行范围过滤合入 main；2.0.1 新报 Parquet 错计数，SIMD 系列仍待审。"
coverage_date: "2026-11-28"
---

覆盖窗口：北京时间 2026-11-28 00:00 至 2026-11-29 00:00（左闭右开，UTC 11-27 16:00 至 11-28 16:00）。核查：北京时间 2026-11-29 08:59。

## 今日速览

1. **扩展扫描的两块能力合入 main**：数据源可等待 DuckDB 调度的任务，Parquet 文件列表可定义每个文件的可见行。
2. **2.0.1 有新的 Parquet 错计数报告**：字典编码、谓词下推和部分行筛选组合时，单线程重复跑也可能得到不同结果；修复仍待合并。
3. **Peter Boncz 拆分 SIMD 优化**：从位解包、扫描保留选择向量，到下游连续算术，三个 PR 均开放，同一测试的对照展示了组合收益。

## 重要 PR

### 扩展 API：任务调度与文件可见行

- [#29501：C API V2 数据源声明执行结果并等待任务](https://github.com/duckdb/duckdb/pull/29501)（@Robinho-MR，**已合入 main**，北京时间 18:26；@Mytherin 加入合并队列）。新的不稳定接口允许回调返回空批次及至少一个 DuckDB 任务，表示 `BLOCKED` 而非扫描结束；同步扫描模式仍会内联运行这些任务。它覆盖数据源，不是 table in-out 的异步接口，也不提供等待外部 I/O 完成后唤醒的机制。开放的 [TPC-DS 移植 #29523](https://github.com/duckdb/duckdb/pull/29523) 已用 `Yield()` 在数据生成步骤间交还执行机会；[TPC-H 移植 #29522](https://github.com/duckdb/duckdb/pull/29522) 是另一项开放提案。
- [#29441：用 SQL 描述 Parquet 文件的可见行](https://github.com/duckdb/duckdb/pull/29441)（@Robinho-MR，**已合入 main**，18:26；@Mytherin 加入合并队列）。文件列表的 `filter_query` 可返回行号区间或位图，表达删除位置等扫描约束；有此条件时不能直接从 Parquet 元数据拿整文件计数。查询在扫描事务中执行，只限单条只读 SELECT，但仍能读取调用方有权访问的内容，因此只接受可信文件列表。合并提供 DuckLake 等扩展可用的构件，不代表 DuckLake 已完成迁移。配套的 [#29499](https://github.com/duckdb/duckdb/pull/29499) 同日 **合入 main**：事务继承连接复制创建时的搜索路径，V2 表函数也可声明稳定性供优化器判断能否共享扫描。

### 查询正确性：计数与结果集是两种检查

- [#29527：下推 OR 后字典编码 Parquet 计数不稳定](https://github.com/duckdb/duckdb/issues/29527)（Afonso Lima，**问题报告**，21:24）。报告用例应返回 14,053 行，普通编码、物化和禁用过滤下推的对照均一致；字典编码用例在同一连接上反复运行仍可偏离。**截点后跟进**：[Carlo Piovesan 的 #29540](https://github.com/duckdb/duckdb/pull/29540) 在北京 11 月 29 日提出，要求字典缓存的其他实参实际为常量向量，防止把短的普通向量当作常量重用；核查时开放，未确认维护线合入或稳定版修复。
- [#29535：保护公共子计划的自连接输入身份](https://github.com/duckdb/duckdb/pull/29535)（@viliamgonda，**开放**）。[原报告 #29512](https://github.com/duckdb/duckdb/issues/29512) 中，给查询加上不相连且非空的一份自连接后，2.0.1 的 `DISTINCT` 从应有的四条变成一条，`COUNT(*)` 却正确返回 16。提案跳过不同输入被映射成同一规范表标识的候选；只验行数不能发现这类错误。
- [#29532：CSV 的坏行判定不再取决于投影列](https://github.com/duckdb/duckdb/pull/29532)（@carlopi，**开放**）。作者报告，同一 `ignore_errors` 读取的 `COUNT(*)` 返回五行而 `SELECT *` 只返回三行。补丁也验证未投影列，并让 `store_rejects` 记录相关错误；一个 16 列窄投影用例的 CPU 用量约为原来的 2.5 倍，不适用于未启用 `ignore_errors` 的扫描。
- [#29505：过滤位置的字面量元组 NOT IN 遇 NULL 可剪枝](https://github.com/duckdb/duckdb/pull/29505)（@lnkuiper，**已合入 main**）。针对 WHERE 中的受支持形式生成空结果，不改变投影里的三值逻辑，也不要套用于方括号列表或普通等值 ANTI JOIN。

### 性能：三步 SIMD 与内存回收

- [#29515 位解包](https://github.com/duckdb/duckdb/pull/29515)、[#29516 扫描切片](https://github.com/duckdb/duckdb/pull/29516)、[#29517 连续算术](https://github.com/duckdb/duckdb/pull/29517)（Peter Boncz，**均开放**），承接 [#23313 中 Mark 对拆分的建议](https://github.com/duckdb/duckdb/pull/23313)。高保留率时沿用扫描选择向量，下游在选择一致且符合密度条件时，可对不溢出的整数和 DECIMAL 算术先连续计算再套回选择。作者在 M1 单线程、保留 98% 行的 SUM 上，同一对照分别为 main **0.458 s**、加入位解包和算术但不保留切片 **0.425 s**、三项合用 **0.367 s**（交错四次取最佳）；全套改动下 TPC-H Q1 为 1.711→1.556 s，Q3 为 0.913→0.920 s。不能将三个 PR 的独立百分比相加，也不能外推到分组哈希聚合或 x86。
- [#29521：Top-N 压实时释放落选字符串](https://github.com/duckdb/duckdb/pull/29521)（@kevintruong，**开放**）。复制保留行的字符串，让旧堆可回收；作者的一线程 300 万行 Parquet 用例，峰值缓冲区内存从 635.6 降至 54.7 MiB，不是总进程 RSS。[#29526](https://github.com/duckdb/duckdb/pull/29526)（同作者，**开放**）改用写时复制共享 lambda 绑定数据；合成的 16 层嵌套测试中，八组配对测量的 PREPARE 中位数从约 2,235 降至 5.43 ms，不是查询运行时间。

### 存储与扩展测试

- [#29393](https://github.com/duckdb/duckdb/pull/29393) 与 [#29518](https://github.com/duckdb/duckdb/pull/29518)（@carlopi，**均开放**）已拆分：前者防止原地改写活动 checkpoint 头部仍引用的元数据块，后者有条件地重写元数据链以回收大部分为空的块。崩溃安全与空间回收是两项不同的验证。
- [#29533：写入加密 Parquet Bloom filter](https://github.com/duckdb/duckdb/pull/29533)（@carlopi，**开放**）承接已合入读端的 [#29484](https://github.com/duckdb/duckdb/pull/29484)，让点查能在符合条件时剪掉行组；不包括加密页索引。
- [#29497：扩展补丁栈预检](https://github.com/duckdb/duckdb/pull/29497)（@smvv，**已合入 main**）在 PR 和合并队列检查扩展完整补丁栈能否应用到固定修订。[#29519](https://github.com/duckdb/duckdb/pull/29519)（@carlopi，**开放**）则处理 #28403 后 `test` 和 `test/sql` 一并传入造成的重复测试 ID，在发现和运行两个路径去掉重复或嵌套的根；这和运行后缺测试数据不同。

## 官方博客

[官网文章索引](https://duckdb.org/news/)与 [Atom](https://duckdb.org/feed.xml) 均未见 11 月 28 日新文章。最近一篇仍是 Hannes Mühleisen 11 月 25 日的 [I Don’t Want a Lesson in Computer Science!](https://duckdb.org/2026/11/25/star-trek-queries-duckdb.html)；本期不作为新增报道。

## 方向观察（推测）

扩展开发正获得更多原先依赖引擎内部接口的能力：共享事务与命名解析、可独立描述扫描行，以及任务驱动的暂停和继续。TPC-DS 提案是一个实际使用例，但目前它仍待审，新调度入口也标为不稳定；还不能据此推断通用外部异步 I/O 或稳定版本的交付时点。SIMD 系列则显示保留批次结构可为下一算子创造优化机会，但不是所有选择率和查询都受益。

## 覆盖与限制

GitHub 搜索返回当日新建 24 条、合并 8 条、按两个区间共 47 条最近更新记录；类别可重叠，最近更新时间也可能被后续活动覆盖，因此另核对重点链接的事件时间与状态。基准和复现来自具名作者、报告者或 PR 附带测试，未独立重跑。合入 main 不等于稳定版已发布。
