---
title: "DuckDB 周报 · 2026-12-07 至 2026-12-13：扫描更早过滤，扩展接口继续收敛"
date: 2026-12-13 12:00:00 +0800
description: "原生扫描把过滤推进到行组和列解码前，连接过滤进入 CTE，CSV 读取和大型分区 COPY 改善；V2 C API 接入虚拟目录和文件系统。"
coverage_date: "2026-12-13"
permalink: /weekly/2026/12/13/
---

**覆盖窗口：** 北京时间 12 月 7 日 00:00（含）至 12 月 14 日 00:00（不含），即 UTC 12 月 6 日 16:00 至 12 月 13 日 16:00。实际核查：北京时间 12 月 14 日 08:59–09:01。

## 本周最值得看

1. **原生扫描开始先证明“哪些数据不用读”。** 从跨列条件、只读过滤列，再到组合键 Bloom 跳过整个行组，几项变更已经合入主线。
2. **读写两端都在减少额外工作。** Parquet 及时释放解码页，部分压缩 CSV 可分块并行，超多分区的 COPY 不再在收尾反复遍历全部分区。
3. **扩展接口正在补齐，不能把提案当成现成能力。** V2 C API 的虚拟目录和文件系统已合入；自定义索引及近邻连接的专用计划仍在评审。

## 查询执行：先过滤，再读取宽列

- **原生扫描的一组主线变更（@lnkuiper）：** [#30036](https://github.com/duckdb/duckdb/pull/30036) 让接受下推的原生 reader 直接执行 `a < b` 等跨列表达式；[#30136](https://github.com/duckdb/duckdb/pull/30136) 先读谓词输入，再把幸存的物理行位置交给其余列解码器，作者小例中解码器请求的 payload 行数从 399 降至 133；[#30201](https://github.com/duckdb/duckdb/pull/30201) 把可用行组统计扩展到跨列条件中的 NULL 等判断。不能据此推断 Parquet reader 也支持同一类跨列下推。
- **组合运行时过滤（@lnkuiper，已合入）：** [#30163](https://github.com/duckdb/duckdb/pull/30163) 让原生扫描按整个等值连接键组合做 Bloom 判断，[#30206](https://github.com/duckdb/duckdb/pull/30206) 再用小整数范围枚举来跳过全不匹配的行组。作者 Graviton 相关键对照读 128/256 个行组，5.80 → 5.13 ms；全匹配仍读 256/256，4.79 → 4.99 ms，说明探测也有成本。
- **共享及递归 CTE（@lnkuiper，已合入）：** [#30143](https://github.com/duckdb/duckdb/pull/30143) 在所有消费者都可用时把连接过滤推入物化生产者；[#30144](https://github.com/duckdb/duckdb/pull/30144) 对递归中未改变的键，可过滤种子来避免生成整支后代，受调度依赖安全检查约束。前者作者的 TPC-H SF704 Q20 特定用例中，共享 CTE 从约 612 万行减到 24.6 万行。
- **正确性底线（@lnkuiper，已合入）：** [#30113](https://github.com/duckdb/duckdb/pull/30113) 修复原生扫描继续读取时覆盖被旧字典向量共享的 MVCC 可见性选择。回归保留上一批，再读下一批，核对上一批的行未发生变化。

## 文件、内存与互操作

- **Parquet 读端：** [#29929](https://github.com/duckdb/duckdb/pull/29929)（@anhphanmd，已合入）在行组完成时释放不再用的 reader 和末页缓冲，避免 read-ahead 池保留解压页。作者的具体 HTTP 样例峰值从 2.0–2.8 GiB 降到约 1.2 GiB。
- **Parquet 写端兼容性：** [#30106](https://github.com/duckdb/duckdb/pull/30106)（@h4nsmuller，已合入）按 INT32 物理位宽写 `DELTA_BINARY_PACKED` 首值与差值，针对越过有符号范围时其他 Arrow 实现拒读的问题。跨引擎验证应核对实际编码和值，而不是只让 DuckDB 回读。
- **压缩 CSV 和分区写出：** [#29930](https://github.com/duckdb/duckdb/pull/29930)（@Robinho-MR，已合入）让 BGZF 和带内容大小的多帧 zstd 按块并行；作者 8 线程 BGZF 样例 3.74 → 0.91 s，单帧不是同一收益场景。[#29896](https://github.com/duckdb/duckdb/pull/29896)（@Richard-Durkee，已合入）消除延迟分区收尾阶段的二次遍历，作者 100 万行／5 万分区样例约 65 → 18–20 s。
- **聚合内存：** [#30038](https://github.com/duckdb/duckdb/pull/30038)（@lnkuiper，已合入）让一个分支提前 Combine 后，其他分支仍能扩大 radix 分区或进入外部聚合，最终在预算约束下对齐分区，避免过早冻结策略。

- **查询结束后的资源释放：** [#29910](https://github.com/duckdb/duckdb/pull/29910)（@DinosL）让保留执行计划的预处理语句在运行结束后放掉上一轮算子状态；[#29975](https://github.com/duckdb/duckdb/pull/29975)（@Robinho-MR）随后保证先清理仍引用这些状态的 pipeline，再销毁算子状态。两者均合入，说明释放多少和何时释放同样重要。

## 扩展接口与仍在评审的路线

- **远程目录：** [#30082](https://github.com/duckdb/duckdb/pull/30082)（@Robinho-MR，@Mytherin 合并，已进 main）改由绑定器用自身的名称解析决定能否把整条 SQL 发往远程目录，不再由未绑定语法树上的独立预遍历判断。这是整条语句下推，不是跨 worker 执行的新承诺。
- **V2 C API：** [#30006 虚拟目录](https://github.com/duckdb/duckdb/pull/30006) 和 [#30029 虚拟文件系统](https://github.com/duckdb/duckdb/pull/30029)（@Robinho-MR）及 [#30104 ADBC 改用 V2 C API](https://github.com/duckdb/duckdb/pull/30104)（@h4nsmuller）均已合入。相比之下，[#30182 自定义索引](https://github.com/duckdb/duckdb/pull/30182)（@Maxxen）仍开放，初版是非持久化索引；[#30235 近邻逻辑连接](https://github.com/duckdb/duckdb/pull/30235)（@Automeowton）也是提案，核心回退仍为精确 top-k 计算，不等于默认走 HNSW。
- **接下来值得观察：** [#30173 小右表 ASOF](https://github.com/duckdb/duckdb/pull/30173)（@mrouvroy-floe）按运行时规模和内存尝试探测、失败才回退排序；[#30160 Parquet 不同值统计](https://github.com/duckdb/duckdb/pull/30160)（@kevintruong）把每组不同值数转换为连接成本的证据，不把分组未去重的总数当精确全文件值；[#30254 外连接 Top-N 下推](https://github.com/duckdb/duckdb/pull/30254)（@itsKarad）只减保留侧候选，保留连接后 Top-N。三者仍开放。

## 官方文章与发布

- **12 月 8 日**：[第三方扩展仓库](https://duckdb.org/2026/12/08/create-extension-repository)。介绍按主机名注册并验证签名的分发方式；适合自行托管扩展，但签名不替代二进制兼容验证。
- **12 月 9 日**：[用 jOOQ 与 DuckDB 构造动态分析查询](https://duckdb.org/2026/12/09/jooq-duckdb-dynamic-analytical-queries)。Java 侧用类型安全的表达式拼装维度和过滤，再通过 JDBC 交给 DuckDB 执行。
- [DuckDB 官方 GitHub 发布记录](https://github.com/duckdb/duckdb/releases/latest)核查时仍以 **v2.0.1** 为最新稳定版。上述主线合并不等于已随该版发布。

## 方向观察（推测）与覆盖限制

本周最清楚的主线是**先证明哪些行、列或分支无用，再花解码、连接或聚合成本**。组合 Bloom 的全匹配对照、CTE 推送依赖以及外连接 Top-N 的保留侧限制，都说明不是把下推开得越广越好。虚拟目录、VFS 与 ADBC 的进展也支持扩展边界逐渐清晰这一推断，但开放的自定义索引提案不能视为正式路线图。

对照 12 月 7–13 日日报与官网博客、Atom 和发布记录；主仓库公开检索分批筛查 290 个新建与 170 个合并 PR（可能重叠），按技术主题择要；搜索更新时间不是全量讨论时间线。性能数字取自各 PR 作者的具体测量，未独立复跑。
