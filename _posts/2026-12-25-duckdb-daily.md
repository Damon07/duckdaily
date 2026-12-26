---
title: "DuckDB 日报 · 2026-12-25：UNION 聚合内存调度与时间桶优化评审"
date: 2026-12-25 12:00:00 +0800
description: "多分支聚合提出更窄的任务准入方案；time_bucket 字典优化重测并发现统计传播问题；生成列、Parquet 扫描和 WAL 正确性有新提案。"
coverage_date: "2026-12-25"
---

**覆盖窗口：** 北京时间 2026-12-25 00:00 至 2026-12-26 00:00（左闭右开），即 UTC 12-24 16:00 至 12-25 16:00。实际核查：北京时间 2026-12-26 08:59。

## 今日速览

- 大规模 UNION ALL 聚合的内存优化改用更窄的任务准入方案；独立的 LocalSinkState 复用提案补齐测试。
- time_bucket 字典向量优化对已经包含 #30542 的 main 仍显示额外收益，但最新评审发现了下游日期函数统计传播正确性问题。
- 生成列语义、Parquet 页索引及扫描查找、WAL 类型转换重放均有重要新提案；本日合并搜索未返回 PR。

## 查询执行与优化器

- [#30840：限制 UNION ALL 多分支共享哈希聚合的并发扫描任务](https://github.com/duckdb/duckdb/pull/30840) · kevintruong · **open**，11:41 新建。暂停或等待 I/O 的任务仍可能持有局部聚合状态，线程数限制并不能直接约束这些状态的数量。新方案限制符合条件的同级扫描任务准入，任务结束才交还名额，而非按字节控制内存或改动哈希表、spill 机制。作者报告 2 GB 配置下完成 1 亿输入行、500 万分组的测试；与原调度器比较的倾斜 Parquet 测试为 143.6→144.4 ms，报告中 3.67× 和 5.16× 的加速则相对于顺序运行实验而非 main。原方案 [#30050](https://github.com/duckdb/duckdb/pull/30050#issuecomment-8056083786) 当天 12:37 因复杂度主动关闭，未合并。**窗口后补充：** [后续评审](https://github.com/duckdb/duckdb/pull/30840#pullrequestreview-6509065737)报告普通多文件分支有效，但加入 Join 或标量子查询的其他场景仍可能内存不足。
- [#30704：多分支 UNION ALL 的 LocalSinkState 复用](https://github.com/duckdb/duckdb/pull/30704) · krleonid · **open**。这是另一条减少状态分配与 Combine 开销的路线。[11:21 评审](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6503691059)验证改为按实际累计行数共享后，大分支排序 main/旧 head/新 head 为 0.35/0.75/0.36 秒（单台 ARM 机器），先前性能阻塞解除。当天又增加指定 Join build 端、非分区窗口及低内存排序测试；[22:15 评审](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6508349029)指出低内存测试在三个特殊构建环境失败。**窗口后补充：** 该测试已移至 slow suite， [后续评审](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6510279404)报告未发现问题，但 PR 尚未合并。
- [#30102：time_bucket 生成可复用字典](https://github.com/duckdb/duckdb/pull/30102) · Damon07 · **open**。[10:48 作者更新](https://github.com/duckdb/duckdb/pull/30102#issuecomment-8053858609)以包含 #30542 的 main `0a7e8df597f` 为基准，Apple M5 Release、6,000 万行、8 次中位数、24 个 GROUP BY 测试组合，报告 1.78–6.30 倍额外加速；不是两个 PR 的速度倍率相乘。[13:42 自动评审](https://github.com/duckdb/duckdb/pull/30102#pullrequestreview-6504705138)在旧 head 1107e1d 上报告 AArch64 2,000 万行单桶分组 1.4–3.4 倍，1 分钟无字典回退路径 8 线程均为 0.068 秒。作者下午修复负无穷边界导致的直接桶过滤剪枝失效，当前 head 2e657a3 的 [CI](https://github.com/duckdb/duckdb/actions/runs/51744919850) 通过，但 [20:05 新评审](https://github.com/duckdb/duckdb/pull/30102#pullrequestreview-6507370687)确认直接剪枝恢复的同时，发现组合日期函数会错误推导 NULL、行数与分组结果。正确性仍是阻塞项，不能用更早的性能测试或绿色 CI 代替修复验证。
- [#30870：在源头求值生成列](https://github.com/duckdb/duckdb/pull/30870) · d-justen · **open**，23:15 新建，替代 #27376。为读取和写入构建共享的生成列依赖计划，避免外连接缺失行上错误展开表达式、同一行的易变表达式被重复求值。方案涉及 INSERT、UPDATE、DELETE、MERGE、RETURNING 与触发器，同时改变部分 GROUP BY 和序列化兼容语义。**窗口后补充：** [自动评审](https://github.com/duckdb/duckdb/pull/30870#pullrequestreview-6510030527)仍指出触发器、旧版计划兼容与生成列过滤性能问题。
- [#25546：表函数的多列过滤下推](https://github.com/duckdb/duckdb/pull/25546) · rustyconover · **open**。[21:18 评审](https://github.com/duckdb/duckdb/pull/25546#pullrequestreview-6507970933)指出提案把过滤接收当作可选提示，与 main 已合并 #30036 的精确过滤约定不一致。建议通过既有的可选过滤机制保留 DuckDB 残余谓词，而不是把精确过滤承诺当作提示。该建议是评审实验，不是已合并的新 API。
- [#30854：索引表非索引列 UPDATE RETURNING 原位更新](https://github.com/duckdb/duckdb/pull/30854) · EtgarDev · **open**，17:51 新建。识别真正写入列，尝试避免不必要的删除再插入。作者报告 200 万行主键表特定更新 8.8→0.07 秒；[23:44 评审](https://github.com/duckdb/duckdb/pull/30854#pullrequestreview-6508862790)确认速度收益，但指出并发建索引、删除和生成列校验相关正确性问题，尚不能视为可用优化。

## 存储、Parquet 与事务

- [#30844：降低 Parquet 行组偏移与预取查找复杂度](https://github.com/duckdb/duckdb/pull/30844) · sjbashir · **open**，15:48 新建。用前缀和取行组起始行号，减少反复累加；预取范围改用更低成本的插入及定位。作者的独立微基准中 5 万行组偏移查询 222.2→0.193 ms，属于局部算法测量；[23:18 评审](https://github.com/duckdb/duckdb/pull/30844#pullrequestreview-6508657360)报告多小页索引扫描约 2.1→0.3 秒、结果和读取字节不变，但 file_row_number 统计路径的原有二次复杂度仍在，远程文件未测试。
- [#30871：错误标注为全 NULL 的 Parquet 页](https://github.com/duckdb/duckdb/pull/30871) · fastio · **open**，23:48 新建。若页索引声称全空，但 NULL 数小于行数，则忽略该不可靠索引，避免过滤时漏掉有效行。作者提供的实际写入器文件样本中，IS NOT NULL 结果从 3 恢复到 5（NaN 不等于 SQL NULL）。**窗口后补充：** [评审](https://github.com/duckdb/duckdb/pull/30871#pullrequestreview-6510428215)指出缺少 NULL 计数的合成文件仍存在边界问题，尚未确认真实写入器是否生成该类文件。
- [#30853：Parquet COPY 的异步写错误传播](https://github.com/duckdb/duckdb/pull/30853) · Liuzw1998 · **open**，16:34 新建。写队列先记录首个错误再运行完成回调，防止失败回调继续提交，保留首错并确保后续回调得到通知，不增加行组间等待。[22:23 评审](https://github.com/duckdb/duckdb/pull/30853#pullrequestreview-6508385723)认可队列的基本修复。核查时新 head 已缩小到队列及测试，不再包含早期 Parquet finalization 检查；后者不应当算作已修复，也未验证真实 S3 场景。
- [#30822：WAL 写入 ALTER TYPE 实际转换值](https://github.com/duckdb/duckdb/pull/30822) · fastio · **open**，00:30 新建。尝试记录已转换的值而非重放时再次求值表达式，以避免会话时区等不同导致恢复值变化。旧存储版本及部分不能原位更新的类型仍使用表达式路径。[15:59 评审](https://github.com/duckdb/duckdb/pull/30822#pullrequestreview-6505728581)先前正确性问题已解决，但长字符串转换的恢复内存与测试仍有阻塞项；**窗口后** [再评审](https://github.com/duckdb/duckdb/pull/30822#pullrequestreview-6509327049)又报告并发 ALTER 的事务锁等待问题，仍在评审。
- [#30805：CSV 常见值八字节解析](https://github.com/duckdb/duckdb/pull/30805) · pdet · **open**。[今日 14:50 再评审](https://github.com/duckdb/duckdb/pull/30805#pullrequestreview-6505202919)无阻塞项，指出短字符串复制收益受具体 ARM 处理器及 memcpy 路径影响；上一期作者 M5 Pro 数字不宜推广到所有硬件。

## 官方博客

核查 [官网文章列表](https://duckdb.org/news/) 与 [Atom feed](https://duckdb.org/feed.xml)，12 月 25 日未见新增文章，最新仍为 12 月 23 日的 [DuckDB at Hex](https://duckdb.org/2026/12/23/hex-agent-infrastructure.html)。

## 方向观察（推测）

多分支聚合正在从单纯限制执行线程向管理局部状态生命周期与内存预留演进，同时扫描、统计传播和生成列优化需要保证原有 SQL/扩展契约。这由 #30840、#30704、#30102 等独立提案共同体现，尚不能作为官方路线图或已发布能力。多项性能收益依赖执行路径和数据形态，应该分别验证输出、实际命中机制及资源消耗。

## 覆盖与限制

GitHub 公开检索返回 39 条新建、0 条合并、78 条当前 updated_at 落入窗口的 PR（可重叠）。updated_at 是快照，不是完整历史事件，窗口后继续更新的 PR 可能漏列；对重要 PR 额外核实讨论、创建和当前状态。性能数据来自 PR 作者及公开自动评审，未独立复跑；当前状态补充与报道日事件明确区分。
