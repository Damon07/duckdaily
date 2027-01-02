---
title: "DuckDB 日报 · 2027-01-01：WAL 可见性、ART 与小查询降开销"
date: 2027-01-01 12:00:00 +0800
description: "新年首日出现一批 WAL 恢复、ART 内存与并发提交优化；完美哈希聚合热循环优化已合并，多个 DDL 与 Arrow 正确性修复仍在审查。"
coverage_date: "2027-01-01"
---

覆盖窗口：北京时间 2027-01-01 00:00 至 2027-01-02 00:00（左闭右开；UTC 2026-12-31 16:00 至 2027-01-01 16:00）。实际核查：北京时间 2027-01-02 09:04–09:06。

## 今日速览

- WAL group commit 拟一次性推进整批已持久化事务的可见边界；另有 PR 压缩恢复时的小索引块、跳过回放期间不必要的局部索引。
- ART 的读时借用存储块、事务内并行建索引和嵌套列批量 Fetch 均有新提案，但内存不足、无序数据和长 LIST 等场景仍存在审查阻塞。
- 完美哈希聚合热循环减去逐行栈写入已经合入 main；此前提交的轻量 SQL / PREPARE 优化在本日获得新审查，尚未合并。

## 已合并：执行热路径和工程基础

- [#31126 Perfect hash aggregate 异常路径移出热循环](https://github.com/duckdb/duckdb/pull/31126) — **sebastiaan-dev，merged，00:38:59 北京时间**。保留组编号边界检查及错误信息，但把异常构造移至按值传参的独立函数，避免正常路径为了取参数地址而每行写栈。[窗口前审查](https://github.com/duckdb/duckdb/pull/31126#pullrequestreview-6575540106) 在 Graviton4、GCC 13 单线程上观察到旧实现随栈位置的耗时波动；不能把其中某个位置的收益当作通用聚合提速。
- [#30813 显式包含 vector iterator/writer 实现头](https://github.com/duckdb/duckdb/pull/30813) — **smvv，merged，00:12**。减少泛用向量头文件引入的模板依赖，不改变 typed API；同步更新多个扩展引用并处理 MinGW 动态过滤器锁兼容性。
- [#31074 Nightly CI 矩阵修复](https://github.com/duckdb/duckdb/pull/31074) — **smvv，merged，00:26**。限定异步扫描故障注入范围、修复 Windows 构建、完善浮点负零和碰撞测试等；属于工程质量改进，不等于所有夜间配置已经验证通过。

## 存储 / 事务：新建与实质进展

- [#31165 WAL group commit 可见性](https://github.com/duckdb/duckdb/pull/31165) — **dentiny，open，14:37 新建**。共享 fsync 已覆盖整个 commit 批时，首个返回线程直接依据持久化 WAL offset 推进该批 durable bound，不用等每个线程逐一唤醒。作者 12 写连接、模拟 2ms sync 的观察查询延迟 0.2061→0.1301ms；[19:29 审查](https://github.com/duckdb/duckdb/pull/31165#pullrequestreview-6583039666) 复现旧版陈旧快照与冲突、新版消除，但缺少对此改善的回归测试；作者部分 QPS 是延迟倒数并非吞吐实测，真正持续提交吞吐接近 main。
- [#31168 WAL 回放打包小索引块](https://github.com/duckdb/duckdb/pull/31168) — **dentiny，open，15:58 新建**。把小缓冲复用到共享 partial block，清零未使用空间。作者 200 张小表各一索引的 0.61 MiB WAL 样本，回放后的库 100.01→0.76 MiB、400→3 块、20.09→7.79ms；[19:38 审查](https://github.com/duckdb/duckdb/pull/31168#pullrequestreview-6583075192) 的 400 小表 CPU 时间约减半，两大索引基本不变，建议补足 DROP INDEX 和尾部清零回归覆盖。数字仅对应特定恢复布局。
- [#31118 WAL 回放跳过事务局部索引](https://github.com/duckdb/duckdb/pull/31118) — **dentiny，open，21:25 新审查**。重复允许的回放路径无需维护平常用于事务内约束检查的 append/delete 索引，亦避免重复读取删除行。作者 1,000 次单行删除回放 15.098→6.699ms；[本日审查](https://github.com/duckdb/duckdb/pull/31118#pullrequestreview-6583587269) 的测试阻塞已修复（外键删除分次提交），未重测上述作者数字，未跑全套断言测试。
- [#31163 稀疏 UPDATE 提交取值](https://github.com/duckdb/duckdb/pull/31163) — **dentiny，open，14:09 新建**。WAL 提交时对密集更新向量中的少量行用二分查找代替从头线性扫描，密集场景保留顺序合并。作者 8 列 × 256 向量稀疏 COMMIT 2.5231→1.8552ms；[17:53 审查](https://github.com/duckdb/duckdb/pull/31163#pullrequestreview-6582548132) 发现靠近向量开头的连续更新略慢，非阻塞。
- [#31170 元数据链复用 pinned handle](https://github.com/duckdb/duckdb/pull/31170) — **dentiny，open，16:36 新建**。在同一物理块内跨 metadata sub-block 时避免重复 map 查找、锁与 pin/unpin。[22:21 审查](https://github.com/duckdb/duckdb/pull/31170#pullrequestreview-6583894661) 在 8 核 Linux、16 KiB 块、8 连接冷读 COUNT(*) 宽表上测得 7.3→4.9ms，单连接或 256 KiB 块仅有 2%–4% 变化。
- [#31158 Checkpoint 保持删除元数据未加载](https://github.com/duckdb/duckdb/pull/31158) — **dentiny，open，12:01 新建**。从持久化删除掩码直接计数并缓存已提交行数，避免只为计数加载整个 version manager；作者 500 row groups/20% 删除的重复冷 checkpoint 4.105→0.559ms。[21:10 审查](https://github.com/duckdb/duckdb/pull/31158#pullrequestreview-6583500910) 报告编译失败及测试问题，尚不能视为可用优化。
- [#31159 NOT NULL / PK 约束验证剪枝](https://github.com/duckdb/duckdb/pull/31159) — **dentiny，open，12:43 新建**。用行组无 NULL、无就地更新的统计证明跳过扫描，并合并复合 PK 的多列验证。作者 1,000 万全非空 VARCHAR 行 SET NOT NULL 从 17.1541→0.0170ms，是跳过工作这一极端夹具而非对数据含 NULL 的通用提速；[20:43 审查](https://github.com/duckdb/duckdb/pull/31159#pullrequestreview-6583380505) 已解除阻塞，仍建议增加持久化及嵌套类型 NULL 测试。

## ART 和嵌套列

- [#31167 ART 冷读零拷贝 / 写时复制](https://github.com/duckdb/duckdb/pull/31167) — **dentiny，open，15:22 新建**。只读 lookup 直接借用持久化块，第一次修改才分配私有 256 KiB 缓冲。作者 200 小 PK 表冷启点查样本的 DuckDB 内存 101→1（PR 表中单位 MB），峰值 RSS 139.09→38.91 MB；[22:27 审查](https://github.com/duckdb/duckdb/pull/31167#pullrequestreview-6583943022) 指出某些低内存写入从语句级失败变为 commit 期数据库失效，属于阻塞。
- [#31160 未提交数据并行构建 ART](https://github.com/duckdb/duckdb/pull/31160) — **dentiny，open，13:23 新建**。事务内大量导入后新建 UNIQUE / PK 的局部索引按 row group 并行，有序 chunk 批建后合并；作者 200 万有序 BIGINT、8 线程 145.42→18.84ms（7.7×）。[23:09 审查](https://github.com/duckdb/duckdb/pull/31160#pullrequestreview-6584144597) 的随机 UUID、时间顺序但设备键无序的实际形态仍退化约 20% 以上至约 2 倍，阻塞合并。与普通持久化索引构建是不同路径。
- [#31174 ART 内部节点合并批量插入](https://github.com/duckdb/duckdb/pull/31174) — **dentiny，open，17:43 新建**。在单次 pin 中归类不冲突子节点，批量插入并一步扩容；作者重复键 200 万整数、8T 建索引 46.22→41.13ms。[23:06 审查](https://github.com/duckdb/duckdb/pull/31174#pullrequestreview-6584120927) 无阻塞，建议重用已有节点扩容逻辑减少重复实现。
- [#31152 LIST/ARRAY FetchRows 批量读取](https://github.com/duckdb/duckdb/pull/31152) — **krleonid，open，03:05 新建**。收集子列偏移、批量 Fetch 而非每个 LIST 重新启动 child scan，避免 DICT_FSST 重复解码字典。作者 1,292 行、约 300 投影列、471 ID 的宽表索引路径端到端 251→141ms；10 万行合成 VARCHAR[] 38.1→3.0ms。 [10:12 审查](https://github.com/duckdb/duckdb/pull/31152#pullrequestreview-6580552595) 发现长嵌套 LIST 退化及测试没有真正走索引；窗口后 1 月 2 日 01:59 再审查仍有长列表、内存不足阻塞，不是全面替代顺序扫描。
- [#31133 有序 row group 下跳过 ART 全局排序](https://github.com/duckdb/duckdb/pull/31133) / [#31122 单次 pin 读取内联叶节点 sibling](https://github.com/duckdb/duckdb/pull/31122) — **dentiny，open**。本日 22:01、20:14 分别更新审查：前者测试已修复但普通批量无序输入建索引仍可能约慢一倍；后者代码生成编译问题修复，尚有性能和覆盖建议。

## 查询执行、正确性与外部读取

- [#31157 聚合与 tuple data scratch 延迟分配](https://github.com/duckdb/duckdb/pull/31157) / [#31173 Hash Join 扫描 scratch 延迟分配](https://github.com/duckdb/duckdb/pull/31173) — **dentiny，open，10:02 / 17:00 新建**。只分配真正需要的向量、partition state 和 match tracking，减少小查询启动的固定开销；#31157 作者 64 行 8T GROUP BY 0.3354→0.3006ms，审查建议在首次写入自动分配以防未来调用漏掉初始化；#31173 窗口后小 vector size 测试仍阻塞。
- [#31171 直接计算 Value::Hash](https://github.com/duckdb/duckdb/pull/31171) — **dentiny，open，16:45 新建**。标量和字符串避开两个临时 Vector，嵌套类型保留原向量路径；[19:44 审查](https://github.com/duckdb/duckdb/pull/31171#pullrequestreview-6583102408) 在 ARM Linux 上测到整数、字符串 MAP 构造超过 2×，建议增加定长整数键基准。
- **sebastiaan-dev 轻量 SQL 系列，均 open，本日审查**：[#31140](https://github.com/duckdb/duckdb/pull/31140) 单一关系 SELECT * 直接绑定（200 列耗时少约 23%）；[#31141](https://github.com/duckdb/duckdb/pull/31141) PREPARE 不启动整个 executor（8T 准备少约 46%–59%，中断边界仍有建议）；[#31142](https://github.com/duckdb/duckdb/pull/31142) 无子查询跳过相关 pass（1,024 表 join 的准备约快 22%）；[#31143](https://github.com/duckdb/duckdb/pull/31143) 常量行计划跳过无意义优化（简单常量 SELECT/INSERT 时间约减半）；[#31144](https://github.com/duckdb/duckdb/pull/31144) MERGE action 随工作量增加任务，而非启动即每线程一个。以上为不同 review workload，不能相乘成端到端统一倍数。
- [#31075 单不等式 SEMI/ANTI JOIN 缩减 RHS](https://github.com/duckdb/duckdb/pull/31075) — **minhh-nguyen，open，00:23 新审查**。用 MIN/MAX 代替对整个右侧排序；此前慢路径已处理，数百万左行特定测试可大幅加速，仍有空左侧错误语义、表达式和长 CTE 计划开销限制。
- [#31161 filtered window COUNT](https://github.com/duckdb/duckdb/pull/31161) — **souvikDevloper，open，13:25 新建**。防止 stats 将非空 COUNT(x) FILTER 改成慢的 COUNT(*) 路径导致逐帧平方级计算；审查发现部分 streaming count 反而近 4× 慢、宽文本内存近 5×，建议在物理计划阶段区分。
- [#31172 C API Arrow 扫描过滤与投影](https://github.com/duckdb/duckdb/pull/31172) — **devansh1109，open，16:53 新建**。调用方提供的 Arrow stream 不保证支持下推，旧实现可能读错列、漏过滤；补在 DuckDB 端执行。窗口内审查指出窄投影也转换宽列的性能损失，窗口后 1 月 2 日 02:02 新审查确认改进、无阻塞但外部客户端未验证。
- [#30947 S3 glob 元数据读取减少 HEAD](https://github.com/duckdb/duckdb/pull/30947) — **ak-workit，open，19:29 新审查**。对列表已返回的文件仅请求 filename/count 时省掉逐对象存在性检查；[审查](https://github.com/duckdb/duckdb/pull/30947#pullrequestreview-6583040773) 在本地模拟 S3 的 500 文件样本复核 HEAD 500→0，单个 literal 仍为 1；未测试真实 S3/Azure。列表后消失或无法读取的文件在这类查询会像 glob() 一样出现，须区别于实际读取内容。
- [#31184 CSV union_by_name 文件句柄](https://github.com/duckdb/duckdb/pull/31184) — **minhh-nguyen，open，23:29 新建**。每个 CSV schema bind 完成后释放多数 buffer manager，不让大量文件一直打开；新测试检查 100 文件同时开启少于 10。窗口后 1 月 2 日 06:53 审查无阻塞但日志匹配测试需防假通过，尚非发布功能。
- [#31175 CREATE INDEX 与并发 rename 冲突](https://github.com/duckdb/duckdb/pull/31175) — **IshaanNene，open，18:17 新建**。补提交时依赖检查，防 WAL 回放无法重开 DB；[22:31 审查](https://github.com/duckdb/duckdb/pull/31175#pullrequestreview-6583959833) 指出 struct 字段改名、仅大小写变化等仍可漏检，阻塞。
- [#31178 外键提交时再次验证](https://github.com/duckdb/duckdb/pull/31178) — **souvikDevloper，open，21:03 新建**。避免并发删除父键与插入子行各自通过快照检查、双双提交导致孤儿行。窗口后 1 月 2 日 01:07 [审查](https://github.com/duckdb/duckdb/pull/31178#pullrequestreview-6584844325) 指出 rename/drop-replace 及失败提交等场景仍不安全。
- [#31155 固定 UTC 偏移分钟](https://github.com/duckdb/duckdb/pull/31155) / [#31177 Arrow 时区名](https://github.com/duckdb/duckdb/pull/31177) — **jaylisde，open，本日新建**。修复 UTC+05:30 被映成整小时的问题，并拟把 Arrow 导出固定偏移写为规范 +hh:mm，而非客户端无法识别的 GMT+hh:mm；窗口后 #31177 已获无阻塞审查，外部 pyarrow 未复验。
- 其他值得跟踪的本日审查：[#30704](https://github.com/duckdb/duckdb/pull/30704) **krleonid** UNION ALL 分支复用局部 sink state，01:52 审查无阻塞、仅 ARM Linux 且没有新计时；[#31131](https://github.com/duckdb/duckdb/pull/31131) **baisiqi6** 字符串不精确 min/max 不能当恒定 ORDER BY 键，11:34 审查无发现；[#31136](https://github.com/duckdb/duckdb/pull/31136) **sebastiaan-dev** MemoryStream 扩容失败保持原容量，02:46 审查无阻塞；[#31138](https://github.com/duckdb/duckdb/pull/31138) **ramanaprasad23** Hive 分区与生成的 file_row_number 重名误结果，17:23 审查无发现。均 open。
- 仍需留意的阻塞：[#31093](https://github.com/duckdb/duckdb/pull/31093) **dentiny** OFFSET 剪枝在本地插入或并发提交/checkpoint 时仍可能返回错误行，[19:39 审查](https://github.com/duckdb/duckdb/pull/31093) 建议 COUNT/MIN/MAX 可拆分；[#31070](https://github.com/duckdb/duckdb/pull/31070) **dentiny** 尾 batch 并行合并仍有共享事务 ALTER/INSERT 生命周期崩溃；[#30752](https://github.com/duckdb/duckdb/pull/30752) **jallen** 回滚与并发扫描修复仍有旧事务 DDL 漏行及嵌套列扫描问题。都是 open，不宜直接采用未经验证的实现。

## 官方博客

[DuckDB Engineering Blog](https://duckdb.org/news/) 与[官方 Atom feed](https://duckdb.org/feed.xml)：窗口内未查到新文章；官网最新文章仍标注 2026-12-29，介绍韩国社区 2027 年活动安排，不是引擎产品路线图。

## 方向观察（推测）

本日新建和审查集中在减少固定成本、存储块重复物化及并发提交边界。特别是 #31165 的“已持久化的整批提交应一致可见”和 #31168 的“WAL 恢复也要遵循紧凑物理布局”，说明部分优化已从分析查询本身延伸到短事务、重启恢复和数据库管理开销。ART 系列同时表明，有序输入的巨大收益不能外推到乱序数据、低内存或深层嵌套。以上是由公开 PR 推断的工程重心，并非官方路线图。

## 覆盖与限制

GitHub 公开 PR 查询返回本窗口新建 23 个、合并 3 个（全部 main）、核查时最新 updated_at 落在窗口内的 93 个（这些集合相互重叠）。另直接检查了一些后来更新的相关 PR 讨论以避免 cutoff 遗漏；updated_at 是当前快照，不等于完整事件日志。精简筛选重要项，后续审查若列出均清楚标明为窗口后信息。性能数字是作者或公开 reviewer 在各自环境中的结果，不是本站复现；合并到 main 不等于稳定版可用，未核实这些改动进入正式发行版。未使用非公开资料。
