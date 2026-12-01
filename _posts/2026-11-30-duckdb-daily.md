---
title: "DuckDB 日报 · 2026-11-30：精确分位数可溢写，哈希聚合继续提速"
date: 2026-11-30 12:00:00 +0800
description: "主线合并精确分位数溢写、普通哈希聚合优化与 LEFT JOIN 基数修正；多匹配 UPDATE 的正确性修复回移至 v2.0 维护分支。"
coverage_date: "2026-11-30"
---

**覆盖窗口：** 北京时间 2026-11-30 00:00 至 2026-12-01 00:00（左闭右开），即 UTC 2026-11-29 16:00 至 2026-11-30 16:00。  
**实际核查：** 2026-12-01 08:55–08:59（北京时间）。

## 今日速览

- 精确 `quantile`、`median` 和 `mad` 的分组聚合状态可走磁盘溢写；普通哈希聚合同时减少探测停顿和合并锁争用。
- LEFT JOIN 基数估算开始把可估计的未匹配左行与匹配对相加，不再只取左输入行数与匹配对估计的较大者。
- 多匹配 `UPDATE … FROM` 的列值与约束校验修复进入 v2.0 维护分支，未核实进入已发布版本。

## 重要 PR

### 聚合与执行

- [#29217：精确分位数、中位数、MAD 可溢写](https://github.com/duckdb/duckdb/pull/29217) · DinosL · **17:12 合入 main**。把窗口专用的排序树和游标移到独立状态，分组聚合状态不再因携带窗口析构器而被挡在溢写路径之外。作者举例，改动前 H2O GroupBy Q06 在 200 MB 及以下会内存不足；这不是所有分位数查询的内存保证。lnkuiper 将该 PR 送入合并队列。
- [#29593：交错普通哈希聚合探测，缩短合并临界区](https://github.com/duckdb/duckdb/pull/29593) · lnkuiper · **21:34 合入 main**。交错独立探测，允许工作线程在全局锁外合并聚合数据，并减少临时分配和计数器争用。作者在 c8g.metal 分开测量：单线程 TPC-H SF100 Q18 探测改动令耗时下降 16.5%；192 线程 SF704 Q11 的并行 Combine 改动令耗时下降约 5%。两个数字不可相加，也不代表 perfect hash 路径。
- [#29446：一个执行器结束整条 pipeline 时，其他执行器也停止](https://github.com/duckdb/duckdb/pull/29446) · DinosL · **17:41 合入 main**。并行流式 LIMIT 达标后，未命中过滤条件的线程不再继续读完整张表；已返回 `BLOCKED` 的取数仍先重试，以保留预读任务的唤醒流程。
- [#29521：Top-N 压缩后释放淘汰行的字符串内存](https://github.com/duckdb/duckdb/pull/29521) · kevintruong · **18:15 合入 main**。只复制胜出行的字符串，释放旧字符串堆。作者的 300 万行单线程 Parquet 用例在 8 GiB 限制下峰值缓冲内存由 635.6 降到 54.7 MiB；在 256 MiB 限制下由 OOM 变为返回预期 101 行。

### 优化器

- [#29584：LEFT JOIN 基数计入未匹配行](https://github.com/duckdb/duckdb/pull/29584) · lnkuiper · **19:56 合入 main**。有连接键成员关系证据时，将匹配对估算与 ANTI 估算相加，用于成本和输出统计；无足够证据时保留原回退。左表 100 行中若一行匹配 100 次、其余 99 行不匹配，结果是 199 行，而不是旧公式的 100 行。另收紧 LIMIT 之后可贡献的连接键数量。
- [#29578：沿 SEMI JOIN 传递保证成立的连接键过滤](https://github.com/duckdb/duckdb/pull/29578) · lnkuiper · **21:56 合入 main**。即使右侧 LIMIT 阻止常规过滤上提，仍可把右侧每个输出键必满足的约束用于左输入；右侧过滤与 LIMIT 保留，也适用于只保留真标记的 MARK JOIN。作者单线程例子中，左侧 90% 为可排除键时 21→16 ms，均匀分布时 22→23 ms。
- [#29577：ART 回表前用存储统计裁掉候选](https://github.com/duckdb/duckdb/pull/29577) · Liuzw1998 · **15:40 新建，open**。例如用 `user_id` 找候选行，再按时间谓词跳过不可能命中的行组和受支持的数值列段。作者测得 2,500 个候选全部保留时约 9.09→9.02 ms，只保留 250 个时约 9.08→1.70 ms。这里减少的是索引回表，不是优化器的行数估算。

### 正确性与维护分支

- [#29506](https://github.com/duckdb/duckdb/pull/29506) / [#29588](https://github.com/duckdb/duckdb/pull/29588) / [#29599](https://github.com/duckdb/duckdb/pull/29599) · DinosL · **17:22、21:12 合入 main，23:32 回移至 v2.0-cyanoptera**。多条来源行命中同一目标时，更新列不应拼出一条不存在的来源记录；也不能让一个合法匹配掩盖另一个违反约束的匹配。索引列更新走删后插路径，补查每个匹配的 NOT NULL 和 CHECK；唯一键、主键、外键仍按实际写入行检查。维护分支合并不是稳定版发布。
- [#29587：修复拆列存储 GEOMETRY 被错误裁剪](https://github.com/duckdb/duckdb/pull/29587) · kevintruong · **19:35 新建，open**。物理列段统计无法回答计算型空间谓词时，改为对逻辑几何值求值；仍保留直接 NULL 判断的裁剪。针对 [#29554](https://github.com/duckdb/duckdb/issues/29554)，作者报告原用例由错计 27,120 行恢复到 150,000 行；未核实完整单测或发布。
- [#29546：窗口函数越过非 NULL 值时返回显式默认值](https://github.com/duckdb/duckdb/pull/29546) · kevintruong · **20:12 合入 main**。修复带二级 ORDER BY 与 IGNORE NULLS 的 LEAD/LAG 越界返回 NULL；不等同于 [#29544](https://github.com/duckdb/duckdb/pull/29544) 另行处理的排序索引问题。

- [#29562：JSON 自动推断可能把采样后的非 NULL 值读成 NULL](https://github.com/duckdb/duckdb/issues/29562) · navran007 · **01:37 新建的问题报告，open**。报告者在 2.0.1 复现：默认采样的 20,480 条记录中该字段均为空，后续字符串无告警地变成 NULL；嵌套字段也受影响。同一用例用 `sample_size=-1` 能读回，仅是该用例的规避方式，尚未核实修复。

### 扩展 API

- [#29523：TPC-DS 迁移到 C++ API](https://github.com/duckdb/duckdb/pull/29523) · Robinho-MR · **22:17 合入 main，Mytherin 送入合并队列**。每张表由一条继承 `CALL dsdgen` 事务的连接填充，通过 [#29501](https://github.com/duckdb/duckdb/pull/29501) 的 `Yield()` 推进并行任务；这不等于开放了任意外部 I/O 完成事件的唤醒接口。
- [#29561：ICU 迁移到 C++ API](https://github.com/duckdb/duckdb/pull/29561) · Robinho-MR · **当日新建，open**。提案为 ICU 补充 V2 标量函数的绑定期替换、单调性与类型转换接口；它展示了迁移仍缺什么，不表示接口已在稳定版可用。

## 官方博客

[官网博客](https://duckdb.org/news/)与 [Atom feed](https://duckdb.org/feed.xml) 均未发现本窗口新文。最近一篇为 Hannes Mühleisen 的 [I Don’t Want a Lesson in Computer Science!](https://duckdb.org/2026/11/25/star-trek-queries-duckdb.html)（11 月 25 日，不计入今天）。核查时 [最新稳定发布](https://github.com/duckdb/duckdb/releases/latest)仍为 2.0.1。

## 方向观察（推测）

今天两条聚合改动针对不同瓶颈：#29217 让原本不能溢写的分组聚合避开部分内存上限，#29593 降低内存内哈希探测和并行合并的成本。lnkuiper 的 [#29605](https://github.com/duckdb/duckdb/pull/29605) 还提议按成本增加聚合分区；作者的 192 线程 Q11 快约 8%，但 CPU 时间增加约 13%，热态 RSS 从 9.23 增至 11.32 GiB，96 线程未获益。更值得跟踪的是按负载选择并行度和内存开销的策略，而不是把单个高线程结果当作普遍提速或官方路线图。

## 覆盖与限制

GitHub 时间窗查询返回 38 个新建、34 个合并、74 个最近更新时间落在窗口内的 PR，三组有重叠。后续活动可能覆盖 `updated_at`；关键事件以原 PR 时间线及 API 时间戳为准。仅择要收录，未独立复跑作者性能或正确性用例；另列一条直接影响导入结果的问题报告，不计入 PR 数量。正文时间均为北京时间，合入 main 或维护分支不代表已进入稳定发布。
