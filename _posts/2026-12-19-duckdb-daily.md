---
title: "DuckDB 日报 · 2026-12-19：过滤后基数、COPY 清理与位打包写入"
date: 2026-12-19 12:00:00 +0800
description: "表函数提议向连接规划器报告过滤后行数；COPY 清理和 ART checkpoint 并发有新提案，位打包分析尝试减少逐值计算。"
coverage_date: "2026-12-19"
---

覆盖窗口：北京时间 2026-12-19 00:00 至 12-20 00:00（左闭右开），即 UTC 12-18 16:00 至 12-19 16:00。实际核查：北京时间 2026-12-20 09:03 起。

## 今日速览

- [#30559](https://github.com/duckdb/duckdb/pull/30559) 提议把表函数已下推过滤后的行数单独交给连接规划器；扩展接口兼容性和实际接入测试仍有待解决。
- [#30584](https://github.com/duckdb/duckdb/pull/30584) 提议让 COPY 后台任务先完成资源清理、再报告结束，避免失败任务干扰后续导出。
- [#30592](https://github.com/duckdb/duckdb/pull/30592) 在位打包的分析阶段跳过不影响大小估计的逐值减法；作者在强制压缩的 Apple M1 单线程实验中报告部分写入场景更快。

## 重要 PR

### 查询规划与正确性

- [#30559：表函数提供过滤后基数](https://github.com/duckdb/duckdb/pull/30559)（myrrc，01:16 新建，开放）。区分原始行数与读源已吸收谓词后的估计及上界，给连接规划器使用，不把过滤后行数误作连接选择率的基数。[当日机器人评审](https://github.com/duckdb/duckdb/pull/30559#pullrequestreview-6418802529)指出，目前没有内置读源填写这些字段，新回调签名也影响现有扩展源码；尚不是 Parquet 或 Vortex 已接入的优化。
- [#30558：带过滤的 shredded VARIANT 保留字段投影下推](https://github.com/duckdb/duckdb/pull/30558)（tech-aakash，00:51 新建，开放）。示例只读取输出字段和带转换的过滤字段，不再要求 Parquet 读完整 VARIANT 列；保留转换位置和组合谓词的求值顺序。
- [#30586：易变聚合参数阻止 HAVING 下推](https://github.com/duckdb/duckdb/pull/30586) 与 [#30587：可能抛错的表达式不从 OR 分支提到连接前](https://github.com/duckdb/duckdb/pull/30587)（tang-ontheway，当日新建，均开放）。两者约束不同改写，分别避免改变序列调用次数和在本不会参与连接的行上提前触发转换错误。

### 写入、并发与压缩

- [#30584：COPY 任务释放资源后再算完成](https://github.com/duckdb/duckdb/pull/30584)（Robinho-MR，17:32 新建，开放）。失败任务延后释放 writer 可能影响同路径后续输出；提案移动资源释放时点。另一个 [#30506](https://github.com/duckdb/duckdb/pull/30506)（Tishj，开放）处理的是语句失败后的文件归属，[当日评审](https://github.com/duckdb/duckdb/pull/30506#pullrequestreview-6415019208)仍指出成功提交后的 profiling 或 checkpoint 错误可能导致误清理，两者不是同一个修复。
- [#30566：原子化连接过滤器的发布标志](https://github.com/duckdb/duckdb/pull/30566)（Robinho-MR，07:51 新建，开放）。针对 TSan 报告的构建端发布、扫描端读取竞争，改用 release/acquire 传递可见性，不改变过滤条件。
- [#30579：缩短 ART checkpoint 对索引读者的阻塞](https://github.com/duckdb/duckdb/pull/30579)（dentiny，15:36 新建，开放）。提案对延后发布的索引 checkpoint 以共享锁执行写盘阶段，并跳过无变更 ART 的影子副本构造；不是取消发布阶段需要的互斥。
- [#30592：位打包只在实际编码时减去帧基准](https://github.com/duckdb/duckdb/pull/30592)（leviathan0992，22:24 新建，开放）。FOR/DELTA_FOR 分析只需位宽和行数，把逐值减法留到写出阶段，作者称压缩选择和磁盘格式不变。M1 单线程、强制位打包的建表并 checkpoint 实验中，`HUGEINT` FOR 为 264.5 → 243.0 毫秒；另有三组未见统计显著变化，不宜外推到普通写入。

## 官方博客

[工程博客](https://duckdb.org/news/)和[官方订阅源](https://duckdb.org/feed.xml)均未见 12 月 19 日新文章；最新仍是 12 月 16 日的 [dux 本地图形界面预览](https://duckdb.org/2026/12/16/dux-preview)。

## 方向观察（推测）

#30559 的边界是“已在读源执行什么”，#30558 的边界是“读源需要哪些字段”。把这些信息准确传过扫描接口，可能同时改善连接选择和读取量；但前者还没有内置读源接入证据，后者针对具体 VARIANT 谓词形状，不能当作整体执行路线图。

## 覆盖与限制

按 GitHub 的创建和合并时间检索，本窗口返回 21 个新建、未检出合并 PR；另按八小时分段查更新，并核对正文所列 PR 的创建或评审时间。更新搜索看的是当前最后更新时间，之后再次更新的旧 PR 可能不在结果中。所列 PR 均仍开放；实验数字来自原 PR，未独立复测。
