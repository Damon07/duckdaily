---
title: "DuckDB 周报 · 2026-11-23 至 2026-11-29：扩展接口外移，连接规划与扫描减负"
date: 2026-11-29 12:00:00 +0800
description: "共享事务、扩展扫描任务与文件系统上下文合入主干；连接排序和原生扫描减少重复工作，同时跟进 2.0.x 正确性报告。"
coverage_date: "2026-11-29"
permalink: /weekly/2026/11/29/
---

覆盖窗口：北京时间 2026-11-23 00:00 至 2026-11-30 00:00，左闭右开；对应 UTC 11-22 16:00 至 11-29 16:00。实际核查：北京时间 2026-11-30 09:00 起。

## 本周速览

1. **扩展能做更多，但真正的外部异步 I/O 仍未打通。** 共享事务、连接生命周期回调、任务驱动的数据源和 Parquet 逐文件行过滤陆续进入主干。
2. **优化工作同时减少规划与执行的重复开销。** LinDP 扩展连接树搜索，估算与上界分开传递，原生扫描改用原子领取行组；这三项分别改变枚举、统计与调度，不应混为一谈。
3. **优先关注 2.0.x 的静默错结果。** 有 Parquet 字典过滤、外连接与原生空间列的报告，不能把开放修复或主干合并当成稳定版可用。

## 扩展：从调用内部实现到有边界的接口

- **同一事务内执行。** [#29429](https://github.com/duckdb/duckdb/pull/29429)、[#29485](https://github.com/duckdb/duckdb/pull/29485)、[#29499](https://github.com/duckdb/duckdb/pull/29499)（@Robinho-MR，本周均**合入 main**）让扩展回调创建继承调用者事务的连接，看到同一事务的未提交写入，并复制创建时的搜索路径。配套的 [#29417](https://github.com/duckdb/duckdb/pull/29417)（同作者，**合入 main**）把已有查询、事务、分析等生命周期回调接到 C API V2，不是新增事务机制。
- **产出数据与让出执行分开。** [#29493](https://github.com/duckdb/duckdb/pull/29493)（@Robinho-MR，**合入 main**）让同步 table in-out 从一个输入批次产出多个批次；[#29501](https://github.com/duckdb/duckdb/pull/29501)（同作者，@Mytherin 加入合并队列，**合入 main**）是另一条不稳定接口：数据源可用空批次等待至少一个 DuckDB 调度任务，同步模式内联执行。开放的 [TPC-DS 移植 #29523](https://github.com/duckdb/duckdb/pull/29523) 已用 `Yield()` 分阶段生成数据；这不是任意外部完成事件唤醒，也不是异步 table in-out。
- **扫描与文件系统的接口收敛。** [#29441](https://github.com/duckdb/duckdb/pull/29441)（@Robinho-MR，@Mytherin 加入合并队列，**合入 main**）允许可信文件列表用只读查询返回每个 Parquet 文件的行范围或位图，可供删除位置过滤使用，但不表示 DuckLake 已迁移。其文件系统线 [#29423](https://github.com/duckdb/duckdb/pull/29423) → [#29503](https://github.com/duckdb/duckdb/pull/29503)（同作者，**均合入 main**）把底层文件系统调用改为显式上下文；位置读仍为同步，不等于 io_uring。
- **测试基础设施。** [#28403](https://github.com/duckdb/duckdb/pull/28403) 与 [#29497](https://github.com/duckdb/duckdb/pull/29497)（@smvv，**合入 main**）分别支持复用匹配的测试运行器和在 CI 预检完整扩展补丁栈。[@carlopi 的 #29519](https://github.com/duckdb/duckdb/pull/29519) 仍**开放**，解决重叠测试根引发重复 ID、尚未运行便失败的问题。

## 优化：不同层次分别消掉重复工作

- **连接枚举、估算各自前进。** [#29355](https://github.com/duckdb/duckdb/pull/29355) 和 [#29366](https://github.com/duckdb/duckdb/pull/29366)（@lnkuiper，**合入 main**）把线性化动态规划用于近似连接排序，并扩展到合格的非内连接和多关系谓词；仍不是穷举。其 [#29413](https://github.com/duckdb/duckdb/pull/29413) 将估算值与独立上界分开保存；[#29483](https://github.com/duckdb/duckdb/pull/29483) 减少同一估算范围内重复准备等值域，二者也**合入 main**。后者在作者的 4,096 输入合成用例中把 PREPARE 从 69.70 降到 2.73 秒（每组两次，ARM 断言构建）；64 输入为 18.08→16.54 ms，不是执行阶段或普遍收益。
- **执行端减少扫描协调开销。** [#29479](https://github.com/duckdb/duckdb/pull/29479)（@lnkuiper，**合入 main**）用原子索引领取行组，保留原线程估算及正常 zonemap 裁剪；有序扫描、显式分区等仍走加锁路径。它与 [#29329](https://github.com/duckdb/duckdb/pull/29329)（@dentiny，**关闭未合并**）提出的用过滤后行组数限制线程不同。另有 [#29326](https://github.com/duckdb/duckdb/pull/29326)（@dentiny，**开放**）关注删除后规划阶段数可见行的开销：Mark [要求调整设计](https://github.com/duckdb/duckdb/pull/29326#pullrequestreview-6057546540)，问能否让扫描的基数接口消化已知过滤，而不是把所有行组交给优化器再剔除；这是评审意见，未成为新接口。
- **保留向量表示，避免展开再算。** [#29075](https://github.com/duckdb/duckdb/pull/29075)（@lnkuiper，**合入 main**）让合格的原生 RLE 扫描复用字典，不是所有过滤路径都返回字典。Peter Boncz 的 [位解包 #29515](https://github.com/duckdb/duckdb/pull/29515)、[扫描切片 #29516](https://github.com/duckdb/duckdb/pull/29516)、[连续算术 #29517](https://github.com/duckdb/duckdb/pull/29517) 则是 Mark [建议拆分](https://github.com/duckdb/duckdb/pull/23313)后的**开放**系列；作者 M1 单线程同一条保留 98% 行的 SUM，main、无切片组合、全组合分别为 0.458、0.425、0.367 秒。它没有验证分组哈希或 x86 的同等收益。

## 存储、读取与正确性

- **Parquet 有明确的主干进展。** [#29188](https://github.com/duckdb/duckdb/pull/29188)（@dentiny，**合入 main**）给页索引传入函数统计所需的上下文，在已有 [#23264](https://github.com/duckdb/duckdb/pull/23264) 行组裁剪基础上把合格表达式的裁剪推进到页级；没有据此确认页跳过指标或正式发行版。[@carlopi 的 #29484](https://github.com/duckdb/duckdb/pull/29484) **合入 main**，修复加密 Bloom filter 与数据页的认证模块处理；对应 [写端 #29533](https://github.com/duckdb/duckdb/pull/29533) 仍**开放**，加密页索引不在范围内。
- **已合主干的错行修复有不同触发条件。** [#29207](https://github.com/duckdb/duckdb/pull/29207)（@kevintruong）修复 Parquet 嵌套字段下推映射；[#29194](https://github.com/duckdb/duckdb/pull/29194)（@dentiny）让原生扫描跳过全 NULL STRUCT 批次时也推进子列；[#29133](https://github.com/duckdb/duckdb/pull/29133)（@kryonix）修复预开多个 reader 后跳过文件可能漏扫。回归不仅要核对行数，还要核对具体值。
- **稳定线需单独判断。** [#29424](https://github.com/duckdb/duckdb/pull/29424)（@DinosL）已合入 **v2.0-cyanoptera**，回补对小型运行时过滤生产者的调度；未确认收入已发布二进制。[#29527](https://github.com/duckdb/duckdb/issues/29527)（Afonso Lima）报告 2.0.1 在字典编码 Parquet 谓词下推下可能错计数，[修复 #29540](https://github.com/duckdb/duckdb/pull/29540)（@carlopi）仍**开放**。[#29463](https://github.com/duckdb/duckdb/pull/29463)（@saeedzareian）则是 2.0.1 LEFT JOIN 空侧导致 SUM 错算的**开放回补**。另一个 [#29554](https://github.com/duckdb/duckdb/issues/29554) 提出 2.0.0 原生空间列（持久化、拆分存储、带 CRS）过滤漏行，存储和谓词路径不同，没有证据表明它们同源。
- **仍待验证的恢复与远程读取。** [#29393](https://github.com/duckdb/duckdb/pull/29393) 和 [#29518](https://github.com/duckdb/duckdb/pull/29518)（@carlopi，**开放**）已将活动 checkpoint 元数据块的崩溃保护与稀疏块空间回收分开。[#29459](https://github.com/duckdb/duckdb/pull/29459)（@kevintruong，**开放**）针对禁用缓存下显式 EXACT 的全扫拆读，[#29261](https://github.com/duckdb/duckdb/pull/29261)（@SrikanthKandula，**开放**）讨论很小的远程 Parquet 文件何时适合整读；请求减少既不必然减少字节，也不必然降低耗时。

## 官方博客与发布

- **11 月 24 日**：[SproutMe 集成测试案例](https://duckdb.org/2026/11/24/sproutme-faster-pipeline-testing.html)用 DuckDB 在 CI 跑 dbt 集成测试，生产仍用 BigQuery；88 次 CI/CD 运行的中位数从 639 秒降至 45.6 秒，是具体工作流收益，不是数据库横评。
- **11 月 25 日**：[I Don’t Want a Lesson in Computer Science!](https://duckdb.org/2026/11/25/star-trek-queries-duckdb.html)，Hannes Mühleisen 用《星际迷航》场景演示用 SQL 探索数据，适合作为交互分析示例，不是功能发布。
- [官网索引](https://duckdb.org/news/)、[Atom](https://duckdb.org/feed.xml)和 [官方 Release 列表](https://github.com/duckdb/duckdb/releases) 显示本周两篇新博客，未见新的 DuckDB 稳定发行；[2.0.1 LTS](https://github.com/duckdb/duckdb/releases/tag/v2.0.1) 是本周之前的发布。

## 方向观察（推测）

近一周最清晰的两条线是：让扩展使用显式事务、生命周期和调度接口，以及让过滤、统计和执行尽量复用已经取得的信息。Mark 合并了任务与文件行过滤构件，但对额外遍历和优化器直接处理分区提出质疑，这更像是要求把工作放在合适的层，而不是一概增加优化规则。任务式等待和 SIMD 提案仍各有边界，不能据此推定官方路线图或发行日期。

## 覆盖与限制

以仓库 11 月 23–28 日六篇日报为线索，回查选入条目的公开 PR、报告、评审及事件时间；核查时 29 日日报尚未在仓库出现，因此用该日 GitHub 搜索与公开 issue 补查。搜索和日报均为筛选线索，不是全部讨论的归档。性能数字取自注明的用例，报告中的回归未独立重跑。所有未注明维护分支的合并均为主干，不能等同稳定版已发布。
