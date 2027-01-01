---
title: "DuckDB 日报 · 2026-12-31：运行时过滤、WAL 批处理和时间谓词裁剪合并"
date: 2026-12-31 12:00:00 +0800
description: "运行时过滤调度、Hash Join 内存生命周期、稀疏 DELETE WAL、纳秒时间谓词及 Parquet 字典优化进入 main，新提案关注写入、DDL 并行与小查询固定开销。"
coverage_date: "2026-12-31"
---

**覆盖窗口：** 北京时间 2026 年 12 月 31 日 00:00 至 2027 年 1 月 1 日 00:00（左闭右开），即 UTC 12 月 30 日 16:00 至 12 月 31 日 16:00。实际核查时间为 2027 年 1 月 1 日 09:04 左右（北京时间）。状态截至核查时，窗口之后的进展单独注明。

## 今日速览

- Join runtime filter 改为等待 build 完成而非整条双阶段流水线结束；稀疏范围位图、纳秒时间谓词裁剪与 Parquet 字典解码优化也进入 main。
- WAL 稀疏 DELETE 批处理、事务锁开销削减、Hash Join 及时释放已扫描哈希表合并，补强写入与执行的资源效率。
- 新提案尝试 Parquet 行组偏移预计算、ALTER TYPE 并行重写、SEMI/ANTI JOIN 极值改写，以及 PREPARE/小语句优化；性能数据可观，但多项仍有评审限制。

## 已合并的重点 PR

### 查询优化、执行和存储扫描

| PR / 作者 | 北京时间合并 | 变化与意义 |
|---|---|---|
| [#30896](https://github.com/duckdb/duckdb/pull/30896) · Mun09 | 12 月 31 日 19:46 · main | 把 runtime filter 依赖挂在 join 基础 pipeline 的 FINISH，注册 IE_JOIN 为生产者，避免 ASOF/IE_JOIN 将 probe 也纳入 build 阶段。作者示例中，位于 GROUP BY 下的 probe 扫描由输入 20 万行降到 105 行；这是该合成计划的行数，不是普遍加速比。 |
| [#31012](https://github.com/duckdb/duckdb/pull/31012) · Liuzw1998 | 19:56 · main | 稀疏前缀范围过滤先查边界 word，再用二级位图跨过空区域；作者早期两步测试长空区间 28.76→1.223ms，约 23.5 倍，均匀键几乎不变，之后 admission 阈值有所调整。 |
| [#30124](https://github.com/duckdb/duckdb/pull/30124) · dentiny | 23:46 · main | MonotonePreimageRule 扩展到 128-bit integer 和 TIMESTAMP_NS，允许从单调表达式生成原始列的范围谓词。作者 50 万行含负无穷 TIMESTAMP_NS 的 year=2060 例子从扫描 4/5 行组变成 1/5，报告 10.5→2.5ms。 |
| [#30654](https://github.com/duckdb/duckdb/pull/30654) · anhphanmd | 20:06 · main | RIGHT/FULL/RIGHT_SEMI/RIGHT_ANTI hash join 扫完 build 侧即释放 hash table；若物化字典仍引用其字符串，则继续持有表和内存 reservation，避免过早释放或将实际占用的内存重复授给后续 join。作者在 TPC-DS Q78 SF100、10GB 限制中观察到旧行为 OOM。 |
| [#29622](https://github.com/duckdb/duckdb/pull/29622) · bbg12345 | 21:11 · main | Parquet DictionaryDecoder 混合 NULL definition group 用 SWAR 批量计算有效值计数，不改变全有效路径；作者 Arm Neoverse-N2 单线程 50% 随机 NULL、max_define=1 的 2048 行解码微基准 0.666→0.384ns/行（约 42% 降幅），全有效几乎不变。 |
| [#31047](https://github.com/duckdb/duckdb/pull/31047) · Liuzw1998 | 18:33 · main | 字典 VARCHAR flat 物化从逐行改字符串指针变为每个字典项改一次再 gather；昨天提及的 Xeon 单核微基准 6.066→1.906µs（10 项、9 项引用、256B），独立于尚开放的 #30953。 |
| [#31029](https://github.com/duckdb/duckdb/pull/31029)、[#30800](https://github.com/duckdb/duckdb/pull/30800) · dentiny | 21:28 / 23:10 · main | DICT_FSST 去掉长度/偏移缓冲的重复清零；稀疏 ColumnData::SelectVector 延迟 pin 未命中 segment、用栈重定位小 selection。两者减少压缩字符串扫描中的额外工作。 |

### 写入、恢复与资源管理

- **[#30747](https://github.com/duckdb/duckdb/pull/30747) · dentiny，23:18 合并 main。** 顺序相邻且同表的 DELETE_TUPLE WAL 条目可以合批，使用已有条目格式。作者 102.4 万行表跨 500 个向量各删一行的场景，WAL 从 27,594 B 降到 4,143 B（约 85%），总条目 503→4；控制组连续密集删除基本无变化。
- **[#30792](https://github.com/duckdb/duckdb/pull/30792)、[#30600](https://github.com/duckdb/duckdb/pull/30600) · dentiny，23:59 / 22:21 合并 main。** 前者从事务 commit/rollback 热路径消减多余全局锁；作者 16 线程单行 INSERT 吞吐 58,331→63,785 QPS（约 +9.35%）。后者把 DuckTransaction/LocalStorage 分配移出事务锁，并在成功加入活跃事务后才调整可见性下界，避免分配失败时状态不一致。
- **[#30790](https://github.com/duckdb/duckdb/pull/30790)、[#30718](https://github.com/duckdb/duckdb/pull/30718) · dentiny，22:45 / 22:32 合并 main。** WAL 序列化按需初始化及缓存选项；索引 bind 时等待线程不再忙等消耗 CPU。另有 [#30835](https://github.com/duckdb/duckdb/pull/30835)（同作者，22:57 合并）减少碎片化 ART 固定大小 buffer 的位图重复扫描，以及 [#31055](https://github.com/duckdb/duckdb/pull/31055)（21:39）避免不可扫描索引的无用 key 重写及行 ID 缓冲分配。
- **[#30852](https://github.com/duckdb/duckdb/pull/30852)、[#30793](https://github.com/duckdb/duckdb/pull/30793) · dentiny，23:30 / 21:49 合并 main。** 短内联字符串和 NULL 不再先创建 StringHeap；可复用字典采用进程内计数 ID 避免生成随机 UUID。另有 [#30717](https://github.com/duckdb/duckdb/pull/30717)（20:18）复用 VALUES 表达式 executor、[#30651](https://github.com/duckdb/duckdb/pull/30651)（22:10）缓存 HLL 基数估计，以及 [#30806](https://github.com/duckdb/duckdb/pull/30806)（21:59）减少 AdaptiveFilter 熵源和时钟开销。

### 正确性及兼容性

- [#31035](https://github.com/duckdb/duckdb/pull/31035) · baisiqi6，17:02 合并 main：修正按百分比 reservoir sample 尾部不足整批时未正确采样的问题；同作者 [#31049](https://github.com/duckdb/duckdb/pull/31049)（18:20）清除 ICU strptime 复用日历上的旧显式 UTC/DST 偏移。
- [#30055](https://github.com/duckdb/duckdb/pull/30055) · rutb327，19:24 合并 main：Parquet 折叠 LIST/MAP group 时保留外层 group field ID，修复按 schema field ID 读取两层 LIST 全变 NULL 的问题。
- [#30833](https://github.com/duckdb/duckdb/pull/30833) · kevintruong，18:15 合并 main：嵌套值 JOIN 普通大小比较尊重顶层 SQL NULL；[#29798](https://github.com/duckdb/duckdb/pull/29798) · nams1570（21:03）限制 column binding 替换作用域，修复 RIGHT JOIN 关联子查询内部报错。
- **维护分支：** [#31071](https://github.com/duckdb/duckdb/pull/31071) · carlopi（17:08），更新 v2.0-cyanoptera 的 AWS 扩展 pin 并增加 SDK call 与模型 introspection autoload 入口；[#30065](https://github.com/duckdb/duckdb/pull/30065) · JelteF（18:52），修复 common subplan 替换后 delim join 残留 projection map。均已合入 v2.0-cyanoptera，不意味着已发布稳定版。

## 新提案与实质评审进展

### 数据湖读取与查询优化

- **[#31079](https://github.com/duckdb/duckdb/pull/31079) · priyankn，12 月 31 日 03:06 新建，open。** 每次读取 Parquet 行组时累加前序行数的重复计算改为一次性预计算偏移。作者 -O1/assertions、单线程 10 万个单行 row group 的 SUM 查询为 24.5→3.9s；[当天 10:09 评审](https://github.com/duckdb/duckdb/pull/31079#pullrequestreview-6569164130)独立测得 6.8→1.4s，无阻塞。Top-N 部分统计路径仍重复求偏移；不是常规大小行组或真实 S3 上的结论。
- **[#31075](https://github.com/duckdb/duckdb/pull/31075) · minhh-nguyen，12 月 31 日 00:52 新建，open。** 单个不等式 SEMI/ANTI JOIN 在满足类型、稳定性、错误语义等条件时，将右侧化简为 MIN/MAX，无须整体排序。作者 macOS reldebug 示例 147→2ms。窗口内 [16:14 评审](https://github.com/duckdb/duckdb/pull/31075#pullrequestreview-6571943375)报告小左侧及递归 CTE 退化；窗口后 [1 月 1 日 00:23 复评](https://github.com/duckdb/duckdb/pull/31075#pullrequestreview-6576277500)确认两项退化已解决，无阻塞，但空左侧错误行为与长链 CTE 规划尚有建议。
- **[#31089](https://github.com/duckdb/duckdb/pull/31089) · minhh-nguyen，12 月 31 日 03:16 新建，open。** DECIMAL SQL 返回类型不变，统计推断允许时用 64 位运算。此前窄化类型的乘法溢出阻塞已修复；[当天 15:31 复评](https://github.com/duckdb/duckdb/pull/31089#pullrequestreview-6571603748)无阻塞，1000 万行单线程 SUM 表达式 127→52ms；仍有 widening cast 优化空间。
- **[#31093](https://github.com/duckdb/duckdb/pull/31093) · dentiny，12 月 31 日 06:19 新建，open。** 聚合分区与深 OFFSET 裁剪尝试利用包含实际值的保守 min/max bounds，不强制端点精确。[当天 09:03 评审](https://github.com/duckdb/duckdb/pull/31093#pullrequestreview-6568571804)认为 COUNT/MIN/MAX 部分可独立推进，但 OFFSET 与删除、未提交插入及并发 checkpoint 组合仍会导致错结果；当前阻塞。
- [#31106](https://github.com/duckdb/duckdb/pull/31106)、[#31107](https://github.com/duckdb/duckdb/pull/31107)、[#31108](https://github.com/duckdb/duckdb/pull/31108) · dentiny，12 月 31 日 09:57 / 10:13 / 11:28 新建，均 open。分别扩展字符串 range zonemap ALWAYS_TRUE、连续小 segment 与 validity segment 跳过、DELTA_FOR 小批栈 gather。前两者评审无阻塞但解压/prefetch 仍有限；第三项 [15:06 评审](https://github.com/duckdb/duckdb/pull/31108#pullrequestreview-6571438743)发现 GCC 13 低选择性 SMALLINT/INTEGER scan 慢 15–17%，阻塞。
- Iceberg 后续：[#31054](https://github.com/duckdb/duckdb/pull/31054) · hsuchenc（维护分支，12 月 31 日 15:05 [复评](https://github.com/duckdb/duckdb/pull/31054#pullrequestreview-6571431488)），reader 替换必须发生在默认初始化前，否则可能丢失过滤；仍 open。作者报告部署扩展 CI 失败但其他检查通过。[#31062](https://github.com/duckdb/duckdb/pull/31062) · Tmonster（main，22:23 [复评无发现](https://github.com/duckdb/duckdb/pull/31062#pullrequestreview-6575035667)），空 ETag 与未知 ETag 区分的 stat 测试已补齐，仍 open；未独立测试新的 Avro commit。
- [#31003](https://github.com/duckdb/duckdb/pull/31003) · p1p1bear（12 月 31 日 19:49 [复评](https://github.com/duckdb/duckdb/pull/31003#pullrequestreview-6573751802)，open）修复先前 SORTED BY key 绑定阻塞，仍有 collation/cast 扩展变化需处理；没有 SQL 语句已使用该代码，尚不能当作原生聚簇表功能。

### 写入、DDL 和内存生命周期

- **[#31124](https://github.com/duckdb/duckdb/pull/31124) · dentiny，12 月 31 日 19:31 新建，open。** ALTER COLUMN TYPE 按 row group 并行转换，保持结果行顺序，复用线程缓冲。作者 8 线程、400 万 INTEGER→VARCHAR 58.506→9.391ms（6.23 倍）。[当日 23:45 评审](https://github.com/duckdb/duckdb/pull/31124#pullrequestreview-6575918186)无阻塞但指出并发 UPDATE 与 ALTER 已有丢更新竞态可能更易出现，不宜将性能提升等同于并发语义已解决。
- [#31118](https://github.com/duckdb/duckdb/pull/31118) · dentiny，16:52 新建，open。WAL 回放跳过不必要的事务局部 index 和重复 DELETE fetch；作者 1000 个主键/唯一键单行 DELETE 事务 replay 15.098→6.699ms。[22:36 评审](https://github.com/duckdb/duckdb/pull/31118#pullrequestreview-6575185654)验证对比数据一致、索引表回放减少 18–61% 时间，但新外键回归测试本身失败，仍阻塞。
- [#31104](https://github.com/duckdb/duckdb/pull/31104) · dentiny，09:16 新建，open。对失序 row ID 的 DELETE 做批内排序，降低行组查找、锁和 undo 边界开销；[15:07 评审](https://github.com/duckdb/duckdb/pull/31104#pullrequestreview-6571441775)50 万行 join-driven delete 125→47ms，但在 1000 万行无收益、小表大 source 退化约 4 倍。另有 [#31125](https://github.com/duckdb/duckdb/pull/31125)（19:53 新建，open）轻量更新排序 staging，[23:28 评审](https://github.com/duckdb/duckdb/pull/31125#pullrequestreview-6575747922)低 operator_memory_limit 退化阻塞。
- [#31133](https://github.com/duckdb/duckdb/pull/31133)、[#31122](https://github.com/duckdb/duckdb/pull/31122) · dentiny，21:22 / 19:11 新建，open。ART 构建尝试对行组键范围严格不重叠的表跳过全局排序；作者 500 万 ascending BIGINT、4 线程、160MB 限制 97.96→57.97ms，峰值 RSS 348.1→124.0MB，窗口后评审仍有测试和组内乱序退化阻塞。ART range scan 尝试一次 pin 连续 inlined leaves；[22:17 评审](https://github.com/duckdb/duckdb/pull/31122#pullrequestreview-6574973924)报告范围扫描 1.5–4 倍，但生成代码编译阻塞。
- [#31097](https://github.com/duckdb/duckdb/pull/31097)、[#31099](https://github.com/duckdb/duckdb/pull/31099) · carlopi，06:37 新建，open。前者让压缩 FSST 字符串结果固定其实际读取的 block；[评审](https://github.com/duckdb/duckdb/pull/31097#pullrequestreview-6569806870)指出默认 DICT_FSST 仍需独立修复。后者修复释放最后一个 BlockHandle 与 DETACH 并发的生命周期问题，[评审](https://github.com/duckdb/duckdb/pull/31099#pullrequestreview-6569674509)无阻塞，建议增强测试覆盖。
- [#31100](https://github.com/duckdb/duckdb/pull/31100) · dentiny（12 月 31 日 07:00 新建，open），避免只有两个磁盘 metadata block 时反复整库 checkpoint metadata compaction。作者冷热表重开后 checkpoint 合成测试 2.025→0.508ms；[评审](https://github.com/duckdb/duckdb/pull/31100#pullrequestreview-6569975998)两个慢测失败及空间回收权衡，阻塞。

### 小查询固定开销和构建

- sebastiaan-dev 同日 22:05–22:15 新建 [#31140](https://github.com/duckdb/duckdb/pull/31140)（简单 SELECT * 直接绑定）、[#31141](https://github.com/duckdb/duckdb/pull/31141)（PREPARE 不再启动完整 executor）、[#31142](https://github.com/duckdb/duckdb/pull/31142)（无子查询时跳过 decorrelation 等 pass）、[#31143](https://github.com/duckdb/duckdb/pull/31143)（常量行无额外优化选择时跳过 pass）、[#31144](https://github.com/duckdb/duckdb/pull/31144)（MERGE INTO action 按需求启动任务）。均 open，复评在窗口后：PREPARE 特定 8 线程测试耗时减少 46–59%，但取消语义尚有建议；其余评审报告局部收益，不代表所有 SQL 低延迟加倍。
- [#31148](https://github.com/duckdb/duckdb/pull/31148) · carlopi，23:35 新建，open。AWS 扩展 main 已吸收携带 patch；core 提案更新 pin 并删除已冗余 patch，不同于上面的维护分支 merge。smvv 同日另开多项编译依赖缩减：[#31130](https://github.com/duckdb/duckdb/pull/31130) 拆大 unity group、[#31147](https://github.com/duckdb/duckdb/pull/31147) 缩减 ExpressionBinder 传播（作者 696 个 compile command 中 dependents 144→44）；仍为开源开发构建效率提案。

## 官方博客

[官网文章列表](https://duckdb.org/news/) 与 [Atom feed](https://duckdb.org/feed.xml) 未发现 12 月 31 日新文章，最新仍是 12 月 29 日 JuSun Lee 的[韩国社区 2027 活动规划](https://duckdb.org/2026/12/29/duckdb-korea-community-roadmap-2027.html)。

## 方向观察（推测）

今天尤其值得关注三件事：让 runtime filter 可在准确的流水线边界生效、降低小事务与 WAL 回放固定成本，以及让列式扫描尽可能不做重复的行组、字典和位图处理。#30896 与 #31012 是互补的调度/查找优化；#30747 与尚开放的 #31118 分别处理 WAL 写入和回放，不能将各自加速比直接相乘。另一个趋势是 PREPARE、简单 INSERT/VALUES 等轻量路径的固定开销持续被削减。但多项 DDL、并发扫描与 OFFSET 提案仍有正确性/兼容性或内存退化问题，这些是社区工作方向的推测，不是官方承诺。

## 覆盖与限制

GitHub 公开检索返回 71 个新建 PR、40 个合并 PR（38 个 main、2 个 v2.0-cyanoptera）、159 个当前 updated_at 落入窗口的 PR（分段 45/46/26/42，去重后 159）；集合重叠，当前更新时间快照不等于历史事件完整集合。针对重点 PR 阅读详情与公开讨论，区分窗口后复评；性能均为公开作者/评审在特定环境的测试，本站未独立复现。已合并不等于发布到稳定版。
