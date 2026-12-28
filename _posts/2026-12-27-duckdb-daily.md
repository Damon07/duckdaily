---
title: "DuckDB 日报 · 2026-12-27：纳秒时间边界与谓词剪枝、执行路径优化"
date: 2026-12-27 12:00:00 +0800
description: "纳秒时间戳日期截断及单调函数谓词改写继续修正；空连接、字典向量、扫描与 WAL 路径迎来新的优化及评审进展。"
coverage_date: "2026-12-27"
---

覆盖窗口：北京时间 2026-12-27 00:00 至 12-28 00:00（左闭右开），即 UTC 12-26 16:00 至 12-27 16:00。实际核查时间：北京时间 12-28 08:58。

## 今日速览

- **时序正确性**：#30928 处理纳秒时间戳在日期边界的舍入；#30124、#30131 扩大单调函数谓词改写并明确可抛异常、NULL 语义。
- **查询执行**：#30922 提前跳过空 cross product 的探测端，#30938 处理 positional join 字典向量大小不匹配；后者次日评审发现并发问题。
- **存储路径**：#30853 解决 Parquet 异步队列补充任务失败时遗漏成功回调；#30767、#30537 进一步减少扫描和 WAL 序列化开销。这些仍是开放 PR。

## 重要 PR

### 时序与查询优化

- [#30928 Take the date and time of day of a TIMESTAMP_NS without rounding into the next day](https://github.com/duckdb/duckdb/pull/30928)（Man1ac-1773，**open；27 日新建**）：DATE/TIME 转换和 date_trunc 直接按纳秒值下取整，避免最后半微秒舍入跨日；对于目标类型装不下的日期比较边界，不再强行改写成窄类型。27 日[首次评审](https://github.com/duckdb/duckdb/pull/30928#pullrequestreview-6519836027)发现 TIMESTAMP_S/MS 宽范围值被错误转为纳秒类型。窗口内 21:21（head a11e7ce4）新增独立 S/MS 重载和边界测试，[该 head Main CI](https://github.com/duckdb/duckdb/actions/runs/52114806449)通过。**次日进展**：28 日 05:17 的[新 head 评审](https://github.com/duckdb/duckdb/pull/30928#pullrequestreview-6523806914)无阻断项，[CI](https://github.com/duckdb/duckdb/actions/runs/52153151768)通过，但既有 v2.0 TIMESTAMP_NS 表达式索引兼容仍需维护者决策。普通精度降低转换保留舍入；time_bucket 的类似边界问题明确不在此 PR 范围。
- [#30124 Extend MonotonePreimageRule to 128-bit integer and TIMESTAMP_NS domains](https://github.com/duckdb/duckdb/pull/30124)（dentiny，**open；27 日更新**）：扩展单调函数条件的原像改写，使更多宽整数、纳秒时间戳谓词能利用底层行组统计。当天 [23:43 的精确 head 评审](https://github.com/duckdb/duckdb/pull/30124#pullrequestreview-6522213521)确认可抛异常 API 测试不再使断言构建中断，八项函数属性检查覆盖改进；在保留 epoch_ns 的统计回调控制中只扫描 1/3 行组。这是特定测试，不能推广成任意表达式都可改写。
- [#30131 Support multi-argument monotone functions in MonotonePreimageRule](https://github.com/duckdb/duckdb/pull/30131)（dentiny，**open；27 日更新**）：当其他参数是常量时，将适用的多参数函数谓词变成输入列范围，以利用 zone-map。Laurens Kuiper 曾关注多参数函数在有限值域内仍可能返回 NULL 的边界；[27 日 17:59 的评审](https://github.com/duckdb/duckdb/pull/30131#pullrequestreview-6520558155)认为新版本解决该用例，但函数属性的注释承诺比部分函数实际保证更强，仍需收紧或补测试。尚无合并。
- [#28350 Propagate statistics through the ICU timezone function so AT TIME ZONE filters prune row groups](https://github.com/duckdb/duckdb/pull/28350)（PeterVanHolland，**open；27 日更新**）：通过稳定 C++ 扩展 API 为四种 timestamp 的 timezone 重载注册统计回调，考虑夏令时导致的非单调边界。[当日 23:15 评审](https://github.com/duckdb/duckdb/pull/28350#pullrequestreview-6522074588)确认时钟切换月的转换速度恢复至 main 水平（ARM GCC 13 的 1000 万行测试 1.48→1.36s，main 1.36s）；DuckLake 文件剪枝未验证。
- [#30932 Filter ListComprehensionRewriteRule to list lambda candidates before system catalog lookups](https://github.com/duckdb/duckdb/pull/30932)（dentiny，**open；27 日新建**）：先进行廉价候选匹配，再查系统 catalog，减少普通表达式的全局 catalog 锁竞争。[当日 17:01 评审](https://github.com/duckdb/duckdb/pull/30932#pullrequestreview-6520296198)中短查询至多约快 3.5%，低于作者描述的 15%，计划及结果一致，另修正无类型 NULL list 的断言问题。尚缺针对候选条件的测试。

### 执行与类型语义

- [#30922 Skip probe pipelines when a cross product builds an empty RHS](https://github.com/duckdb/duckdb/pull/30922)（kevintruong，**open；27 日新建**）：右侧物化为空时在 sink finalize 返回 NO_OUTPUT_POSSIBLE，避免无意义的探测。作者利用序列观察到探测工作从 2048 行降为零，不等同于端到端加速。[当日 21:08 评审](https://github.com/duckdb/duckdb/pull/30922#pullrequestreview-6521443902)确认三个测试失败的阻断项已解决，但空表是否应隐藏 scalar subquery 错误仍需确认，原 issue 的错误计数也未复现。与此前 [#30851](https://github.com/duckdb/duckdb/pull/30851) 的 LIMIT 早停相关但非同一机制。
- [#30938 Slice oversized RHS vectors in PositionalJoinGlobalState::CopyData](https://github.com/duckdb/duckdb/pull/30938)（Albert26193，**open；27 日新建**）：ColumnDataCollection 保留字典向量后，positional join 收到比左侧 chunk 更大的右侧字典向量时，直接 reference 再改 cardinality 不安全；提案用等长 reference 或 slice 区分。**次日 00:19 [评审](https://github.com/duckdb/duckdb/pull/30938#pullrequestreview-6522394234)**发现并发 UNION ALL 分支可能在读取 slice 时重填右侧 chunk，导致错误结果或崩溃；现仍有阻断问题，不能视为已修复。
- [#30937 Fix IN/ANY/ALL for UNION values with a NULL member](https://github.com/duckdb/duckdb/pull/30937)（minhh-nguyen，**open；27 日新建**）：UNION 值本身非 NULL，不代表其成员相等比较是确定的；将非相关子查询 MARK join 的未知值处理扩展至 UNION 键，恢复 IN、= ANY、= ALL 的三值语义。[当日 21:16 评审](https://github.com/duckdb/duckdb/pull/30937#pullrequestreview-6521483796)无阻断项，但相关子查询及排序比较尚非本 PR 范围，含 NULL 成员的 NOT IN 可能更慢。
- [#30878 Skip the redundant per-element cast in array_value](https://github.com/duckdb/duckdb/pull/30878)（pkamal21，**open；27 日评审**）：作者 1000 万行 M5 专项基准 88.6→43.4ms；[当日 07:32 评审](https://github.com/duckdb/duckdb/pull/30878#pullrequestreview-6517947181)发现带注册类型名的 LIST/ARRAY 混合输入可能漏掉自定义转换，仍是正确性阻断项，评审建议仅在类型不同的情况下保留 cast。

### 存储、I/O 与兼容性

- [#30853 Fix async write error propagation during Parquet COPY](https://github.com/duckdb/duckdb/pull/30853)（Liuzw1998，**open；27 日更新**）：继错误先发布及未提交行组元数据清理后，修正补充等待写入任务失败时遗漏上一笔成功写入的完成回调、导致 in-flight 计数不归零的情况。[27 日 21:09 评审](https://github.com/duckdb/duckdb/pull/30853#pullrequestreview-6521452969)确认原故障已修复，无阻断项；28 日 01:19 的[后续评审](https://github.com/duckdb/duckdb/pull/30853#pullrequestreview-6522692197)在当前 head 确认回调恰好一次且在尝试补充队列前执行。模拟文件系统验证，真实 S3 未验证。
- [#30767 Skip unprojected scan columns and prune rowid first](https://github.com/duckdb/duckdb/pull/30767)（dentiny，**open；27 日更新**）：先进行 rowid 剪枝，并避免解码无需返回的列。[当日 17:56 评审](https://github.com/duckdb/duckdb/pull/30767#pullrequestreview-6520544386)确认取消不必要的 Skip 后，并发提交失败引发的扫描崩溃已修复；预读仍可能读取跳过列，所以减少 CPU 解码不必然降低存储读字节。
- [#30537 Add zero-copy fast paths to Vector::Serialize](https://github.com/duckdb/duckdb/pull/30537)（dentiny，**open；27 日评审**）：避免已连续的向量数据被再次分配、复制，保持序列化字节格式。[当日 01:04 的评审](https://github.com/duckdb/duckdb/pull/30537#pullrequestreview-6515903888)验证 WAL 字节相同；ARM Linux 上 10 万行、64 数值列，提交有 NULL 时快 18%、无 NULL 时快 5%，仍需更专门的基准和字节级覆盖。
- [#28354 Replay the WAL of an attached database through the attaching client's file system](https://github.com/duckdb/duckdb/pull/28354)（PeterVanHolland，**open；27 日评审**）：WAL 重放沿用 ATTACH 连接的文件系统和会话配置，而非只看数据库级全局配置。[当日 11:11 评审](https://github.com/duckdb/duckdb/pull/28354#pullrequestreview-6518890101)无新问题，使用模拟文件系统检查会话证书设置；未在实际 HTTPS 私有 CA 或 DuckLake catalog 测试。
- [#30917 Add CSV whitespace_delimiter option and sniffer fallback](https://github.com/duckdb/duckdb/pull/30917)（harsh-thakkar7，**open；27 日新建**）：尝试支持空格/tab 连续分隔符及自动探测；[27 日 08:48 评审](https://github.com/duckdb/duckdb/pull/30917#pullrequestreview-6518285330)仍有多项正确性阻断，包括无选项的单列文本被错误拆分与特殊行尾/缓冲区边界处理。不能视为稳定可用的 CSV 功能。

## 官方博客

核对 [DuckDB Engineering Blog](https://duckdb.org/news/) 和 [官方 Atom feed](https://duckdb.org/feed.xml)，覆盖日未发现新文章。最新仍为 12 月 23 日的 [Hex 案例](https://duckdb.org/2026/12/23/hex-agent-infrastructure.html)。

## 方向观察（推测）

近期的单调函数改写、时区统计和纳秒边界修正说明，查询剪枝的关键不仅是更早消除计算，还要精确刻画值域、NULL、异常以及历史索引兼容。执行侧的向量 reference/slice 和提前释放同样需要验证生命周期与副作用。上述是根据开放提案作出的观察，并非官方路线图，不能将绿色 CI 或机器人评审等同于稳定版质量保证。

## 覆盖与限制

公共 GitHub PR 搜索返回 12 个新建、0 个合并、69 个最后更新时间落在窗口内的快照记录；补查重要 PR 详情及讨论。更新搜索不是完整事件历史，窗口后再次更新的记录可能移出集合；次日进展单独标注。测试与性能数字均来自对应作者或评审的特定环境，未独立复测。