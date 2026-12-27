---
title: "DuckDB 日报 · 2026-12-26：运行时过滤调度、UNION 内存控制与 Parquet 写入恢复"
date: 2026-12-26 12:00:00 +0800
description: "运行时过滤扩展到范围连接，UNION 聚合任务预算覆盖更复杂的依赖；Parquet 写入故障后的元数据清理、读路径与 WAL 正确性同步推进。"
coverage_date: "2026-12-26"
---

覆盖窗口：北京时间 2026-12-26 00:00 至 12-27 00:00（左闭右开），即 UTC 12-25 16:00 至 12-26 16:00。实际核查时间：北京时间 12-27 08:58。

## 今日速览

- **查询执行**：#30896 将运行时过滤的调度时点移到连接构建端完成阶段；#30840 扩大 UNION ALL 聚合内存控制的适用范围。
- **Parquet**：#30853 在失败写入之后清理未提交行组的索引元数据；#30844 将行组起始位置和预读范围的查找降复杂度。
- **存储与恢复**：#30822 修正 ALTER TYPE 在 WAL 重放时重复转换及并发提交阻塞问题，#30747 继续优化稀疏删除的 WAL 记录。以下均为开放提案，不代表稳定版已经包含变更。

## 重要 PR

### 查询优化与执行

- [#30896 Schedule join runtime filters at the base pipeline finish stage](https://github.com/duckdb/duckdb/pull/30896)（Mun09，**open；26 日新建**）：IE_JOIN、ASOF_JOIN 的构建与探测可能处于同一个 MetaPipeline；等整个 pipeline COMPLETE 才调度运行时过滤过晚。提案改用基础 pipeline 的 FINISH 阶段，并将 IE_JOIN 纳入过滤生产者。作者的构造查询中，进入 GROUP BY 的探测端输入由 200,000 行变为 105 行，这是中间行数而非端到端耗时。[26 日 19:15 北京时间评审](https://github.com/duckdb/duckdb/pull/30896#pullrequestreview-6514054423)无阻断项但建议补测试；27 日 00:21 的[后续评审](https://github.com/duckdb/duckdb/pull/30896#pullrequestreview-6515690862)确认测试改进，仍缺完整回归基准。
- [#30840 Bound concurrent scan tasks feeding shared hash aggregates across UNION ALL branches](https://github.com/duckdb/duckdb/pull/30840)（kevintruong，**open；26 日更新**）：共享聚合的兄弟扫描任务必须持有动态 worker slot 至结束，而不是仅限制同一时刻运行的线程。新 head 8f15f37f 将带额外依赖的分支也纳入预算，去除等待所有分支注册的前提。[26 日 19:25 评审](https://github.com/duckdb/duckdb/pull/30840#pullrequestreview-6514095647)确认此前带 Join 或标量子查询的 OOM 回归用例现在通过；但模拟每次读取增加 50ms 延迟时，64 小 Parquet 文件、2 线程的测试由 3.4s 变为 4.9s（8 线程 3.3s→3.6s）。任务数限制不是字节级内存预算。这与 [#30704](https://github.com/duckdb/duckdb/pull/30704) 的 LocalSinkState 复用是不同的机制；后者 26 日凌晨[评审](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6510279404)暂无新问题，仍开放。
- [#30851 Prevent spurious unmatched rows when LIMIT stops an outer join early](https://github.com/duckdb/duckdb/pull/30851)（cloris-lin，**open；26 日更新**）：LIMIT 或受限 DISTINCT 可以提前声明不需要更多输入，后续 pipeline 不应继续将还没被探测的外连接 build 行误当成真正未匹配。新版本还在适用的内存 Hash Join 中提前释放哈希表。[26 日评审](https://github.com/duckdb/duckdb/pull/30851#pullrequestreview-6512046675)无阻断项，但跨物化 CTE 的同类症状另由 #30880 跟踪；[作者在 26 日 23:22 的讨论](https://github.com/duckdb/duckdb/pull/30851#issuecomment-8096450585)也区分空 cross product 和尚未覆盖的 C API operator。
- [#30886 Avoid dead executor state allocations](https://github.com/duckdb/duckdb/pull/30886)（dentiny，**open；26 日新建**）：避免 in-out 表函数扫描中马上被 Reference 覆盖的 VectorCache，并仅为真正使用 FILTER 的 DISTINCT 聚合准备专用状态。[26 日 21:06 的 exact-head 评审](https://github.com/duckdb/duckdb/pull/30886#pullrequestreview-6514621626)无新问题；其构造查询比上一个 PR 版本每线程少 16 次分配，普通聚合主要是小幅优化，ARM 样本不能推广至全部负载。
- [#30891 Match cast expression indexes in IndexKeyMapper and guard reverse cast overrides](https://github.com/duckdb/duckdb/pull/30891)（dentiny，**open；26 日新建**）：修正范围比较简化后无法匹配 cast 表达式索引、以及反向自定义 cast 被错误使用的问题。[26 日 20:52 的评审](https://github.com/duckdb/duckdb/pull/30891#pullrequestreview-6514538566)发现链式 cast 的 struct 字段索引可能丢行，ICU 纳秒时区时间戳的过滤也可能丢失行组剪枝。核查时 head 已继续更新，不能把旧评审直接当作新 head 的结论。 
- [#30873 Preserve throwing operands during statistics-based folding](https://github.com/duckdb/duckdb/pull/30873)（AllyNav，**open；26 日新建**）：统计范围足以判断某谓词永远为假，不一定足以证明其计算过程不会抛异常。提案为统计传播增加当前值域下的可抛异常信息，避免常量折叠和 zone-map 剪枝悄悄吞掉原本应该出现的错误。[26 日评审讨论](https://github.com/duckdb/duckdb/pull/30873#discussion_r5061420907)指出过早退出 OR 简化可能妨碍过滤下推；新 head 已更新，仍待最终验证。

### Parquet 与存储

- [#30853 Fix async write error propagation during Parquet COPY](https://github.com/duckdb/duckdb/pull/30853)（Liuzw1998，**open；26 日更新**）：前一版解决异步写入先回调、后发布错误的竞态；本日 [4fad8bd3](https://github.com/duckdb/duckdb/commit/4fad8bd32b48e8d19c890e4c5c437dd2efd2a8c3)（北京时间 23:23）新增失败行组 flush 的清理，包括尚未写入文件元数据的 bloom filter、page index 和相关计数；Finalize 也优先抛原始写入错误。API 回归覆盖同步部分写入失败、GeoParquet V1 不支持的 CRS 和后续连接可用性。[同 head CI](https://github.com/duckdb/duckdb/actions/runs/51971759749)于窗口内启动，27 日 00:32 结束：TSan 和 Linux Release Tests 通过，Tidy Check 因两处窄化转换失败，整体仍红；27 日 03:31 [评审](https://github.com/duckdb/duckdb/pull/30853#pullrequestreview-6516641874)无阻断项，两者均为次日进展。尚未验证真实 S3 的行为。
- [#30844 Avoid quadratic row-group offset and read-ahead lookups in Parquet reader](https://github.com/duckdb/duckdb/pull/30844)（sjbashir，**open；26 日更新**）：利用行组行数前缀和避免重复遍历，重排预读范围管理、支持快速查找；新版本也覆盖 file_row_number 查询的相关计算。[26 日 16:21 评审](https://github.com/duckdb/duckdb/pull/30844#pullrequestreview-6513347800)报告散布小页的构造测试 0.87→0.08s、file_row_number 过滤 0.67→0.10s，结果和读取字节相同。尚无基准防止此性能回退，远程文件未验证，不代表通用 Parquet 加速倍数。
- [#30897 Backport fix for deprecated Parquet min/max statistics](https://github.com/duckdb/duckdb/pull/30897)（narainm，**open；26 日新建，目标 v2.0-cyanoptera**）：将旧 Parquet min/max 统计的修复回移到维护分支，避免不正确的有符号排序导致错误裁剪。[26 日 16:14 评审](https://github.com/duckdb/duckdb/pull/30897#pullrequestreview-6513321274)额外识别大无符号整数的旧统计问题；27 日 00:22 后作者确认另加无符号修复，27 日 03:16 的[评审](https://github.com/duckdb/duckdb/pull/30897#pullrequestreview-6516574223)称该修复仍未进入 main。回移提案不等于已发布补丁。
- [#30822 Write the converted values of ALTER TYPE to the WAL](https://github.com/duckdb/duckdb/pull/30822)（fastio，**open；26 日更新**）：将已转换的值用现有 WAL 记录表达，避免 WAL 重放连接的时区、转换函数等使提交后的值发生变化。不支持原地更新的复杂类型和旧存储版本仍走原路径。[26 日 18:23 的评审](https://github.com/duckdb/duckdb/pull/30822#pullrequestreview-6513847500)确认上版并发列类型转换导致新事务停滞的问题已修复，仍建议增加直接并发回归测试。
- [#30747 Batch consecutive same-table DELETE_TUPLE entries in WALWriteState](https://github.com/duckdb/duckdb/pull/30747)（dentiny，**open；26 日更新**）：将同表连续稀疏删除的行 ID 按向量容量合并写入，减少记录头、序列化和重放次数。作者的 500 个分散删除样本描述 WAL 27,594→4,143 字节（约减少 85%）；[26 日 23:48 的评审](https://github.com/duckdb/duckdb/pull/30747#pullrequestreview-6515537101)无新问题，并确认 v2.0.1 能重放合并记录；其他旧版本仅阅读代码，测试限 ARM。 
- [#30834 Probe transaction-local append indexes during index scans](https://github.com/duckdb/duckdb/pull/30834)（dentiny，**open；26 日更新**）：索引扫描有机会直接探测本事务尚未提交的 append index，而不是扫描全部本地行。[26 日 22:25 评审](https://github.com/duckdb/duckdb/pull/30834#pullrequestreview-6515018346)确认早期问题已解决；单线程 100 万未提交行的点查 1.4→0.52ms，但 2,000 行宽范围查询可能更慢，说明仍须权衡索引与向量扫描。
- 其他值得跟进的低层优化：[ART 叶节点批量合并 #30864](https://github.com/duckdb/duckdb/pull/30864)（dentiny，open；26 日评审低基数建索引至多快约 5%）；[插入版本 ID 压缩 #30861](https://github.com/duckdb/duckdb/pull/30861)（dentiny，open；26 日评审指向仍需 checkpoint 回收的旧快照边界）。这类改动的收益高度依赖实际负载。

## 官方博客

核对 [DuckDB Engineering Blog](https://duckdb.org/news/) 与 [官方 Atom feed](https://duckdb.org/feed.xml)：覆盖日未见新文章。最新仍为 12 月 23 日的 [From SQL Bridge to Agent Infrastructure: DuckDB at Hex](https://duckdb.org/2026/12/23/hex-agent-infrastructure.html)，不重复计入昨日。

## 方向观察（推测）

运行时过滤在复杂 pipeline 的传播、共享聚合状态和活跃任务约束、Parquet 元数据上的快速访问及错误恢复，都在尝试降低执行引擎面对复杂查询和多文件时的隐性成本。值得注意的是，#30840 的延迟读反例、#30834 的宽范围扫描反例同时提醒：内存保护、索引和并行策略需按负载选择，不宜用单项基准推断总体吞吐。上述均是公开提案观察，不是 DuckDB 官方路线图。

## 覆盖与限制

GitHub 公共 PR 搜索在指定 UTC 窗口返回 28 个新建、0 个合并和 93 个最后更新时间落入窗口的快照记录（更新搜索不是完整事件历史，之后又更新的 PR 会漏出此集合）；补查了重要 PR 的详情、提交和评审。只将窗口内创建、提交或讨论作为当日事件，次日核查进展另注。评审机器人和作者报告的构造测试不是独立跨平台完整回归；未验证稳定版包含未合并的功能。