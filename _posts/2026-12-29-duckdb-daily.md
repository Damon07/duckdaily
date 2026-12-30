---
title: "DuckDB 日报 · 2026-12-29：选择性解码、CSV 加速与按需目录"
date: 2026-12-29 12:00:00 +0800
description: "CSV 八字节解析、函数目录按需创建、HTTP 指标与多项正确性修复合入；嵌套列选择性扫描、压缩数据下推和原生表排序键绑定迎来新提案。"
coverage_date: "2026-12-29"
---

覆盖窗口：北京时间 2026-12-29 00:00 至 2026-12-30 00:00（左闭右开），对应 UTC 12 月 28 日 16:00 至 12 月 29 日 16:00。核查时间：北京时间 12 月 30 日 09:00–09:02。截点后事件另行标明，当前状态以核查时为准。

## 今日速览

- **执行与存储：** LIST/STRUCT 字段裁剪、稀疏解码、NULL 检查只读 validity 等一批新 PR，重点是减少解码和物化；有些仍存在明确的性能或正确性阻塞。
- **已合并：** CSV 常用值 8 字节解析、函数目录按需物化、HTTP 指标及重试控制，另有 Parquet 统计、窗口过滤和事务回滚相关修复或测试。
- **架构：** 原生表 SORTED BY 的第一项绑定提案拆分推进，尚未提供排序写入或重聚类能力；官网发布韩国社区 2027 年活动计划。

## 重要 PR

### 已合并的性能与架构变更

| 时间（北京时间） | PR / 作者 | 变更与意义 |
|---|---|---|
| 18:08 | [#30809 每个 HTTP 请求可关闭自动重试](https://github.com/duckdb/duckdb/pull/30809) · HendrikLambert | 允许调用方自行管理重试，但仍经过正常请求、日志、访问检查及连接清理路径。 |
| 19:17 | [#30805 CSV 常规值 8 字节解析](https://github.com/duckdb/duckdb/pull/30805) · pdet | 对常用整数、浮点、小数、日期和时间戳表示使用 SWAR 快路径，其他形式仍按原转换路径处理。作者在 M5 Pro Release 测得 lineitem SF1 单线程 1.45→1.09s（1.33×），NYC taxi 18 线程 0.27→0.21s（约 1.29×）；不是所有 CSV 的固定收益。 |
| 20:40 | [#30961 统一 HTTP 请求指标](https://github.com/duckdb/duckdb/pull/30961) · HendrikLambert | 每次请求集中记录计时和响应字节数，区分未知与实测零；httpfs 的网络采样更明确，涉及 Parquet 远程读合并决策。保持现有日志字段。 |
| 22:14 | [#30839 Appender 延迟初始化](https://github.com/duckdb/duckdb/pull/30839) · dentiny | 避免预建未使用的 chunk/collection、多次列配置时的重复分配，以及不必要的类型数组复制。 |
| 22:29 | [#30989 核心函数目录按需物化](https://github.com/duckdb/duckdb/pull/30989) · smvv | 函数名先注册，查找或全目录扫描时创建对象；跨实例缓存解析后的文档等。作者 ARM64 Release 测量：核心函数注册 2.10→0.35ms，默认扩展数据库打开 6.07→4.45ms；首次全函数目录扫描 6.34→8.03ms，成本部分转移而非完全消失。 |
| 23:17 | [#30801 简化否定的 NULL 谓词](https://github.com/duckdb/duckdb/pull/30801) · offsetflow | 将 NOT (x IS NULL) 等价改写为 IS NOT NULL，恢复 Delta 文件裁剪。作者 3 文件样例打开 3→1 文件，结果行数不变；非所有外部格式的保证。 |
| 23:36 | [#30808 TopN 小 LIMIT 内存分配](https://github.com/duckdb/duckdb/pull/30808) · dentiny | 根据真实 heap size 缩小初始分配，LIMIT 1 避免通用堆与部分缓冲，减少短查询固定开销。 |

### 正确性、兼容性及事务

| 时间（北京时间） | PR / 作者 | 变更与意义 |
|---|---|---|
| 17:36 | [#29644 读取部分 shredded VARIANT](https://github.com/duckdb/duckdb/pull/29644) · carlopi | 允许符合格式约定的分组仅含 typed_value，按字段名读取统计，不再假设 value 总存在。 |
| 19:44 | [#30954 RevertCommit 回归测试](https://github.com/duckdb/duckdb/pull/30954) · d-justen | 覆盖混合 DDL/DML 失败后恢复、索引键回滚与快照可见性、失败提交后 WAL 长度和重启持久性；这是新增回归覆盖，不是独立的新事务机制。 |
| 19:45 | [#30999 移除 cbrt 单调性声明](https://github.com/duckdb/duckdb/pull/30999) · wangyifan20080208 | glibc 的浮点 cbrt 对相邻输入可因舍入非严格保持非递减，错误的统计推导会导致误裁剪或异常。移除不成立的优化器假设。 |
| 20:14 | [#30897 Parquet 弃用 min/max 统计回移](https://github.com/duckdb/duckdb/pull/30897) · narainm | 合入 **v2.0-cyanoptera** 分支，避免错误使用旧统计的排序语义；另外处理无符号边界反序。不是 main 合并或新稳定发行版。 |
| 20:18 | [#30992 窗口分区函数去重](https://github.com/duckdb/duckdb/pull/30992) · briansuchy | 逐窗口统计分区函数，避免重复表达式让过滤器错误下推穿过不适用的窗口。 |
| 20:26 | [#30883 CTE 去相关重写](https://github.com/duckdb/duckdb/pull/30883) · zaidrain06 | 合入 **v2.0-cyanoptera**，修复特定优化器配置下相关 UNNEST 的空节点访问和绑定重映射。 |
| 20:29 | [#30984 VARIANT 中 TIMETZ 比较](https://github.com/duckdb/duckdb/pull/30984) · DinosL | 统计排序与比较器排序不一致时，不沿用不可靠范围；避免错误常量折叠。 |
| 22:42 | [#30775 未知 Parquet LogicalType 的统计](https://github.com/duckdb/duckdb/pull/30775) · KathirK12 | 对新版写入器提供而读端不认识的逻辑类型保留物理读取，但将统计标为未知，避免误裁剪；页索引路径同样覆盖。 |
| 23:46 | [#30776 DML CTE 中部分聚合下推](https://github.com/duckdb/duckdb/pull/30776) · kevintruong | 不用同一语句被 CTE/trigger 修改的表的旧统计证明表达式不会抛错，保留确实安全的聚合下推。 |

### 新提案：按需读取、跳过、解码

以下均为当前 open；数字来自作者或审查的特定负载，未在本日报独立复测。

- **[#30994 LIST Skip 与 DELTA_FOR 跳过](https://github.com/duckdb/duckdb/pull/30994) · dentiny，04:54 新建。** 去掉仅为最后一个 offset 而构造的中间向量，并按批次解包 delta。08:29 UTC+8 [复审](https://github.com/duckdb/duckdb/pull/30994#pullrequestreview-6538285499)报告大量跳过嵌套 LIST 的 ARM 样例 35.6→16.7ms，无阻塞，建议加入永久基准。
- **[#30995 稀疏 LIST 子元素扫描](https://github.com/duckdb/duckdb/pull/30995) · dentiny，06:23 新建。** 只扫描选中 parent 所需的 child ranges，而不是解码整个 child vector 再切片。作者长列表、0.78% 选择率查询 10.683→0.761ms（14.04×）；10:57 [复审](https://github.com/duckdb/duckdb/pull/30995#pullrequestreview-6539405474)指出短列表且保留多数行时反而明显变慢，仍有性能阻塞。
- **[#30997 ALP 压缩列稀疏选择下推](https://github.com/duckdb/duckdb/pull/30997) · dentiny，06:55 新建。** 从压缩数据直接取需要的值，对高选择性过滤节省解码；作者四列 DOUBLE 点选 12.109→4.306ms（2.81×）。12:47 [复审](https://github.com/duckdb/duckdb/pull/30997#pullrequestreview-6540175773)指出含异常值的普通浮点列、保留约 10%–50% 行时可慢至 1.9 倍，决策阈值还需优化。
- **[#31006 NULL filter 只读有效性](https://github.com/duckdb/duckdb/pull/31006) · dentiny，14:30 新建。** 当过滤只需要 validity 时不解码整个嵌套值；作者 FLOAT[32] 的 IS NULL 特定单线程计数样例 91.264→0.411ms，STRUCT 31.625→1.906ms。18:51 [复审](https://github.com/duckdb/duckdb/pull/31006#pullrequestreview-6543701834)指出普通列少量 NULL 时有额外开销，默认远程预取仍可能读取全列，部分 IS NOT NULL 计数并未走快路径，不能将 222× 当成普遍或 S3 端到端速度。
- **[#31020 LIST<STRUCT> 子字段裁剪](https://github.com/duckdb/duckdb/pull/31020) · dentiny，18:45 新建。** 将 list_transform/list_extract/UNNEST 等表达式真正需要的 struct 字段推到扫描；作者单线程 native unnest 35.335→3.985ms（8.87×）。23:57 [复审](https://github.com/duckdb/duckdb/pull/31020#pullrequestreview-6547527636)确认部分读取更快，但指出 Parquet 多字段读取错误、同级 STRUCT 字段的索引/过滤/排序性能退化及测试失败，未达合并条件。
- **[#31014 Parquet DELTA_BINARY_PACKED 直解码](https://github.com/duckdb/duckdb/pull/31014) · dentiny，17:33 新建。** 直接解码到目标 vector，零宽 miniblock 快路径减少重复工作；作者 1678 万顺序 INTEGER 单线程 9.527→3.616ms（2.63×）。20:52 [复审](https://github.com/duckdb/duckdb/pull/31014#pullrequestreview-6545078114)无阻塞，但普通时间戳暂未充分受益，回归基准仍有缺口。
- **[#31012 稀疏 prefix range filter 查询](https://github.com/duckdb/duckdb/pull/31012) · Liuzw1998，16:47 新建。** 先查边界字，并对长空白区域使用位图摘要。21:15 [复审](https://github.com/duckdb/duckdb/pull/31012#pullrequestreview-6545385284) ARM 特定 join 20.9→1.4ms；后续阈值调整、测试补充发生在截点之后，不能将不同版本的基准混为一谈。
- 另有 dentiny 的 [#31000 ARRAY 子列直接 FetchRows](https://github.com/duckdb/duckdb/pull/31000)、[#31001 NULL parent 跳过 ARRAY 子列](https://github.com/duckdb/duckdb/pull/31001)、[#31004 DICT_FSST 压缩热路径](https://github.com/duckdb/duckdb/pull/31004)、[#31029 DICT_FSST 解码缓冲](https://github.com/duckdb/duckdb/pull/31029)、[#31018 浮点转整数两阶段快路径](https://github.com/duckdb/duckdb/pull/31018)，以及 leviathan0992 的 [#31019 ALP-RD 字典搜索提前结束](https://github.com/duckdb/duckdb/pull/31019)。这些都是当天新建、尚未合并的选择性优化。

### 架构与待解决问题

- **[#31003 原生表 SORTED BY 键绑定](https://github.com/duckdb/duckdb/pull/31003) · p1p1bear，11:22 新建，open。** 将 #29905 拆分为小 PR；当前仅绑定排序键、解析物理列和重绑定表达式，固定 ASC NULLS LAST。排序写入、开启原生表声明及 vacuum 重聚类仍未实现。16:41 [复审](https://github.com/duckdb/duckdb/pull/31003#pullrequestreview-6542252309)发现会话配置改变后重绑定问题；16:53 [Maxxen 的讨论](https://github.com/duckdb/duckdb/pull/31003#issuecomment-8180067321)提出物理存储与目录/上下文解耦的方向，但这只是架构讨论，不是承诺。
- **[#31022 CSV 18 项修复合并提案](https://github.com/duckdb/duckdb/pull/31022) · pdet，19:28 新建，open。** 明确替代昨天关闭的 #30962–#30979，逐提交对应测试，覆盖并行缓冲边界、空行、浮点、投影与多字节分隔符。截点后[审查](https://github.com/duckdb/duckdb/pull/31022#pullrequestreview-6551014160)指出若干正确性阻塞；不要与已合并的 #30805 解析性能优化混淆。
- **[#31023 事务内 ORDER BY OFFSET 裁剪](https://github.com/duckdb/duckdb/pull/31023) · LymJason，19:32 新建，open。** 当已提交和事务本地行组共存时，相同 row_group_offset 不能对两个扫描器重复扣除。暂时禁用该情况下的 offset pruning；23:40 [复审](https://github.com/duckdb/duckdb/pull/31023#pullrequestreview-6547293298)无阻塞但指出大量 OFFSET 加一条未提交行会显著变慢。
- **[#31025 多执行器测试接口](https://github.com/duckdb/duckdb/pull/31025) · carlopi，20:43 新建，open。** 建立供不同执行契约测试的基础设施，不等于新增生产执行引擎；截点后审查对新 C 接口结果验证提出阻塞。
- **[#31033](https://github.com/duckdb/duckdb/pull/31033)、[#31034](https://github.com/duckdb/duckdb/pull/31034) Lambda 表达式内部表示** · Automeowton，临近窗口末尾新建、open。前者统一 lambda body 的唯一持有位置，后者以上者为基础保留参数和捕获引用的语义信息，需分开审查，尚未合并。
- **跟进 [#30928](https://github.com/duckdb/duckdb/pull/30928) TIMESTAMP_NS** · Man1ac-1773，open。03:22 作者更新合并共享时间截断 helper，06:23 [复审](https://github.com/duckdb/duckdb/pull/30928#pullrequestreview-6537288420)无阻塞，但旧表达式索引在新语义下可能漏读或删除失败，反向版本兼容也存在问题；如何记录索引键计算语义尚待维护者决定。不是稳定版修复。
- **跟进 [#30953](https://github.com/duckdb/duckdb/pull/30953) 字典字符串复制、[#30985](https://github.com/duckdb/duckdb/pull/30985) 顺序聚合内存预算。** 两者仍 open。前者 13:45 复审指出低基数字符串读取 CPU 时间可翻倍，后者 14:47 复审指出 Hash Zero 夜间测试问题。后者截点后有新 revision 处理下游串行化退化，前日报引述的 49.73→7.57s 是较早修订的作者数据，最新 head 未重测该基准。

## 官方博客

12 月 29 日：[韩国 DuckDB 社区 2027 年路线与活动计划](https://duckdb.org/2026/12/29/duckdb-korea-community-roadmap-2027.html)，JuSun Lee。社区计划从 2027 年 1 月 30 日起举办每周线上交流、每季度首尔线下工作坊，并于 5 月、11 月举办混合形式技术会议；2026 年首次会议约 50 人参加。值得关注其从经验交流到动手实践再到技术会议的组织方式，便于拓展地区用户反馈和实践分享。这是用户组计划，不是 DuckDB 内核发布日程。

## 方向观察（推测）

今天一系列提案显示，减少无用数据访问和解码正成为重要优化切入点：嵌套列只读必需字段、压缩列只解码匹配行、按有效性判断过滤，与减少短查询固定分配相互补充。但越稀疏越有利并非绝对：LIST 长度、ALP 异常值、预取、选择率、矢量大小及 MVCC 都会改变成本。应先保证语义和完整的 fallback，再用不同选择率与数据分布衡量真实端到端收益。SORTED BY 则仍处绑定阶段，这些不能直接推导为官方存储路线图。

## 覆盖与限制

GitHub 搜索窗口内新建 41 个、合并 35 个 PR（包含维护分支），按两个子窗口查询得到当前 updated_at 落在窗口内 105 个 PR，与新建及合并有重叠；更新后又在截点外变化的 PR 不一定出现在这一快照中。对重点 PR 查证详情与讨论，并区分截点后的状态。官网文章与 Atom feed 一致。性能数据为作者或审查提供，没有独立运行这些 PR 的 benchmark；主线或维护分支合并不等于已发布到稳定版。
