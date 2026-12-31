---
title: "DuckDB 日报 · 2026-12-30：异步线程按需扩容合并，批量写入与远端读优化继续"
date: 2026-12-30 12:00:00 +0800
description: "异步线程池按需扩容、向量 NULL 检查和写文件关闭错误处理进入 main；批量 INSERT 尾部合并、字典字符串物化及 Iceberg 元数据扫描仍在评审。"
coverage_date: "2026-12-30"
updated_at: 2026-12-31T09:04:00+08:00
---

**覆盖窗口：** 北京时间 12 月 30 日 00:00 至 12 月 31 日 00:00（左闭右开）；UTC 2026-12-29 16:00 至 2026-12-30 16:00。实际核查时间为 12 月 31 日 09:02 左右（北京时间）。以下状态截至核查时，窗口后的评审另行标注。

## 今日速览

- 异步工作线程按需扩容、按位图字检查 NULL、传播文件关闭错误，以及 ASOF JOIN 复用计划的状态重置，均已进入 main。
- 新的批量 INSERT 优化报告特定 16 线程 CTAS 场景约 5.76 倍加速；但截稿后评审发现并发 DDL 下的生命周期问题，不能视为可合入的优化。
- Iceberg 读取侧继续减少不必要 I/O：识别空版本标签以避免重复 HEAD，以及延迟选择文件 reader 实现元数据扫描，两项仍开放，后者针对维护分支。

## 重要 PR：已合并

| PR / 作者 | 北京时间合并 | 变化与意义 |
|---|---|---|
| [#30983](https://github.com/duckdb/duckdb/pull/30983) · smvv | 12 月 30 日 21:43 · main | 启用异步 I/O 时先保留一个常驻 worker，真正消费非维护任务时再扩充线程池；常规 worker 能处理异步任务则不用扩容。保留空闲分配器回收、处理线程设置变化/亲和性，并在启动 worker 失败时回退同步 I/O。作者补了调度、分配器和失败注入测试；[合并前评审](https://github.com/duckdb/duckdb/pull/30983#pullrequestreview-6560539831)无阻塞，但尚有应用线程改变 CPU mask 后修改 async_threads 的窄场景建议。 |
| [#30563](https://github.com/duckdb/duckdb/pull/30563) · dentiny | 12 月 30 日 20:12 · main | NULL 检查按位图 word 提前退出，避免仅为判断 NULL 而展开 FSST 字符串或物化 SEQUENCE。作者 Apple Silicon reldebug、单线程实测 100 万行 FSST VARCHAR 的 SET NOT NULL 约 11.45→3.23ms（3.54 倍），200 万行已分配全有效位图 1.13→0.525ms；普通未分配位图几乎不变。 |
| [#28367](https://github.com/duckdb/duckdb/pull/28367) · PeterVanHolland | 12 月 30 日 20:39 · main | 写文件显式 close 失败不再被忽略，返回 I/O 错误，避免 COPY 表面成功却留下空/不可读文件。析构、取消写入和读句柄仍有不同语义；作者未直接测试 V2 C API 的所有关闭路径。 |
| [#31048](https://github.com/duckdb/duckdb/pull/31048) · baisiqi6 | 12 月 30 日 20:04 · main | 重建 ASOF JOIN pipeline 时重置左右侧处理状态和 sink/operator state，修正 prepared statement 执行失败后再次执行可能内部报错或交换左右侧导致错结果的问题。 |
| [#31039](https://github.com/duckdb/duckdb/pull/31039) · wheevu | 12 月 30 日 20:04 · main | volatile 过滤条件保留在 UNNEST 之上，避免原本应对每条展开结果求值的随机表达式被提前按输入行求值；普通可安全下推过滤仍受益。 |
| [#30802](https://github.com/duckdb/duckdb/pull/30802)、[#30637](https://github.com/duckdb/duckdb/pull/30637) · dentiny | 12 月 30 日 20:52 / 20:26 · main | UPDATE local state 改为按需初始化临时 chunk，DataChunk 初始化去除多余的临时 vector<bool>；作者递归 CTE 16 列、1000 次迭代的后者测试约 1.685→1.596ms，属于高频小开销消减。 |

另外，smvv 的 fast-test 拆分系列 [#31007](https://github.com/duckdb/duckdb/pull/31007) 至 [#31011](https://github.com/duckdb/duckdb/pull/31011) 均在 12 月 30 日合入 main，缩小快测 fixture、把完整矩阵保留在慢测中；作者给出的五部分总目标/结果是快测从约 60s 降到 30s，不能把各 PR 的独立计时降幅直接相加。[#30958](https://github.com/duckdb/duckdb/pull/30958)（smvv，同日 17:51 合并）为 Linux 优化构建引入 ccache 和 ThinLTO 缓存。元数据方面，[#31030](https://github.com/duckdb/duckdb/pull/31030) 与 [#31043](https://github.com/duckdb/duckdb/pull/31043)（rpbouman，同日 17:24 / 17:26 合并）分别修正函数重载示例与 TUPLE 类型分类。

## 重要 PR：新提案与评审进展

### 写入、物化及索引

- [#31070](https://github.com/duckdb/duckdb/pull/31070) · dentiny，12 月 30 日 23:18 新建，**open**。并行处理 PhysicalBatchInsert 的未刷写尾批次，按原顺序合并，并缓存每线程 active collection，减少逐 chunk 全局锁。作者的文件库 CTAS（约 98.3 万行、8 BIGINT 列、16 线程）71.57→12.418ms，约 5.76 倍；字符串场景 198.777→38.875ms。**窗口后** [12 月 31 日 04:57 评审](https://github.com/duckdb/duckdb/pull/31070#pullrequestreview-6566359014) 指出共享事务下并发 ALTER 与 INSERT 可能导致缓存指针失效、测试失败及并行任务复用覆盖不足，当前仍有阻塞。
- [#31069](https://github.com/duckdb/duckdb/pull/31069) · dentiny，12 月 30 日 22:57 新建，**open**。离散 UPDATE 直接传源向量 offset，按 row group 组织更新，减少 slice/flatten、重复查找和统计合并。作者 300 万行、更新 1,464 个离散 STRUCT 行的单线程测试 23.704→16.040ms；窗口后 [评审](https://github.com/duckdb/duckdb/pull/31069#pullrequestreview-6566024633)认可性能方向，但新增测试因除法语义错误未通过。
- [#31041](https://github.com/duckdb/duckdb/pull/31041) · artjomPlaunov，12 月 30 日 05:56 新建，**open**。与 [#30854](https://github.com/duckdb/duckdb/pull/30854) 目标相同，但在 binder 区分真正赋值列与 RETURNING 列，使未改动索引列的普通 UPDATE 尽可能原地执行。作者 200 万行主键表的特定 UPDATE RETURNING 为 4.96→0.08s。当天 [评审](https://github.com/duckdb/duckdb/pull/31041#pullrequestreview-6555004446)指出旧版计划兼容阻塞，作者随后更新；窗口后 [复评](https://github.com/duckdb/duckdb/pull/31041#pullrequestreview-6563249622)确认旧版拒绝新计划、无阻塞，但既有原地更新在触发器、INTERVAL 和共享事务下的问题依旧。生成列、UPDATE FROM 等不属于该快速路径。
- [#31047](https://github.com/duckdb/duckdb/pull/31047) · Liuzw1998，12 月 30 日 10:14 新建，**open**。ColumnDataCollection 将字典字符串物化成平坦行时，由逐输出行修改指针变成每个非内联字典项处理一次后 gather。作者 Intel Xeon 单核、2048 行 Append 微基准：10 项字典、9 项被引用、256B 字符串约 6.066→1.906µs；800 项字典只引用 8 项为 17.660→13.642µs；短内联字符串没有类似收益。[同日 20:49 复评](https://github.com/duckdb/duckdb/pull/31047#pullrequestreview-6560405334)无发现，ARM64 测量支持重复长字符串场景。这不是全查询提速。
- [#31064](https://github.com/duckdb/duckdb/pull/31064)、[#31057](https://github.com/duckdb/duckdb/pull/31057) · dentiny，12 月 30 日 20:34 / 17:14 新建，**open**。分别让 broadcast exchange 在 Shared Spool 路径直接 append、默认启用 chunk pool。前者作者 20 万行 LIST/VARCHAR CTE 单线程 11.224→8.346ms，窗口后[评审](https://github.com/duckdb/duckdb/pull/31064#pullrequestreview-6564361544)有小向量测试阻塞；后者[窗口内评审](https://github.com/duckdb/duckdb/pull/31057#pullrequestreview-6560443279)发现某场景峰值内存增加 39%，需注意缓存与吞吐的权衡。
- [#31053](https://github.com/duckdb/duckdb/pull/31053)、[#31052](https://github.com/duckdb/duckdb/pull/31052)、[#31055](https://github.com/duckdb/duckdb/pull/31055) · dentiny，12 月 30 日 14:39 / 14:23 / 16:25 新建，**open**。分别简化复合 ART key 拼接/比较、传递原始 row_t、在索引不可扫描时提前退出并延迟申请 row-ID 缓冲。#31053 作者 12 列主键、15 万行插入 69.482→48.996ms；[当天评审](https://github.com/duckdb/duckdb/pull/31053#pullrequestreview-6559879244)实测 6–8% 改善并指出八列索引的首列全为 NULL 时插入退化约 18%。现阶段应视为局部提案，并非 ART 全面加速。

### 远端文件读取、优化器与可靠性

- [#31054](https://github.com/duckdb/duckdb/pull/31054) · hsuchenc，12 月 30 日 14:45 新建，**open，base 为 v2.0-cyanoptera**。允许查询投影与过滤确定后再替换 deferred multi-file reader；配套 [Iceberg #2023](https://github.com/duckdb/duckdb-iceberg/pull/2023) 用于符合条件的 identity-partition 元数据扫描，避免真正打开 Parquet。[当天评审](https://github.com/duckdb/duckdb/pull/31054#pullrequestreview-6562114379)无阻塞，但核心仓库缺少 reader 替换测试；main 需要不同版本，尚非已发布的 Iceberg 功能。
- [#31062](https://github.com/duckdb/duckdb/pull/31062) · Tmonster，12 月 30 日 20:01 新建，**open**。V2 C API 区分已知的空 version tag 与未知标签；对已知不变的远端文件，保持调用方的空 ETag 提示，避免 Iceberg 重复扫描缓存 manifest 每文件多发一次 HEAD。作者报告配套 Iceberg 测试通过；[窗口内评审](https://github.com/duckdb/duckdb/pull/31062#pullrequestreview-6562341403)用替身文件系统确认行为，未独立跑真实 HTTPFS/Iceberg。
- [#31012](https://github.com/duckdb/duckdb/pull/31012) · Liuzw1998，12 月 30 日 09:21 [复评无发现](https://github.com/duckdb/duckdb/pull/31012#pullrequestreview-6553886028)，**open**。稀疏前缀范围过滤通过二级位图跳过空区块；边界 word 测试与适用阈值说明已补齐。另有 [#31029](https://github.com/duckdb/duckdb/pull/31029)（dentiny，12 月 30 日 03:27 [评审无发现](https://github.com/duckdb/duckdb/pull/31029#pullrequestreview-6550227672)，open），DICT_FSST 去除冗余清零，ARM GCC 的高基数字符串选择性读测试最多约减少三分之一耗时。
- [#31046](https://github.com/duckdb/duckdb/pull/31046)、[#31045](https://github.com/duckdb/duckdb/pull/31045) · AllyNav，12 月 30 日 07:51 新建，均 **open**。前者针对本地数据库获取文件锁前缓存旧 header 的一致性问题，[评审](https://github.com/duckdb/duckdb/pull/31046#pullrequestreview-6555128886)指出新 reset 引入竞争；后者防止因 sibling predicate 缩窄统计而错误删除函数溢出检查，[评审](https://github.com/duckdb/duckdb/pull/31045#pullrequestreview-6555190494)仍有合法 CASE 查询报错、优化退化及测试问题。
- [#31065](https://github.com/duckdb/duckdb/pull/31065) · baisiqi6，12 月 30 日 20:55 新建，**open**。修复同一事务小批量/大批量交错 INSERT 后错误向已刷写、shredded 的行组继续追加的问题，尤其涉及 VARIANT/GEOMETRY。窗口后[复评](https://github.com/duckdb/duckdb/pull/31065#pullrequestreview-6566363874)无发现，并指出 v2.0.1 同样受影响，可考虑回补；尚未确认回补或发布。
- [#31022](https://github.com/duckdb/duckdb/pull/31022) · pdet，12 月 30 日 20:27 [复评](https://github.com/duckdb/duckdb/pull/31022#pullrequestreview-6560148180)，**open**。18 项 CSV/文本浮点转换修复的汇总 PR 仍存在注释识别导致行丢失、文本截断及引号处理错误的阻塞项。[#31025](https://github.com/duckdb/duckdb/pull/31025)（carlopi，12 月 30 日 05:42 [评审](https://github.com/duckdb/duckdb/pull/31025#pullrequestreview-6551791142)，open）为测试提供多种 executor contract，目前新 C executor 可能错误通过结果不匹配的测试，默认 executor 不受该提案问题影响。
- [#30447](https://github.com/duckdb/duckdb/pull/30447) 和 [#30396](https://github.com/duckdb/duckdb/pull/30396) · Robinho-MR，12 月 30 日 02:57 / 02:59 复评，仍 **open**。SystemCatalog 与事务管理器分离的架构提案继续推进，分别有 secret 文件重命名/替换及 ALTER_ON_CONFLICT 函数注册兼容性建议；不能由此推断存储扩展化已经完成。[#30752](https://github.com/duckdb/duckdb/pull/30752)（jallen，12 月 30 日 05:25 [评审](https://github.com/duckdb/duckdb/pull/30752#pullrequestreview-6551619284)）并发扫描期间回滚 append 的修复，仍有复杂类型和内存不足路径的阻塞。

## 官方博客

12 月 30 日没有查到新发布的官网文章。核对 [Engineering Blog](https://duckdb.org/news/) 与 [Atom feed](https://duckdb.org/feed.xml)，最新仍是 12 月 29 日 JuSun Lee 的[韩国 DuckDB 社区 2027 年活动规划](https://duckdb.org/2026/12/29/duckdb-korea-community-roadmap-2027.html)，不是产品路线图。

## 方向观察（推测）

今天的主线仍是减少重复物化和不必要的资源占用：常驻异步 worker、按位图检查 NULL、字典字符串 gather、尾批次并行合并，以及基于元数据延迟打开远端文件。对于大批量写入与远端数据湖查询，它们分别瞄准计算、内存和请求数三类瓶颈。需要留意的是：尾批次优化的生命周期及锁语义、回滚与旧版兼容性仍需验证；缓存、并行与资源保留策略也可能在不同负载上产生反向效果。本观察基于这些公开 PR，并非官方路线图。

## 更正

#31053 评审中的 NULL 退化针对普通复合索引键，而非允许 NULL 的主键。

## 覆盖与限制

GitHub 公开检索在覆盖窗口内返回 32 个新建 PR、16 个合并 PR（上述合并均为 main）、77 个当前 updated_at 落窗的 PR；集合互有重叠，updated_at 属于核查时的快照，不代表完整历史事件，故另行核实重要 PR 的讨论时间与状态。此次为重点筛选，不逐条复述小修改。所有性能数字来自 PR 作者或公开评审的特定环境，未由本站独立复测；合并到 main 不等同于稳定版已经提供。
