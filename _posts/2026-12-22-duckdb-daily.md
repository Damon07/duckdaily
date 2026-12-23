---
title: "DuckDB 日报 · 2026-12-22：检查点正确性、Lambda 优化与执行状态复用"
date: 2026-12-22 12:00:00 +0800
description: "检查点待写块生命周期和 ART 写放大优化合并，Lambda 统计传播落地；并发插入与大量 UNION ALL 分支优化仍在审查。官网发布 Ziran ADI 案例。"
coverage_date: "2026-12-22"
---

覆盖窗口：北京时间 2026-12-22 00:00 至 2026-12-23 00:00（左闭右开，即 UTC 12-21 16:00 至 12-22 16:00）。

核查时间：北京时间 2026-12-23 09:01。状态为核查时状态；合并时间按覆盖窗口归类。

## 今日速览

- 存储：检查点待写块生命周期修复、ART 只读 vacuum 遍历已合并；并发插入与 vacuum 的解耦仍是提案。
- 执行：Lambda 统计传播已合并；多分支 UNION ALL 复用 sink 状态有显著的特定工作负载收益，但尚未合并。
- 官网：Ziran ADI 桌面应用案例，DuckDB 负责统计计算，Python 建模，本地语言模型负责解释。

## 重要 PR

### 已合并至 main

- [#30635 · Keep pending block targets alive until flush or discard](https://github.com/duckdb/duckdb/pull/30635) — HendrikLambert，12 月 22 日 18:20（北京时间）合并。检查点待写分配保留目标对象的所有权，直到正常写出或丢弃，避免清理阶段错误地清空共享待写块；新增重新打开数据库并验证持久化数据的回归测试，恢复此前停用的 DuckLake 加载测试。这是存储正确性修复。
- [#30612 · Scan ART nodes read-only during ART::Vacuum](https://github.com/duckdb/duckdb/pull/30612) — dentiny，12 月 22 日 17:59 合并。遍历默认不标脏节点，确需迁移时才取得可写句柄，减少检查点重写。作者单线程、200 万行唯一字符串索引、局部删除 2% 的实验中新写 CoW 块由 667 降至 21；50% 分散删除对照仍为 96→96 块，收益取决于删除分布。
- [#30541 · Propagate statistics into lambda bodies](https://github.com/duckdb/duckdb/pull/30541) — Automeowton，12 月 22 日 20:20 合并。传播 Lambda 参数及捕获值统计；可证明 ASCII 时，substring 与字符串下标访问避免反复扫描前缀，而仅用于估算或裁剪的统计不改写 Lambda。作者 Relassert 构建、64 MB ASCII 字符串切分为 1,024 段的测试为 4.28→0.05 秒；不是 Unicode 或通用查询提速承诺。[PR CI](https://github.com/duckdb/duckdb/actions/runs/50930924749) 成功。
- [#30539 · Fixes from updating DuckLake to main](https://github.com/duckdb/duckdb/pull/30539) — pdet，12 月 22 日 01:20 合并。修复混合 VARIANT 分区键的 COPY 卡住及输出文件命名冲突、ICU 时区解析，并减少普通读路径无用的路径解析；top-key 过滤对字典条目计算而非逐行重复计算。作者对 20,000 个小 Parquet 文件的 macOS 相对路径 glob 测试耗时 4.4→3.1 秒；不能直接外推到远端存储。
- 其他重要合并：[#29959](https://github.com/duckdb/duckdb/pull/29959)（DinosL）在 search path 变化时重新绑定预编译语句；[#30283](https://github.com/duckdb/duckdb/pull/30283)（carlopi）使空或全 NULL 组的 count_if 返回 0 而非 NULL，属于行为变更；[#30661](https://github.com/duckdb/duckdb/pull/30661)（artjomPlaunov）将同列 AND 过滤扁平化，避免大量条件导致二次方规划开销；[#30657](https://github.com/duckdb/duckdb/pull/30657)（sebastiaan-dev）更新 Quack 固定版本并删除已经在上游合入的六份补丁。上述均为窗口内 main 合并，不等于稳定版发布。

### 新建／实质进展：尚未合并

- [#30684 · Let inserts run alongside vacuuming checkpoints](https://github.com/duckdb/duckdb/pull/30684) — ywelsch，12 月 22 日 16:20 新建，open。新插入追加到 vacuum 所处理范围后的新行组，下一行 ID 不因清理尾部而回退。限内存库或 v2.1.0 存储格式；旧格式、索引重建模式仍持锁，删除和索引扫描也保留排斥。这依赖仍开放的 [#30643](https://github.com/duckdb/duckdb/pull/30643) 来保证语句内多次扫描的 row ID 版本一致，并非事务级物理布局冻结。核查时最新 [CI](https://github.com/duckdb/duckdb/actions/runs/51173022550) 通过，但依赖未合并，联合回归仍待验证。
- [#30704 · Perf/union shared sink state](https://github.com/duckdb/duckdb/pull/30704) — krleonid，12 月 22 日 23:18 新建，open。对同一结束链的部分 UNION ALL 消费者复用局部 sink 状态，减少大量小排序段、哈希分区缓冲区的合并。作者 macOS arm64、14 核 Release、5,000 分支各 1,000 行：ORDER BY 24.5→0.23 秒，单表对照 0.12 秒；仅扫描为 0.86→0.87 秒，两大分支无明确改善。并未降低 pipeline 调度成本；递归 CTE 等不适用。[CI](https://github.com/duckdb/duckdb/actions/runs/51098922736) 成功。
- [#30678 · Keep row groups lazily loaded on cold table scans and index scans](https://github.com/duckdb/duckdb/pull/30678) — dentiny，12 月 22 日 13:29 新建，open。冷表扫描避免预先反序列化全部行组，尚未全部加载时改用加锁领取行组。作者 1,000 行组、500 列单线程 LIMIT 1 从约 28.49 降至 0.44 ms；但[当前 CI](https://github.com/duckdb/duckdb/actions/runs/50981381067) 失败，机器人审查指出测试编译及 Debug 断言问题，并测得 17,000 行组八线程冷全扫约 16% 退化。不能作为已可用的普遍扫描优化。
- [#30702 · Port Vortex's pinned Rust bridge to current DuckDB APIs](https://github.com/duckdb/duckdb/pull/30702) — smvv，12 月 22 日 21:55 新建，open。不升级固定 Vortex/Rust 依赖，适配现有桥接接口，确保 Rust 数据缓冲区的所有者存活，复制 validity 时保留切片偏移；变更下推前分离共享 bind data。[CI](https://github.com/duckdb/duckdb/actions/runs/51075301336) 成功，仍须合并和发布。
- [#30615 · Push plain LIMIT into table scans as a row-limit hint](https://github.com/duckdb/duckdb/pull/30615) — carlopi，open。窗口内继续收紧 hint 适用条件和多文件打开策略；审查认为此前的过滤和错误处理问题已处理，但带删除过滤的本地多文件扫描可能因串行打开而变慢，远端和湖仓扩展尚无验证。另有 [#30658](https://github.com/duckdb/duckdb/pull/30658)（carlopi，窗口内新建，open）拟减少 table_function_input.hpp 的传递依赖；扩展使用完整输入类型时将需直接包含对应头文件，干净构建耗时尚无明确收益。

## 官方博客

[From Spreadsheets to Decision Intelligence: Building Ziran ADI with DuckDB](https://duckdb.org/2026/12/22/ziran-adi-duckdb)（官网标注 2026-12-22，Marco Zara、Geertjan Wielenga、Tim Cox）。这个仍在 beta 的 Windows 桌面分析产品以 DuckDB 做数据准备和统计预处理，Python 做建模，本地 LM Studio 模型做自然语言解释，生成的 SQL 可查看并导出。创作者称其一个统计筛选流程从数分钟降到数秒；该陈述不是独立对照测试。实践启示是让确定性计算保持可审计，再由模型解释结果。免费 beta 也不代表已经开源或商业收入已得到验证。

## 方向观察（推测）

存储生命周期、行组快照和执行状态复用可见核心团队与社区在同时消减后台维护开销和查询执行中重复工作。特别是并发 vacuum 既依赖一致的行 ID 语义，也需要明确旧格式与更新操作边界；不能只凭提案推断将来的并发能力或发布时间。多分支排序收益与冷全扫退化的对照说明优化收益应按查询形态衡量。

## 覆盖与限制

GitHub 按 UTC 创建、合并、更新时间分别检索获得 39、13、95 条结果（检索时快照，不相加；updated_at 不等于期间全部讨论事件，且之后更新的 PR 可能不在更新时间集合中），筛选重要条目并核对详情和关键审查。[官网博客索引](https://duckdb.org/news/)及[Atom feed](https://duckdb.org/feed.xml)（最新条目 Ziran ADI，日期 12 月 22 日）交叉核查，未发现当日新稳定版发布。性能数据来自 PR 作者或审查者，未独立复测；CI 表示对应提交的工作流状态，不代表稳定版或所有扩展实测均通过。
