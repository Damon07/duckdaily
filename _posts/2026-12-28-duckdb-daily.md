---
title: "DuckDB 日报 · 2026-12-28：字典向量内存、聚合调度与扫描正确性"
date: 2026-12-28 12:00:00 +0800
description: "位置连接、空右表短路及 JSON 推断修复合入主线；新的字典字符串复制、顺序聚合内存预算、远程文件枚举和 HTTP 指标提案值得关注。"
coverage_date: "2026-12-28"
updated_at: 2026-12-29T08:59:00+08:00
---

覆盖窗口：北京时间 2026-12-28 00:00 至 2026-12-29 00:00（左闭右开），对应 UTC 12 月 27 日 16:00 至 12 月 28 日 16:00。核查时间：北京时间 12 月 29 日 08:57–08:59。下文的当前状态以核查时为准，截点之后的更新另行标明。

## 今日速览

- **执行与优化器：** 位置连接的字典向量边界修复、空右表笛卡尔积提前结束和谓词统计推导减负均已合并。
- **资源效率：** 新提案针对字典字符串重复复制、顺序哈希聚合的内存预算、异步线程延迟启动以及远程文件枚举的 HEAD 开销；均尚未合并。
- **数据正确性：** JSON 抽样推断丢失非 NULL 值的部分场景已修复；CSV 并行边界、投影以及浮点解析有一批新 PR，但抽查所列 CSV PR 已关闭且未合并，不宜宣称修复已交付。

## 重要 PR

### 已合入 main

| 时间（北京时间） | PR / 作者 | 变更与意义 |
|---|---|---|
| 17:12 | [#29852 收窄共享函数头文件依赖](https://github.com/duckdb/duckdb/pull/29852) · smvv | 将声明与执行模板解耦，减少传递 include；149 个迁移头文件独立编译检查，作者报告 49 个 CI job 通过，涉及扩展兼容。 |
| 18:50 | [#30815 拆分聚合布局与时间类型接口](https://github.com/duckdb/duckdb/pull/30815) · smvv | 聚合状态布局与构造器分开，时间存储接口与辅助函数分离；补齐 HTTPFS、DuckLake、PostgreSQL、Spatial 等扩展的显式依赖，主要收益是编译边界和可维护性，并非查询加速承诺。 |
| 19:27 | [#30769 ADBC 物化结果处理](https://github.com/duckdb/duckdb/pull/30769) · carlopi | 仅对真正的 changed-rows 结果读取行数，避免将普通 EXECUTE 或 RETURNING 的列误作行数；涵盖嵌套类型结果。 |
| 20:02 | [#30867 DEFAULT Binder 延迟创建](https://github.com/duckdb/duckdb/pull/30867) · dentiny | INSERT、UPDATE、MERGE 无默认表达式时不再创建无用子 Binder，减少绑定阶段开销。 |
| 21:59 | [#30938 修复 POSITIONAL JOIN 的字典向量边界](https://github.com/duckdb/duckdb/pull/30938) · Albert26193 | 仅当右侧块大小恰好匹配时共享向量引用；部分消费采用安全复制，耗尽右侧时各输出独立 NULL 向量。当天[复审](https://github.com/duckdb/duckdb/pull/30938#pullrequestreview-6528964573)确认并发及小向量测试问题已修复。 |
| 22:11 | [#30922 空右侧跳过 CROSS PRODUCT probe](https://github.com/duckdb/duckdb/pull/30922) · kevintruong | 构建侧为空时在 sink finalize 返回无输出状态，免去 probe 工作；回归测试序列下一值从 2049 降至 1。原报告的错误计数未被作者复现，勿将其描述为已证实的错误结果修复。 |
| 22:34 | [#30937 UNION 内部 NULL 的 IN/ANY/ALL](https://github.com/duckdb/duckdb/pull/30937) · minhh-nguyen | 非相关子查询中 UNION 活跃成员为 NULL 时正确传播 unknown；相关子查询和顺序比较不在本次覆盖范围。 |
| 22:45 | [#30827 JSON 截断抽样的 NULL 类型推断](https://github.com/duckdb/duckdb/pull/30827) · rota1111 | 当 sample_size 截断输入、某键在样本内全 NULL 时采用 VARCHAR 回退，避免样本后非 NULL 值被静默丢弃；完整抽样保持原有 SQLNULL 行为。 |
| 22:58 | [#30807 减少谓词统计传播重复 AST 克隆](https://github.com/duckdb/duckdb/pull/30807) · dentiny | 简化常量判断并在必要时才构造第二棵表达式树，降低优化阶段重复分配和求值。 |
| 23:20 | [#30886 避免执行器无用状态分配](https://github.com/duckdb/duckdb/pull/30886) · dentiny | in/out 扫描参数向量不再预分配即丢弃缓存；仅在需要时创建 DISTINCT 过滤相关状态。 |

### 新建或有实质进展（当前 open）

- **[#30953 ColumnDataCollection 仅复制被引用的 VARCHAR 字典项](https://github.com/duckdb/duckdb/pull/30953) · p1p1bear，18:05 新建。** 对无法共享的字典，通过选择向量确定实际引用的字符串，避免每个缓冲块重复复制整个字典。作者报告同一 Parquet 字典重写场景缓冲量约 199.4 MB→6.3 MB（约 31.6 倍缩减），64 MiB 字节限制下原三组变为一组，双向 EXCEPT ALL 一致；这是特定输入的缓冲字节，不是通用速度倍数。窗内[首轮复审](https://github.com/duckdb/duckdb/pull/30953#pullrequestreview-6531422412)无阻塞；截点后复审指出短字符串额外 CPU 开销最高约 6%，尚待权衡。
- **[#30985 顺序哈希聚合按调度 worker 数计算内存](https://github.com/duckdb/duckdb/pull/30985) · Gopal3746，23:52 新建。** 当实际只有一个 sink worker，却按四线程分割内存可能造成多余的 spill。提案限定单生产者等适用条件。截点后作者更新报告 macOS ARM64、3000 万行、150 万组、63 个条件聚合，49.73s→7.57s、峰值临时磁盘20,804 MiB→0（约 20.3 GiB）；近唯一键负载反而 0.379→0.641s。截点后[首轮审查](https://github.com/duckdb/duckdb/pull/30985#pullrequestreview-6536777171)提出并行上游退化和内存问题，作者随后调整并补测试；核查时未确认最新 head 已通过复审，不能泛化成所有 GROUP BY 加速。
- **[#30947 远程文件枚举跳过冗余存在性检查](https://github.com/duckdb/duckdb/pull/30947) · ak-workit，06:12 新建。** read_blob/read_text 的 glob 若已有文件大小，纯文件名或计数查询可省略逐文件存在性请求；本地 moto 模拟 500 个对象的 HEAD 由 500→0，非内容 GET 的优化。14:54 [同 head 复审](https://github.com/duckdb/duckdb/pull/30947#pullrequestreview-6526944401)无发现；已列出但后来被删除或不可读取的对象仍可能出现在枚举结果中，真实 S3/Azure 未测。
- **[#30961 统一 HTTP 请求指标](https://github.com/duckdb/duckdb/pull/30961) · HendrikLambert，22:13 新建。** 将每次请求的持续时间、首字节延迟与响应体字节数集中管理，区分未知和实测零，独立于日志开关；httpfs 的吞吐估计会影响 Parquet 远程读取合并决策。截点后复审无发现，但未构建、运行新的 httpfs 测试，仍是提案。
- **[#30983 异步线程池首次提交时启动](https://github.com/duckdb/duckdb/pull/30983) · smvv，23:43 新建。** 作者在 ARM64 Release 简单查询后观察到线程数 90→18；200 个 SQL case 的 CPU 中位时间 18.68→17.23s，但 wall time 13.51→13.98s。截点后复审提出空闲内存回收和单线程环境问题；不是已合入的启动优化。
- **[#30955 prepared statement 的 current_query_id](https://github.com/duckdb/duckdb/pull/30955) · KongJunji，18:49 新建。** 执行时取活动查询 ID，而不是绑定时捕获 PREPARE 的 ID；对日志关联与可观测性有实际价值。作者本地测试覆盖重复 EXECUTE，尚未合并。
- **[#30951 Hive STRUCT 分区列字段下推](https://github.com/duckdb/duckdb/pull/30951) · leduc2404，窗内新建。** 开文件前的分区常量需要保留字段提取信息；21:30 [复审](https://github.com/duckdb/duckdb/pull/30951#pullrequestreview-6531091536)指出部分 runtime filter 仍有错误，提案未解决全部场景。
- **[#30959 JSON 未采样文件全 NULL 推断](https://github.com/duckdb/duckdb/pull/30959) · Finkyky，20:18 新建。** 与已合并 #30827 区别在于未采样的整个文件，而非单文件 sample_size 截断；截点后复审报告 record 字段仍丢失非 NULL 值，待修。
- **[#30928 TIMESTAMP_NS 日期和时间截断语义](https://github.com/duckdb/duckdb/pull/30928) · Man1ac-1773。** 18:13 作者新增 C++ 转换测试，21:50 [复审](https://github.com/duckdb/duckdb/pull/30928#pullrequestreview-6531315378)继续指出已有表达式索引的兼容性问题需维护者决定。修复正常精度降低的 rounding 与日期提取的不同语义，不代表已提供稳定版升级方案。
- **CSV 解析集中处理。** pdet 当天提交 [#30962 并行缓冲尾部边界](https://github.com/duckdb/duckdb/pull/30962)、[#30963 空行边界](https://github.com/duckdb/duckdb/pull/30963)、[#30967 force_not_null 与投影](https://github.com/duckdb/duckdb/pull/30967)、[#30968 多字节分隔符](https://github.com/duckdb/duckdb/pull/30968)、[#30970 数字转换](https://github.com/duckdb/duckdb/pull/30970) 及 [#30979 扫描进度](https://github.com/duckdb/duckdb/pull/30979)。前者作者报告随机小缓冲文件 3000 例的串并行差异由 660→0；截至核查这些 PR 均为 closed、未合并，未确认另一个落地提交，不视为主线已修复。

## 官方博客

[官网新闻](https://duckdb.org/news/)与 [Atom feed](https://duckdb.org/feed.xml) 均显示 12 月 28 日无新文章；前一篇为 12 月 23 日 [DuckDB at Hex](https://duckdb.org/2026/12/23/hex-agent-infrastructure.html)。最新文章为 12 月 29 日韩国社区年度计划，发布时间已超出本期，留待下一日。

## 方向观察（推测）

围绕字典向量复用、算子状态轻量化、真实调度并发和远程请求次数的修改，表明贡献者在尝试减少非有效工作，而非仅优化热点算术。尤其 #30953 与 #30985 展示了内存和临时文件放大现象的重要性；其中部分方案对短字符串或近唯一键存在代价，不能视作通用收益，也不是官方承诺的路线图。

## 覆盖与限制

GitHub 搜索识别窗口内新建 38 个、合并 30 个 PR；按两段查询得到当前 updated_at 落在窗口内的 101 个 PR（与新建和合并有重叠，不涵盖截点后再次更新的全部历史事件）。重点 PR 独立确认当前状态及关键讨论时间；未运行这些 PR 的本地基准或 CI，引用性能由原作者或审查报告提供。未发现本期官网新博客；main 合并不等于已进入稳定发行版。

更正：顺序哈希聚合的临时磁盘峰值以作者原始 MiB 为准，修正 GiB 换算。
