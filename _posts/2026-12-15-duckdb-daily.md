---
title: "DuckDB 日报 · 2026-12-15：Parquet 跨列过滤合并，ART 尝试超内存运行"
date: 2026-12-15 12:00:00 +0800
description: "Parquet 与原生扫描先做跨列过滤，字典单值输出和 CSV/JSON 并行压缩写入主线。另有 ART 内存管理提案和 AccessMRF 浏览器分析案例。"
coverage_date: "2026-12-15"
---

覆盖窗口：北京时间 2026-12-15 00:00 至 2026-12-16 00:00（左闭右开；UTC 12-14 16:00 至 12-15 16:00）。核查时间：北京时间 2026-12-16 09:00 左右。

## 今日速览

- 原生扫描与 Parquet 都合并跨列过滤优化：尽早知道哪些行不匹配，就能少读或少处理其他列。
- 主线合入字典单值常量输出、CSV/JSON 并行压缩写出，并缩短带过滤的统计聚合规划路径。
- ART 超内存运行和复合索引扫描仍是提案；官网发布了在浏览器里查询约 10 TB 数据的案例。

## 重要 PR

- **[#30369 Parquet 跨列过滤](https://github.com/duckdb/duckdb/pull/30369) 与 [#30332 原生扫描跨列过滤顺序](https://github.com/duckdb/duckdb/pull/30332) · lnkuiper · 窗口内均合并至 main。** Parquet 普通扫描可先读取比较所需的列并求值，再处理其余列；作者的四行组样例在过滤优先预取时，对两个被排除的载荷列块各读 **0 字节**，强制整组预取时各读 **794,653 字节**。原生扫描则在输入已就绪且重排安全时，把便宜的跨列比较放在更贵的列过滤前；作者 1/32 通过率样例 **57.22→18.80 ms**，全通过几乎不变。这是两个不同的实验。
- **[#30361 单值字典过滤返回常量](https://github.com/duckdb/duckdb/pull/30361) · lnkuiper · 窗口内合并至 main。** Parquet 和原生 DICT_FSST 的纯字典谓词只命中一个非 NULL 值时，存活行共享常量向量；NULL 和多值命中不走这条路径。评测聚合时要区分常量快路和字典缓存。
- **[#30359 CSV/JSON 并行分帧压缩](https://github.com/duckdb/duckdb/pull/30359) · Robinho-MR · 窗口内合并至 main。** 把写出拆成可并行压缩的帧并顺序落盘，读回也能并行。作者约 500 MB、8 线程样例的 `json.gz` 写出 **10.7→3.55 秒**；单线程 `json.zst` 则 **3.6→6.1 秒**，收益不是无条件的。
- **[#30031 缩小统计聚合的待写入检查](https://github.com/duckdb/duckdb/pull/30031) · gishor · 窗口内合并至 main。** 规划符合条件的过滤聚合时，先用统计信息排除行组，再检查留下的行组是否有待写入。作者同一组 1,000 次查询的第二轮耗时 **3.411→1.060 秒**，不是一般扫描的基数估计改动。
- **[#30266 缩短 checkpoint 提交的事务锁持有时间](https://github.com/duckdb/duckdb/pull/30266) · dentiny · 窗口内合并至 main。** 自动 checkpoint 跳过 WAL 写入时，合入事务局部数据和维护索引也移到全局事务锁之外，降低大提交阻塞无关查询的风险。
- **[#30252 精简 ART 行 ID 整理](https://github.com/duckdb/duckdb/pull/30252) · dentiny · 窗口内合并至 main。** 在已证明无需排序去重的路径跳过整理，批量等值探测仍保留必要去重，并加快稀疏叶节点位图扫描。作者的稀疏叶等值用例 **87.3→36.0 µs/次**，不能把全部收益归给省排序。
- **[#30405 ART 索引缓冲可淘汰](https://github.com/duckdb/duckdb/pull/30405) · artjomPlaunov · 窗口内新建，核查时 open。** 内存吃紧时释放空闲索引块的固定引用，允许暂存到磁盘，目标是让超内存索引不直接因内存不足失败。另一条 [#30399](https://github.com/duckdb/duckdb/pull/30399)（dentiny，open）提议用复合 ART 执行等值、IN、前缀和前缀加范围扫描；作者在磁盘版 TPC-C 报告 **1.52–1.86×** 吞吐，自动评审仍指出 TYPE 键的 IN 回归。
- **[#29515 替换位解包内核](https://github.com/duckdb/duckdb/pull/29515) · peterboncz · 窗口内合并至 main。** 改用面向编译器自动向量化的解包实现；窄编码向量和后续算子的改动不在本次合并范围。

## 官方博客

**[在浏览器中查询医疗价格数据](https://duckdb.org/2026/12/15/accessmrf-browser-healthcare-prices)**（2026-12-15）。AccessMRF 每日构建一个 Frozen DuckLake 目录，覆盖约 15 万个 Parquet 文件、约 10 TB 数据；查询由浏览器里的 DuckDB-Wasm 执行，所需数据经 HTTPS 按需获取，并非把全量数据下载到浏览器（已核对[官网索引](https://duckdb.org/news/)和 [Atom feed](https://duckdb.org/feed.xml)）。这个做法适合公开的只读分析，代价是查询看到的是每日快照。

## 方向观察（推测）

这批 PR 把“先缩小工作范围”推进到了多个层次：预取前先过滤、统计聚合先剪行组、ART 回表前先整理候选。开放的 [#30406](https://github.com/duckdb/duckdb/pull/30406)（lnkuiper）尝试让运行时过滤穿过压缩与解压表达式，[#30412](https://github.com/duckdb/duckdb/pull/30412)（leviathan0992）则尝试让过滤或连接收紧时间类型的 min/max。它们是独立提案，不意味着这些路径已全部打通，也不是路线图。

## 覆盖与限制

GitHub 公开查询返回 36 个新开 PR、37 个合并 PR（含非 main 目标），时间分段检索用于筛选有实质进展的其他 PR；活动类别可重叠，也可能因随后更新而不再落在更新时间查询窗口。性能数字来自作者，未独立复测；合并到 main 不等于稳定版可用。
