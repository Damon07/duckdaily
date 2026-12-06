---
title: "DuckDB 日报 · 2026-12-05：连接估算分层、HTTP 重试边界与正确性修复"
date: 2026-12-05 12:00:00 +0800
description: "连接节点和连接后过滤分别估算；HTTP 层区分可重试的请求失败与传播的异常。另有一批正确性修复及新的 Parquet 写出顺序报告。"
coverage_date: "2026-12-05"
---

覆盖窗口：北京时间 2026-12-05 00:00 至 2026-12-06 00:00（左闭右开，对应 UTC 12 月 4 日 16:00 至 12 月 5 日 16:00）。核查时间：北京时间 2026-12-06 09:01。

## 今日速览

- **连接与过滤分开估算。** [#29845](https://github.com/duckdb/duckdb/pull/29845) 已合入 main。连接节点显示连接后过滤尚未执行时的估算，过滤节点再显示应用谓词后的结果；连接枚举仍保留完整谓词条件下的估算。
- **HTTP 重试按失败类型处理。** [#29759](https://github.com/duckdb/duckdb/pull/29759) 已合入 main。传输失败以带类别的请求错误返回，仍可按策略重试；抛出的异常不再由核心 HTTP 层转成响应后重试。
- **集中补上结果正确性回归。** [#29769](https://github.com/duckdb/duckdb/pull/29769) 已合入 main，覆盖 ASOF 外连接漏行、IEJoin 残余谓词、宽数值窗口求和等边界。

## 重要 PR 与问题

| 变化 | 作者、状态 | 变更与意义 |
|---|---|---|
| [#29845：在连接后过滤之前估算连接输出](https://github.com/duckdb/duckdb/pull/29845) | @lnkuiper · **已合并 main**，12 月 5 日 02:16 | 按已执行的谓词标注各阶段的基数，选择计划时沿用完整条件下的估算。适合用来定位哪一级缩减了中间结果；不是运行期计数，也不是一次扫描下推。 |
| [#29759：分离 HTTP 请求错误与异常](https://github.com/duckdb/duckdb/pull/29759) | @HendrikLambert · **已合并 main**，00:08 | 已收到 HTTP 200、但响应体传输失败，仍可作为失败的请求进入重试判断。抛出的异常保留类型和信息，直接传播；AWS SDK 凭据获取回路仍有自己的重试语义，不能一概说所有上层异常都不重试。 |
| [#29769：扩展测试发现的一批错误结果和内部错误](https://github.com/duckdb/duckdb/pull/29769) | @h4nsmuller · **已合并 main**，01:13 | 修复包括 ASOF RIGHT/FULL 在没有左行的分区漏结果、SEMI/ANTI IEJoin 在附加比较和残余谓词同时存在时漏行或增行，以及 BIGNUM/宽 DECIMAL 窗口求和合并部分和时丢进位。 |
| [#29862：EXECUTE 时重新绑定不支持语句缓存的 COPY FROM](https://github.com/duckdb/duckdb/pull/29862) | @DinosL · **提案，未合并**，当日新建 | 文件在 PREPARE 后被覆盖，旧绑定数据可能让 EXECUTE 仍读到旧内容。提案复用现有的语句缓存能力检查，不是无条件禁用所有 COPY 的缓存。 |
| [#29871：并行读取多个 read_blob/read_text 文件](https://github.com/duckdb/duckdb/pull/29871) | @carlopi · **提案，未合并**，当日新建 | 跨文件并行、保留文件列表顺序，不是在单个文件内并行。作者在 1,000 个 1 MB 对象、约 50 ms RTT 的 S3 场景报告约 105 秒降至 13.6 秒（8 线程）或 3.7 秒（32 线程），未独立复测。 |
| [#29868：修复嵌套 FILTER 的 COLUMNS(*) 展开顺序](https://github.com/duckdb/duckdb/pull/29868) | @acorndb · **提案，未合并**，当日新建 | 对应 [#29864](https://github.com/duckdb/duckdb/issues/29864)：先递归处理内层聚合，再展开外层窗口的 FILTER，避免外层把内层谓词按列重复展开。 |
| [#29865：无更新时跳过 ColumnData 读路径上的更新锁](https://github.com/duckdb/duckdb/pull/29865) | @dentiny · **提案，未合并**，当日新建 | 作者的未更新、内存宽表上，8 连接点查吞吐约增 8.9%；同一测试的单连接宽表约增 0.5%。收益不是所有点查都能得到。 |
| [#29861：MERGE 多重匹配行为变化](https://github.com/duckdb/duckdb/issues/29861) | **问题报告，无已验证修复**，当日新建 | 报告者看到：多条源记录匹配同一目标时，2.0.0 在复现中报错，2.0.1 却成功。这与匹配行内部的更新值是否来自同一源行不同；应用若依赖显式报错，应检查源端匹配唯一性。 |
| [#29869：排序 COPY 后 Parquet 物理行序异常](https://github.com/duckdb/duckdb/issues/29869) | Yang He · **问题报告，无已验证修复**，当日新建 | 2.0.1 单线程、近乎有序的 1,200 万行复现中，357 行有序段出现在文件末尾，行数没变，直接取数和 CTAS 对照未出现同样问题。一个下降边界不等于只错一行；实际 COPY 执行路径未确认。 |

以上 main 合并不等于进入稳定版。

## 官方博客

核对 [DuckDB 官方博客](https://duckdb.org/news/)、[Atom 订阅源](https://duckdb.org/feed.xml) 和 [GitHub Releases](https://github.com/duckdb/duckdb/releases/latest)：窗口内未见新官方博文，核查时最新稳定版仍为 **v2.0.1**。

## 方向观察（推测）

[#29845](https://github.com/duckdb/duckdb/pull/29845) 把「枚举时评估候选计划」与「解释所选计划某一级的输出」分开：前者可以使用完整条件，后者应只用该阶段已经执行的条件。与 [#29848](https://github.com/duckdb/duckdb/pull/29848) 尚未合并的多列谓词扫描下推提案对照，实测时最好分别看扫描读取量、连接输出、过滤后行数，而不是仅比较 EXPLAIN 某一行。两者不代表未来会采用某一种扫描估算接口。

## 覆盖与限制

按 GitHub 公开索引筛查到 10 条新建 PR、3 条合并 PR，另对 42 条最近更新时间落在窗口内的 PR 做标题和候选筛查，并查看当日新建 issue。更新索引记录的是最近一次变动，不能穷举发生在窗口内、之后又被更新的每条评论。问题报告和性能数字来自上游复现或作者测试，未独立复跑。
