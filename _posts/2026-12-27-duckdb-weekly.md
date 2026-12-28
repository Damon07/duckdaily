---
title: "DuckDB 周报 · 2026-12-21 至 2026-12-27：向量化执行、并行内存与湖仓扩展"
date: 2026-12-27 12:00:00 +0800
description: "固定时间桶计算与扩展连接重排进入 main，检查点恢复及 DuckLake 兼容取得进展；UNION 聚合内存、LIMIT 下推与 Parquet 错误恢复继续评审。"
coverage_date: "2026-12-27"
permalink: /weekly/2026/12/27/
---

**覆盖窗口：** 北京时间 2026-12-21（周一）00:00 至 12-28（周一）00:00，不含终点；UTC 2026-12-20 16:00 至 12-27 16:00。核查时间：北京时间 2026-12-28 09:02。

## 本周速览

- **计算与优化：** 常量固定宽度 time_bucket、Lambda 统计传播、扩展算子 Join 重排合入 main；复杂查询的 LIMIT 提示与运行时过滤、UNION ALL 执行状态改进仍开放。
- **原生存储：** 检查点待写对象生命周期、元数据压实、序列恢复、ART 写放大和 ALP 解压复制均有已合并的修复；并行 vacuum 与语句级行组快照仍待合并。
- **生态与 I/O：** DuckLake pin 追上分支、标签和 REST catalog 支持的上游版本，HTTP 响应交付统一；两篇官网案例展示嵌入式引擎在本地分析及 agent 数据基础设施的不同角色。

本周公开搜索返回 211 个新建和 89 个合并 PR（集合可重叠，含维护分支）。以下按机制归类、去重，区分**合入 main**、**维护分支合入**与**开放提案**，而非把逐日标题重新排列。

## 1. 查询处理：从逐行计算到批次与计划级优化

| 进展（原始 PR / 作者） | 周内事件及状态 | 为什么值得关注 |
| --- | --- | --- |
| [#30542 time_bucket 批次级预计算](https://github.com/duckdb/duckdb/pull/30542) · leviathan0992 | 24 日 19:26 合入 main | 固定宽度、常量 origin 的换算和余数计算从逐行提升至 chunk 级。[合并前 AArch64 单线程评审](https://github.com/duckdb/duckdb/pull/30542#pullrequestreview-6410713816)的 2,000 万行测试：普通桶计算 0.58→0.14s（约 4.1×），含 GROUP BY 0.69→0.25s（约 2.8×），变化 offset 1.23→0.99s。并不涵盖所有 interval 和 temporal 类型。 |
| [#30541 Lambda 统计传播](https://github.com/duckdb/duckdb/pull/30541) · Automeowton | 22 日 20:20 合入 main | 让 Lambda 参数和捕获变量的统计进入函数体，ASCII substring 可避免反复扫描前缀。作者 64MB ASCII 按 1,024 段切分的专项测试 4.28→0.05s；非通用字符串或 Unicode 加速。 |
| [#30739 扩展逻辑算子参与外围 Join 重排](https://github.com/duckdb/duckdb/pull/30739) · Dtenwolde | 24 日 22:10 合入 main | 扩展算子作为不可穿越的独立关系保留其语义，外围 Join 仍可排序。作者 DuckPGQ 特定图路径查询消除大量笛卡尔积，2.216→0.008s，属于极端错误计划改善而非普遍倍数。 |

**仍在评审的时序工作。** [#30102](https://github.com/duckdb/duckdb/pull/30102)（Damon07，open）是与 #30542 不同的路径：由统计建立桶字典并向下游返回 dictionary/constant vector，以减少聚合处理；[作者 25 日的公开基准](https://github.com/duckdb/duckdb/pull/30102#issuecomment-8053858609)报告对已经含 #30542 的 main，60M 行 grouped aggregation 的 24 个配置为 1.78–6.30×。不能将两项倍数简单相乘。相同 head 的[评审](https://github.com/duckdb/duckdb/pull/30102#pullrequestreview-6507370687)仍报告负无穷与下游日期部分统计组合的正确性问题，未合并。

[#30928](https://github.com/duckdb/duckdb/pull/30928)（Man1ac-1773，open）27 日新建，处理 TIMESTAMP_NS 的 DATE/TIME、date_trunc 跨日舍入及不可表示的谓词边界，周内新增 S/MS 重载解决过窄转换，CI 变绿；**窗口后** [28 日 05:17 精确 head 评审](https://github.com/duckdb/duckdb/pull/30928#pullrequestreview-6523806914)无阻断项，但现有 v2.0 表达式索引兼容仍需维护者决策，time_bucket 类似问题不在本 PR 范围。[#30124](https://github.com/duckdb/duckdb/pull/30124)、[#30131](https://github.com/duckdb/duckdb/pull/30131)（dentiny，均 open）扩展单调函数原像改写至宽整数、纳秒时间戳和多参数函数，27 日的评审确认已处理部分 NULL/异常边界；[#28350](https://github.com/duckdb/duckdb/pull/28350)（PeterVanHolland，open）给 ICU 时区函数补统计回调，最新周内评审的转换开销回到 main 水平，DuckLake 文件剪枝未验证。

## 2. 执行引擎：限制真正活跃的资源，而不只限制线程

- [#30615 plain LIMIT 下推](https://github.com/duckdb/duckdb/pull/30615)（carlopi，21 日新建，**open**）：把常量 LIMIT/OFFSET 作为扫描提示，保留上层 LIMIT 保义；早期样例 Parquet LIMIT 10 领取行组 256→1，无过滤多文件可在可靠行数满足后停止继续打开。读取器内部过滤、删除或动态过滤无法准确计数时保守禁用。24 日[评审](https://github.com/duckdb/duckdb/pull/30615#pullrequestreview-6490399949)认定先前少返回行的阻断项已修复，湖仓扩展仍未实跑。已合入的 [#30754](https://github.com/duckdb/duckdb/pull/30754)（RecurseAndDesist，24 日）则保证复制扫描算子时保留已裁剪文件列表，是不同问题。
- [#30896 运行时连接过滤调度](https://github.com/duckdb/duckdb/pull/30896)（Mun09，26 日新建，**open**）：让复杂连接的过滤在基础 pipeline build finish 而非整个 MetaPipeline COMPLETE 后生效；IE_JOIN 纳入过滤生产者，构造示例进入 GROUP BY 的行数从 200,000→105。27 日[评审](https://github.com/duckdb/duckdb/pull/30896#pullrequestreview-6515690862)无发现，但尚缺回归基准覆盖。
- [#30704 多分支 UNION ALL LocalSinkState 复用](https://github.com/duckdb/duckdb/pull/30704)（krleonid，22 日新建，**open**）：将符合条件的局部状态停放、传递给下一个分支，避免海量小排序段和分组状态反复合并。周中发现大分支性能回退，后来改用状态实际持有行数而非估算；25 日的[复测](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6503691059)在大分支排序上将旧版本 0.75s 修回 0.36s（main 0.35s），之后 [26 日评审](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6510279404)无新发现。并没有减少所有 pipeline 调度成本。
- [#30840 UNION 聚合扫描任务准入](https://github.com/duckdb/duckdb/pull/30840)（kevintruong，25 日新建，**open**），替代同日关闭未合入的 [#30050](https://github.com/duckdb/duckdb/pull/30050)。共享 hash aggregate 的扫描任务持有 slot 直到完成，防止并行线程数有限但大量休眠任务保留状态；26 日[评审](https://github.com/duckdb/duckdb/pull/30840#pullrequestreview-6514095647)确认 JOIN 和子查询额外依赖场景的 OOM 用例也通过。然而模拟 50ms 读取延迟的 64 个小 Parquet 文件在 2 线程下 3.4→4.9s，说明任务数预算并不是内存字节预算，远端读取延迟可能带来代价。注意核查时已进入下一周的描述更新。
- [#30654 Hash Join 生命周期](https://github.com/duckdb/duckdb/pull/30654)（anhphanmd，21 日新建，**open**）：适用内存 Join 在源端完成后及时释放哈希表，仍被输出字典引用时同时保留表及 reservation。24 日[评审](https://github.com/duckdb/duckdb/pull/30654#pullrequestreview-6484130063)核对内存预留测试，TPC-DS Q78 SF1/10 的受限内存测试通过（SF100 未复跑）。[#30851](https://github.com/duckdb/duckdb/pull/30851)（cloris-lin，open）与 [#30922](https://github.com/duckdb/duckdb/pull/30922)（kevintruong，open）处理提前终止的后续 pipeline 或空 cross product 问题，外层物化 CTE、扩展算子等边界仍需继续核实。

## 3. 存储、WAL、Parquet：正确性与减少复制并行推进

| PR / 作者 | 本周结果 | 机制与边界 |
| --- | --- | --- |
| [#29763 序列撤销记录与 WAL 状态](https://github.com/duckdb/duckdb/pull/29763) · ywelsch | 21 日合入 main | 事务持有最新序列值，在 WAL 写出读取，修复撤销缓冲区生命周期导致的恢复值异常。 |
| [#30635 检查点待写块生命周期](https://github.com/duckdb/duckdb/pull/30635) · HendrikLambert | 22 日合入 main | Pending 写入对象持有目标直到 flush/discard；避免其他异常展开误清除待写数据而仍发布引用。 |
| [#29518 检查点元数据压实](https://github.com/duckdb/duckdb/pull/29518) · carlopi | 23 日合入 main | 元数据块利用率过低时重写链，可靠同步新头部后释放旧块。作者 60 行组、60 次小删除样例 61→2 块，平均 checkpoint 5.4→6.5ms，空间与重写成本取舍。 |
| [#30612 ART vacuum 只读遍历](https://github.com/duckdb/duckdb/pull/30612) · dentiny | 22 日合入 main | 只在实际修改时标脏；作者局部删除 2% 的实验 CoW 新块 667→21，分散删除 50% 仍 96→96。 |
| [#30668 ALP/ALPRD 解压零复制](https://github.com/duckdb/duckdb/pull/30668) · dentiny | 24 日合入 main | 从已 pin 的段直接读取，部分扫描才分配临时解码缓冲。作者 double ALP 扫描状态 26,752→112B（非总内存），八列 ALPRD 聚合 16.43→14.99ms。 |
| [#30715 WAL 头部版本门槛](https://github.com/duckdb/duckdb/pull/30715) · sohamm20 | 23 日合入 main | 对 v1.4.0 及更新存储格式才写新增标识与 checkpoint iteration，作者验证 1.3.2 对相应旧格式 WAL 的读取。 |

值得跟踪的存储提案：

- ywelsch 的 [#30643](https://github.com/duckdb/duckdb/pull/30643) 与 [#30684](https://github.com/duckdb/duckdb/pull/30684) 均 open。前者固定同一语句多次扫描所使用的行组快照，后者令 insert 可与 vacuuming checkpoint 并行（限内存库或新存储格式等适用情形）。22 日 #30643 评审无发现，但25 日 [#30684 评审](https://github.com/duckdb/duckdb/pull/30684#pullrequestreview-6506483694)指出仍有依赖前者的错误结果阻断，二者未联合验证，不可将语句快照扩展为跨语句 row ID 保证。
- [#30747](https://github.com/duckdb/duckdb/pull/30747)（dentiny，open）同表稀疏删除 WAL 批处理，500 个分散删除样例 27,594→4,143B；[#30537](https://github.com/duckdb/duckdb/pull/30537)（同作者，open）向量序列化避免复制，27 日评审验证 WAL 字节相同；[#30822](https://github.com/duckdb/duckdb/pull/30822)（fastio，open）尝试直接记录 ALTER TYPE 已转换值而非重放再次求值，26 日评审确认并发事务等待的前一阻断项已解决，但旧格式及部分复杂类型仍走原路径。
- [#30853](https://github.com/duckdb/duckdb/pull/30853)（Liuzw1998，open）先发布 async 写入错误再通知回调，失败行组清理预先缓冲的 bloom filter/page index；27 日新增补充队列失败时保留上一笔完成回调。[周内评审](https://github.com/duckdb/duckdb/pull/30853#pullrequestreview-6521452969)无阻断项；28 日[后续评审](https://github.com/duckdb/duckdb/pull/30853#pullrequestreview-6522692197)确认最新 head 的回调恰好一次。真实 S3 未验证。另 [#30844](https://github.com/duckdb/duckdb/pull/30844)（sjbashir，open）通过前缀和与范围查找减少 Parquet 元数据计算；26 日[评审](https://github.com/duckdb/duckdb/pull/30844#pullrequestreview-6513347800)中的散布小页测试 0.87→0.08s，file_row_number 过滤 0.67→0.10s，读取字节不变，远程文件未验证。

## 4. DuckLake、HTTP、扩展与文件格式

- [#30722 更新 DuckLake pin](https://github.com/duckdb/duckdb/pull/30722)（PeterVanHolland，23 日 **merged/main**）：追上支持分支、标签、REST catalog 的上游 6ee71c5；删除 27 份旧补丁，恢复 50 项测试，自动加载 25 函数和 3 个设置，另有跨平台兼容补丁。新 catalog 版本 2.0-dev1 无法被旧 pin 读取，已有 1.1 lake 仍保持 1.1。配套 [#30539](https://github.com/duckdb/duckdb/pull/30539)（pdet，22 日 merged/main）修复 VARIANT 分区写出及 top-key 字典过滤等，不能直接解释为稳定 DuckLake 已发布新接口。
- [#30655](https://github.com/duckdb/duckdb/pull/30655) 与 [#30712](https://github.com/duckdb/duckdb/pull/30712)（HendrikLambert，23 日 merged/main）：核心统一流式/缓冲 HTTP 响应交付与诊断；主动结束不误触发重试，真实传输失败保留已接收元数据。HTTPFS 新回调路径为 GET，POST 的响应读取调整；不是文件系统异步读的替代。另有 [#30759](https://github.com/duckdb/duckdb/pull/30759)（carlopi，24 日 merged/v2.0-cyanoptera）维护分支 httpfs pin 更新，不能当成新稳定版发行。
- [#30657](https://github.com/duckdb/duckdb/pull/30657)（sebastiaan-dev，22 日 merged/main）Quack pin 更新，上游已吸收六份下游补丁；[#30658](https://github.com/duckdb/duckdb/pull/30658)（carlopi，23 日 merged/main）及 [#30701](https://github.com/duckdb/duckdb/pull/30701)（smvv，24 日 merged/main）拆开头文件依赖、适配固定版本 Lance/Delta 等扩展。Vortex 桥 [#30702](https://github.com/duckdb/duckdb/pull/30702)（smvv）24 日关闭未合并，[维护者说明](https://github.com/duckdb/duckdb/pull/30702#issuecomment-8030627112)它已禁用且依赖旧 API，因此不是 #29852 的前置。另 [#30620](https://github.com/duckdb/duckdb/pull/30620)（esafak，open）拟恢复 Lance CI 和更新 pin，并非正式可用版本。
- [#29132](https://github.com/duckdb/duckdb/pull/29132)（pdet，21 日 merged/main）把 Hive/Athena OpenCSVSerde 风格容错拆为独立 CSV 读取选项，默认保持严格读取；[#30556](https://github.com/duckdb/duckdb/pull/30556)（WeiWang732，24 日 merged/main）CSV/JSON COPY 增加 RETURN_STATS，可返回行数和文件字节数，减少获取写出大小的额外请求。

## 5. 官网博客与发布

- **12 月 22 日：[From Spreadsheets to Decision Intelligence: Building Ziran ADI with DuckDB](https://duckdb.org/2026/12/22/ziran-adi-duckdb.html)**。桌面本地分析软件把 DuckDB 用于 SQL、数据整理及确定性统计，Python 承担建模和因果分析，本地语言模型用于解释和建议。值得参考的是清晰分离计算与表达层，生成 SQL 仍可检查和迁移；不是证明所有分析应用都应采用同一技术栈。
- **12 月 23 日：[From SQL Bridge to Agent Infrastructure: DuckDB at Hex](https://duckdb.org/2026/12/23/hex-agent-infrastructure.html)**。Hex 4.0 用 Rust Hub 调度 Python、DuckDB 和仓库 worker，以 Arrow 缓存结果；没有 Python 代码时，SQL/分析应用不必启动 Python，独立分支并行、变更只重算受影响步骤。案例报告表存储每月处理约 8 亿查询，4 个内部应用 4–15× 提速，是整个新架构的收益而非 DuckDB 单一补丁的基准。

[官网博客索引](https://duckdb.org/news/)及 [GitHub Releases](https://github.com/duckdb/duckdb/releases)未见本周新的 DuckDB 正式稳定版，最新列出的稳定版本为 v2.0.1。已合入 main 或维护分支不等于已经包含在特定稳定版。

## 方向观察（推测）

1. **执行量与状态生命周期正在成为共同优化点。** LIMIT 提示、运行时过滤、压缩向量及 UNION 状态复用分别减少读取、行处理、复制与重复分配；延迟 I/O 的反例表明调度约束仍需适配实际负载。
2. **更细的正确性契约是性能优化的前提。** 快照、引用生命周期、NULL/异常语义、已消费的下推条件及 WAL 错误传播决定了哪些工作可以安全跳过。独立优化应验明功能语义及资源归还再衡量收益。
3. **扩展接口与嵌入式架构是持续建设方向。** DuckLake pin、Quack 更新与 HTTP 接口收敛都有实质合入，Hex、Ziran 的案例也展示了组合价值；这是基于本周公开变化的推断，不是官方路线图。

## 覆盖与限制

回读本仓库 21–27 日七篇日报（[12/21](https://damon07.github.io/duckdaily/daily/2026/12/21/)、[12/22](https://damon07.github.io/duckdaily/daily/2026/12/22/)、[12/23](https://damon07.github.io/duckdaily/daily/2026/12/23/)、[12/24](https://damon07.github.io/duckdaily/daily/2026/12/24/)、[12/25](https://damon07.github.io/duckdaily/daily/2026/12/25/)、[12/26](https://damon07.github.io/duckdaily/daily/2026/12/26/)、[12/27](https://damon07.github.io/duckdaily/daily/2026/12/27/)），按各日重新检索创建事件及整周合并事件，回查重点 PR 详情、原始评论及博客。更新事件不能从当前 updated_at 快照完整重建；周内实质讨论和关键新 head 按报告窗口归类，窗口外状态另注。GitHub Releases 网页可访问，公开 release API 请求返回 403，故版本结论以官网和发布页面为准。基准均源于作者/评审或官方案例，并未独立复跑。