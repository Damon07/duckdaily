---
title: "DuckDB 日报 · 2026-12-24：time_bucket 加速合入，扩展与扫描优化"
date: 2026-12-24 12:00:00 +0800
description: "固定时间桶计算加速与扩展算子 Join 重排进入 main；ALP 解压减少复制，多项原生扫描及 CSV 优化进入评审。"
coverage_date: "2026-12-24"
---

**覆盖窗口：** 北京时间 2026-12-24 00:00 至 2026-12-25 00:00（左闭右开），即 UTC 12-23 16:00 至 12-24 16:00。实际核查：北京时间 2026-12-25 09:06。

## 今日速览

- 固定宽度 TIMESTAMP 的 `time_bucket` 批次级预计算合入 main；评审中的特定单线程 GROUP BY 实测约 2.76 倍加速。
- 扩展逻辑算子不再阻断外围 Join 重排，多文件扫描复制也修复了丢失文件裁剪结果的问题。
- 原生列存继续削减解压、扫描、事务与小 LIMIT 的固定开销；CSV 常见值的 SWAR 解析目前仍是提案。

## 已合并：查询执行、存储与扩展

- [#30542：避免 time_bucket 对 TIMESTAMP 的重复逐行计算](https://github.com/duckdb/duckdb/pull/30542) · leviathan0992 · **merged/main，19:26**。常量固定宽度及 origin 的微秒转换与余数计算从逐行移到 chunk 级，逐行变化的 offset 重载亦受益。12 月 18 日的[自动评审](https://github.com/duckdb/duckdb/pull/30542#pullrequestreview-6410713816)报告 AArch64、单线程、2,000 万行、7 次中位数：普通 5 分钟桶 0.58→0.14 秒（约 4.1 倍），原 PR 的 GROUP BY 0.69→0.25 秒（约 2.76 倍），逐行 offset 1.23→0.99 秒。前者不是端到端聚合加速。该优化不覆盖动态宽度、按月间隔、DATE 或 TIME；测量来自合并前的评审，并非对最终提交的重新跑分。
- [#30739：扩展算子周围的 Join 重排与语义保护](https://github.com/duckdb/duckdb/pull/30739) · Dtenwolde · **merged/main，22:10**。将 LogicalExtensionOperator 视为不可穿越的独立关系，分别优化其子树并允许外层 Join 重排，防止过滤提前或算子被错误移除。作者在 DuckPGQ 所用的 v2.0 基准应用补丁后，一个三表路径搜索从 2.216 秒降至 0.008 秒；这是原计划产生巨量笛卡尔积的特例，不代表普遍 Join 提速。
- [#30754：复制多文件扫描时保留已消费的文件过滤](https://github.com/duckdb/duckdb/pull/30754) · RecurseAndDesist · **merged/main，21:53**。CTE 内联等复制算子的重写现在通过可选 copy_pushdown 回调保留已剪枝的文件列表，避免重新绑定扫描时重新纳入已排除的文件。作者覆盖了 JSON 与 Parquet 的结果及转换正确性。
- [#30668：ALP/ALPRD 扫描取消中间复制并延迟分配](https://github.com/duckdb/duckdb/pull/30668) · dentiny · **merged/main，21:02**。解压直接读取已 pin 的段数据，部分扫描才分配 decoded_values。作者报告 double ALP 扫描状态由 26,752 B 降至 112 B（仅状态对象，不是总查询内存）；单线程八列 ALPRD double 全表聚合为 16.43→14.99 ms。
- [#30556：CSV COPY 支持 RETURN_STATS](https://github.com/duckdb/duckdb/pull/30556) · WeiWang732 · **merged/main，19:34**。写出时返回行数和文件字节数，减少仅为获取对象大小的额外请求；通过 CSV writer 的 JSON 写出也获得该能力。
- [#30696：PEG matcher 专用解析驱动](https://github.com/duckdb/duckdb/pull/30696) · Dtenwolde · **merged/main，17:07**。常规解析避开自动补全判断、简化栈帧和 token 访问，作者的解析微基准时间几何平均下降 2.5%、指令数下降 7.0%。
- [#30701：固定版本扩展的头文件与桥接兼容](https://github.com/duckdb/duckdb/pull/30701) · smvv · **merged/main，20:06**。不改变扩展 pin，修补直引头文件及 Lance、Delta 的接口适配；Vortex Rust 桥另见 [#30702](https://github.com/duckdb/duckdb/pull/30702)，当天 19:01 **closed/unmerged**；[维护者说明](https://github.com/duckdb/duckdb/pull/30702#issuecomment-8030627112)当前 Vortex 已禁用且依赖旧 API，因此该桥接不是 #29852 的必要前置。另有 [#30759](https://github.com/duckdb/duckdb/pull/30759)（carlopi，20:32 **merged/v2.0-cyanoptera**），将该维护分支 httpfs 固定版本更新至 f1b57a9；这是维护分支提交，不等于新稳定版发布。

## 新提案及实质评审进展

- [#30767：跳过无须输出和过滤的扫描列，优先 rowid 剪枝](https://github.com/duckdb/duckdb/pull/30767) · dentiny · **open**，当天新建。避免解码仅用于已判定为真的过滤条件、且不出现在结果中的列。作者在 150 万行、三列 DICT_FSST 的特定扫描中报告 49.54→1.66 ms；[当日评审](https://github.com/duckdb/duckdb/pull/30767#pullrequestreview-6489936442)确认收益存在但指出 count(*)、嵌套/ENUM 返回列及远程预取路径尚未完全受益。
- [#30771：按 segment 分派原生列过滤和选择](https://github.com/duckdb/duckdb/pull/30771) · dentiny · **open**，当天新建。试图直接利用压缩编码的 Filter/Select 函数，避免完整解压后再筛选。[当天自动评审](https://github.com/duckdb/duckdb/pull/30771#pullrequestreview-6490246346)指出当时版本存在测试编译和默认存储版本布局问题，以及 checkpoint 后长 RLE run 的 cast 路径性能回退；暂不能视为已验证可合入。
- [#30764：固定类型参数的 prepared plan 复用](https://github.com/duckdb/duckdb/pull/30764) · dentiny · **open**，当天新建。对类型已固定、输入可转换的参数尝试转换后复用计划，避免每次执行重新绑定和优化；评审提出 LIMIT 计划、时区及类型变更、转换错误语义等需要进一步区分。
- [#30805：CSV 常见值的八字节并行解析](https://github.com/duckdb/duckdb/pull/30805) · pdet · **open**，当天 20:19 新建。整数、小数、日期和时间戳等常用拼写走 SWAR 快路径，其他拼写回退原 cast。作者 M5 Pro 全列读取与聚合：TPC-H lineitem SF1 单线程 1.45→1.09 秒（1.33 倍），NYC taxi 单线程 3.16→2.45 秒（1.29 倍）；不在快路径的拼写可能慢 3–4%。尚未合并。
- [#30808：按实际 LIMIT 调整 TopNHeap 初始化分配](https://github.com/duckdb/duckdb/pull/30808) · dentiny · **open**，当天新建。小 LIMIT 减少预留 payload 容量，TopOne 避免不必要的堆及临时缓冲分配，有望降低宽表与并发查询的固定内存成本。
- [#30792：减少提交和回滚中冗余全局锁](https://github.com/duckdb/duckdb/pull/30792) · dentiny · **open**，当天新建。空延迟清理和无 DROP TABLE 的提交避开不必要的锁，并尝试减少写提交的事务锁往返；需验证并发一致性及锁顺序。另有 [#30798](https://github.com/duckdb/duckdb/pull/30798)（dentiny，open）原位恢复更新记录，减少回滚搬移和重复 pin。两项均不能视为已落地的事务吞吐提升。
- [#30704：多分支 UNION ALL 复用 LocalSinkState](https://github.com/duckdb/duckdb/pull/30704) · krleonid · **open**。[12 月 24 日 16:08 评审](https://github.com/duckdb/duckdb/pull/30704#pullrequestreview-6493196435)指出，依赖估算基数的共享策略在过滤选择率被低估时仍会回退，单线程 ARM 的一组排序从 0.36 秒增至 0.75 秒。**窗口之后的状态补充：** [新提交 5c61a10](https://github.com/duckdb/duckdb/commit/5c61a101ed9cca31f7331f258bc32a998794ca8e)改为根据实际累计行数决定共享，并计入已完成的内存排序 runs；该 head 的 [Main CI](https://github.com/duckdb/duckdb/actions/runs/51679068520) 已通过，但不能代替新版本独立性能复测。

## 官方博客

核查 [官网文章列表](https://duckdb.org/news/) 和 [Atom feed](https://duckdb.org/feed.xml)，12 月 24 日未发现新发文章。最近一篇仍是 12 月 23 日的 [DuckDB at Hex](https://duckdb.org/2026/12/23/hex-agent-infrastructure.html)，介绍如何以 DuckDB 为核心连接 SQL、Rust worker 和 agent 分析任务，本日无新增内容。

## 方向观察（推测）

从 time_bucket 的 chunk 级计算、ALP/ALPRD 零复制及列扫描/TopN 的提案看，社区正在系统性关注向量化执行中的重复工作、短查询固定成本和内存搬移；扩展算子及文件裁剪修复也说明优化必须保留扩展语义。已有的性能数据多来自特定负载，许多扫描及事务优化仍处评审期，并非已承诺的版本路线图。

## 覆盖与限制

公开 GitHub 搜索获得 41 条新建、29 条合并、89 条当前 updated_at 落入窗口的 PR（集合可重叠，合并搜索含维护分支）。updated_at 不是历史事件记录，可能漏掉窗口后继续更新的 PR，因此结合重要 PR 逐项核查讨论与合并时间；本日报仅筛选有实质意义的变化。性能数据均来自 PR 作者或公开评审，未独立复跑。合入 main 或维护分支不等于正式稳定版已经发布。
